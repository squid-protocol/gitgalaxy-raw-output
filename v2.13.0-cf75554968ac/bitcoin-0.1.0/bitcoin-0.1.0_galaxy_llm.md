# ARCHITECTURAL_BRIEF: bitcoin-0.1.0
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/trottier/original-bitcoin.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 33 analyzed artifact(s), 14716 LOC.
- **Load-bearing artifact:** `src/util.h` -- 16 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/headers.h` -- pulls in 50 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/ui.cpp` at magnitude 1885.14 (structural weight, not risk).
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
| Total Artifacts | 50 |
| Analyzed Artifacts (Scanned) | 33 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 17 |
| Total LOC | 14716 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 66.0% |
| Dominant Lang | CPP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.1481 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2973 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 63.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.4163 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CPP | 26 | 14615 | 78.8% |
| PLAINTEXT | 4 | 0 | 12.1% |
| MAKEFILE | 2 | 101 | 6.1% |
| MARKDOWN | 1 | 0 | 3.0% |

## 4.1 SOURCE ENCODINGS
> 1 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 32 |
| cp1252 | cp1252-fallback | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 39%, Data / Markup / Trivial 18%, Parameter Forwarders Files 15%, Interface Declarations Files 9%, Compute Cores Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 28 | 84.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 5 | 15.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 17*

**Composition by Extension & Reason:**
- `.bmp`: 9x Excluded (Explicitly Denied Extension: '.bmp')
- `.dll`: 2x Excluded (Explicitly Denied Extension: '.dll')
- `.ico`: 2x Excluded (Explicitly Denied Extension: '.ico')
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.exe`: 1x Excluded (Explicitly Denied Extension: '.exe')
- `.rc`: 1x Unsupported Format (.rc)
- `.fbp`: 1x Unsupported Format (.fbp)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 97.6 | 40.6 | 48.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 74.2 | 56.7 | 59.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 38.6 | 32.9 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 55.1 | 80.0 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 58.9 | 22.0 | 9.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 67.0 | 98.5 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 36.1 | 4.9 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 92.4 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 352 | 15 | 13 | `src/uibase.cpp` |
| cleanup | 12 | 5 | 2 | `src/db.cpp` |
| guards | 1229 | 25 | 82 | `src/uint256.h` |
| danger | 143 | 20 | 12 | `src/ui.cpp` |
| concurrency | 28 | 5 | 2 | `src/net.cpp` |
| connectivity | 294 | 19 | 26 | `src/uibase.h` |
| io | 16 | 6 | 2 | `src/net.cpp` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 1 | 1 | 0 | `src/net.cpp` |
| tests | 1 | 1 | 0 | `src/irc.cpp` |
| docs | 44 | 9 | 3 | `src/uibase.h` |
| debt | 327 | 16 | 36 | `src/main.cpp` |
| mutation | 3625 | 26 | 273 | `src/ui.cpp` |
| dead_code | 315 | 15 | 21 | `src/ui.cpp` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 14 | 2 | 0 | `src/uibase.cpp` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **3.7778**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/net.cpp` (Hits: 7)
- `src/db.cpp` (Hits: 3)
- `src/irc.cpp` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **util.h** (`src/util.h`) — 16 inbound connections
2. **util.cpp** (`src/util.cpp`) — 10 inbound connections
3. **serialize.h** (`src/serialize.h`) — 9 inbound connections
4. **headers.h** (`src/headers.h`) — 8 inbound connections
5. **db.h** (`src/db.h`) — 7 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **headers.h** (`src/headers.h`) — 50 outbound dependencies
2. **uibase.h** (`src/uibase.h`) — 28 outbound dependencies
3. **serialize.h** (`src/serialize.h`) — 4 outbound dependencies
4. **bignum.h** (`src/bignum.h`) — 3 outbound dependencies
5. **sha.cpp** (`src/sha.cpp`) — 3 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `EvalScript` **(Many-Argument Workhorses)** (@ `src/script.cpp`) -> Impact: **807.3** | LOC: 763
- `GetOpName` **(Compute Cores)** (@ `src/script.h`) -> Impact: **160.8** | LOC: 134
- `ProcessMessage` **(Many-Argument Workhorses)** (@ `src/main.cpp`) -> Impact: **159.8** | LOC: 357
- `CTransaction::ConnectInputs` **(Many-Argument Workhorses)** (@ `src/main.cpp`) -> Impact: **110.0** | LOC: 99
- `CMainFrame::InsertTransaction` **(Many-Argument Workhorses)** (@ `src/ui.cpp`) -> Impact: **109.4** | LOC: 188
- `CTxDetailsDialog::CTxDetailsDialog` **(Many-Argument Workhorses)** (@ `src/ui.cpp`) -> Impact: **86.9** | LOC: 214
  * *Intent:* ////////////////////////////////////////////////////////////////////////////// // // CTxDetailsDialog //
- `HtmlEscape` **(Compute Cores)** (@ `src/ui.cpp`) -> Impact: **62.1** | LOC: 29
- `ThreadSocketHandler2` **(Compute Cores)** (@ `src/net.cpp`) -> Impact: **57.6** | LOC: 219
- `SelectCoins` **(Many-Argument Workhorses)** (@ `src/main.cpp`) -> Impact: **57.0** | LOC: 100
- `ThreadIRCSeed` **(Compute Cores)** (@ `src/irc.cpp`) -> Impact: **52.1** | LOC: 108

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src` | 30 | 11328.66 | 37.85% | 35.99% |
| `__monolith__` | 3 | 3.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/uibase.h` -> **100.0%** Exposure
- `src/market.h` -> **99.9995%** Exposure
- `src/ui.cpp` -> **99.7303%** Exposure
- `src/db.cpp` -> **99.1845%** Exposure
- `src/util.cpp` -> **98.8972%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/script.cpp` -> **100.0%** Exposure
- `src/market.cpp` -> **99.9997%** Exposure
- `src/util.cpp` -> **99.9997%** Exposure
- `src/main.cpp` -> **99.9986%** Exposure
- `src/uint256.h` -> **99.9979%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/ui.cpp` -> **134** Orphaned Functions | **0** Duplicates
- `src/uibase.h` -> **0** Orphaned Functions | **52** Duplicates
- `src/uibase.cpp` -> **32** Orphaned Functions | **0** Duplicates
- `src/main.cpp` -> **31** Orphaned Functions | **0** Duplicates
- `src/db.cpp` -> **20** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `3` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `104` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/ui.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.699)
- **Top Global Matches:** file_cluster_15: 7.699, file_cluster_12: 7.703, file_cluster_4: 7.888
- **Magnitude:** 1885.14 | **LOC:** 3229 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 13.522; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CMainFrame::InsertTransaction` **(Many-Argument Workhorses)** (Impact: 109.4)
  * `CTxDetailsDialog::CTxDetailsDialog` **(Many-Argument Workhorses)** (Impact: 86.9)
    * *Intent:* ////////////////////////////////////////////////////////////////////////////// // // CTxDetailsDialo...
  * `HtmlEscape` **(Compute Cores)** (Impact: 62.1)
  * `CMyApp::OnInit2` **(I/O & Config Routines)** (Impact: 44.8)
  * `CViewProductDialog::UpdateProductDisplay` **(Compute Cores)** (Impact: 31.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 203 instances
* *State Mutation (weighted view):* 734
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 353`, Structural Keywords (return/def/void/export) `structural_boundaries: 263`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 186`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 328`, Commented-Out Code `dead_code: 24`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 134`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 67`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.522
  * `Betweenness (structural):` 0.038604 | `Closeness (structural):` 0.191038
  * `Imports (Out-Degree: 18):` crtdbg.h, headers.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/main.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.518)
- **Top Global Matches:** file_cluster_4: 5.518, file_cluster_15: 10.341, file_cluster_9: 10.955
- **Magnitude:** 1879.6 | **LOC:** 2661 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **2**; blast radius 12.577; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.3%), Guard Balance (formerly Safety Score) (66.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ProcessMessage` **(Many-Argument Workhorses)** (Impact: 159.8)
  * `CTransaction::ConnectInputs` **(Many-Argument Workhorses)** (Impact: 110.0)
  * `SelectCoins` **(Many-Argument Workhorses)** (Impact: 57.0)
  * `CTransaction::AcceptTransaction` **(Many-Argument Workhorses)** (Impact: 43.6)
  * `BitcoinMiner` **(I/O & Config Routines)** (Impact: 39.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 201 instances
* *State Mutation (weighted view):* 664
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 395`, Structural Keywords (return/def/void/export) `structural_boundaries: 184`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 262`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 56`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.577
  * `Betweenness (structural):` 0.042031 | `Closeness (structural):` 0.206633
  * `Imports (Out-Degree: 18):` headers.h, sha.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/script.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.3)
- **Top Global Matches:** file_cluster_6: 6.3, file_cluster_4: 8.781, file_cluster_9: 15.834
- **Magnitude:** 1429.86 | **LOC:** 1128 | **CtrlFlow:** 43.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 8.785; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `EvalScript` **(Many-Argument Workhorses)** (Impact: 807.3)
  * `Solver` **(Compute Cores)** (Impact: 34.2)
  * `SignatureHash` **(Many-Argument Workhorses)** (Impact: 32.1)
  * `Solver` **(Many-Argument Workhorses)** (Impact: 29.4)
  * `CheckSig` **(Many-Argument Workhorses)** (Impact: 19.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 135 instances
* *State Mutation (weighted view):* 407
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 360`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 14`
* *Risk/State:* State Mutation `state_mutation: 137`, Commented-Out Code `dead_code: 4`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.785
  * `Betweenness (structural):` 0.001478 | `Closeness (structural):` 0.160714
  * `Imports (Out-Degree: 9):` headers.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/serialize.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.131)
- **Top Global Matches:** file_cluster_0: 7.131, file_cluster_15: 8.879, file_cluster_11: 9.402
- **Magnitude:** 722.8 | **LOC:** 1152 | **CtrlFlow:** 8.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **4**; blast radius 55.103; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Debt Markers (formerly Tech Debt) (96.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WriteCompactSize` **(Compute Cores)** (Impact: 13.6)
  * `ReadCompactSize` **(Compute Cores)** (Impact: 11.3)
  * `Unserialize_impl` **(Many-Argument Workhorses)** (Impact: 10.9)
  * `GetSizeOfCompactSize` **(Compute Cores)** (Impact: 10.2)
    * *Intent:* // // Compact size // size < 253 -- 1 byte // size <= USHRT_MAX -- 3 bytes (253 + 2 bytes) // size <...
  * `main` **(State Mutators)** (Impact: 9.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 233
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 588`, Calls & Signatures With Arguments `args: 157`, Function Declarations `func_start: 171`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 143`, Commented-Out Code `dead_code: 5`, Duplicated Logic `duplicate_logic: 20`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 22`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 105`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 55.103
  * `Betweenness (structural):` 0.000706 | `Closeness (structural):` 0.375
  * `Imports (Out-Degree: 1):` is_fundamental.hpp, iostream, map, vector
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/uint256.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.243)
- **Top Global Matches:** file_cluster_15: 7.243, file_cluster_11: 8.926, file_cluster_16: 9.282
- **Magnitude:** 706.56 | **LOC:** 751 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **2**; blast radius 12.708; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.3%), Guard Balance (formerly Safety Score) (74.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SetHex` **(Compute Cores)** (Impact: 17.2)
  * `Testuint256AdHoc` **(I/O & Config Routines)** (Impact: 13.0)
  * `operator<<=` **(Compute Cores)** (Impact: 9.3)
  * `operator>>=` **(Compute Cores)** (Impact: 9.3)
  * `operator<` **(Compute Cores)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 94 instances
* *State Mutation (weighted view):* 323
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 276`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 140`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 135`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 255`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.708
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.253125
  * `Imports (Out-Degree: 1):` limits.h, string
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/net.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.164)
- **Top Global Matches:** file_cluster_4: 6.164, file_cluster_6: 10.396, file_cluster_12: 11.146
- **Magnitude:** 625.78 | **LOC:** 1068 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **2**; blast radius 13.859; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.7%), Complexity Load (formerly Cognitive Load) (51.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ThreadSocketHandler2` **(Compute Cores)** (Impact: 57.6)
  * `ThreadOpenConnections2` **(Compute Cores)** (Impact: 38.6)
  * `StartNode` **(Compute Cores)** (Impact: 28.4)
  * `GetMyExternalIP2` **(Many-Argument Workhorses)** (Impact: 24.5)
  * `ConnectSocket` **(Compute Cores)** (Impact: 21.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 231
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 93`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 7`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.859
  * `Betweenness (structural):` 0.034466 | `Closeness (structural):` 0.206633
  * `Imports (Out-Degree: 10):` headers.h, winsock2.h
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/main.h` (CPP | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.204)
- **Top Global Matches:** file_cluster_15: 6.204, file_cluster_11: 6.502, file_cluster_16: 8.154
- **Magnitude:** 580.96 | **LOC:** 1318 | **CtrlFlow:** 10.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); blast radius 12.708; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.9%), Complexity Load (formerly Cognitive Load) (48.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `IsNewerThan` **(Compute Cores)** (Impact: 12.7)
  * `ReadFromDisk` **(Compute Cores)** (Impact: 11.4)
  * `ReadFromDisk` **(Many-Argument Workhorses)** (Impact: 11.1)
  * `CheckTransaction` **(I/O & Config Routines)** (Impact: 10.2)
  * `operator==` **(Compute Cores)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 241
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 74`, Structural Keywords (return/def/void/export) `structural_boundaries: 159`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 109`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* State Mutation `state_mutation: 141`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* Public / Exported Surface `api: 25`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 111`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.708
  * `Betweenness (structural):` 0.017936 | `Closeness (structural):` 0.241071
  * `Imports (Out-Degree: 6):` None
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/bignum.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.065)
- **Top Global Matches:** file_cluster_15: 6.065, file_cluster_11: 7.433, file_cluster_16: 8.387
- **Magnitude:** 393.58 | **LOC:** 499 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **3**; blast radius 20.804; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.9%), Guard Balance (formerly Safety Score) (66.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setint64` **(Compute Cores)** (Impact: 15.8)
  * `SetHex` **(Compute Cores)** (Impact: 12.8)
  * `setuint64` **(Compute Cores)** (Impact: 9.8)
  * `setuint256` **(Compute Cores)** (Impact: 9.8)
  * `SetCompact` **(Compute Cores)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 153
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 67`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 67`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 20.804
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.268601
  * `Imports (Out-Degree: 0):` bn.h, stdexcept, vector
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/uibase.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 8.004)
- **Top Global Matches:** file_cluster_2: 8.004, file_cluster_15: 8.147, file_cluster_17: 8.522
- **Magnitude:** 390.42 | **LOC:** 1807 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 12.388; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.7%), Debt Markers (formerly Tech Debt) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CMainFrameBase::CMainFrameBase` **(Many-Argument Workhorses)** (Impact: 6.1)
    * *Intent:* ///////////////////////////////////////////////////////////////////////////
  * `CSendDialogBase::CSendDialogBase` **(Many-Argument Workhorses)** (Impact: 6.1)
  * `CEditProductDialogBase::CEditProductDialogBase` **(Many-Argument Workhorses)** (Impact: 6.1)
  * `CViewProductDialogBase::CViewProductDialogBase` **(Many-Argument Workhorses)** (Impact: 6.1)
  * `CPokerDialogBase::CPokerDialogBase` **(Many-Argument Workhorses)** (Impact: 6.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Calls & Signatures With Arguments `args: 400`, Function Declarations `func_start: 32`
* *Risk/State:* State Mutation `state_mutation: 256`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 48`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.388
  * `Betweenness (structural):` 0.001512 | `Closeness (structural):` 0.184939
  * `Imports (Out-Degree: 1):` uibase.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/script.h` (CPP | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.205)
- **Top Global Matches:** file_cluster_15: 6.205, file_cluster_11: 7.962, file_cluster_16: 8.552
- **Magnitude:** 376.72 | **LOC:** 598 | **CtrlFlow:** 30.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 10.661; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (80.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.7%), Complexity Load (formerly Cognitive Load) (47.8%)
- **Documentation Coverage:** 96.1538% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetOpName` **(Compute Cores)** (Impact: 160.8)
  * `GetOp` **(Many-Argument Workhorses)** (Impact: 30.6)
  * `operator<<` **(Type Conversions)** (Impact: 8.1)
  * `FindAndDelete` **(Compute Cores)** (Impact: 7.9)
  * `push_int64` **(Compute Cores)** (Impact: 7.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 62
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 141`, Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 22`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 32`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.661
  * `Betweenness (structural):` 0.000588 | `Closeness (structural):` 0.225
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/net.h` (CPP | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.528)
- **Top Global Matches:** file_cluster_12: 6.528, file_cluster_5: 8.319, file_cluster_7: 9.42
- **Magnitude:** 359.16 | **LOC:** 857 | **CtrlFlow:** 9.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); blast radius 14.293; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.0%), Connectivity (formerly Api Exposure) (51.6%)
- **Documentation Coverage:** 97.3684% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `operator<` **(Compute Cores)** (Impact: 12.8)
  * `AdvertStartPublish` **(Many-Argument Workhorses)** (Impact: 11.9)
    * *Intent:* // // Templates for the publish and subscription system. // The object being published as T& obj nee...
  * `IsValid` **(I/O & Config Routines)** (Impact: 11.4)
  * `AdvertStopPublish` **(Generic / Templated Code)** (Impact: 9.5)
  * `CInv` **(Compute Cores)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 77`, Commented-Out Code `dead_code: 3`
* *Architecture:* Public / Exported Surface `api: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 67`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.293
  * `Betweenness (structural):` 0.028706 | `Closeness (structural):` 0.253125
  * `Imports (Out-Degree: 5):` None
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/db.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.502)
- **Top Global Matches:** file_cluster_4: 5.502, file_cluster_15: 8.277, file_cluster_16: 9.918
- **Magnitude:** 357.84 | **LOC:** 609 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **1**; blast radius 18.217; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Debt Markers (formerly Tech Debt) (99.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CWalletDB::LoadWallet` **(Compute Cores)** (Impact: 31.1)
    * *Intent:* // // CWalletDB //
  * `CRITICAL_BLOCK` **(Compute Cores)** (Impact: 30.5)
    * *Intent:* //// todo: shouldn't we catch exceptions and try to recover and continue?
  * `CDB::CDB` **(Many-Argument Workhorses)** (Impact: 29.7)
  * `CTxDB::ReadOwnerTxes` **(Many-Argument Workhorses)** (Impact: 26.2)
  * `CTxDB::LoadBlockIndex` **(I/O & Config Routines)** (Impact: 18.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 28 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 77`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 44`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.217
  * `Betweenness (structural):` 0.032064 | `Closeness (structural):` 0.206633
  * `Imports (Out-Degree: 11):` headers.h
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/uibase.h` (CPP | Tier 0)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.966)
- **Top Global Matches:** file_cluster_11: 5.966, file_cluster_17: 6.852, file_cluster_2: 8.066
- **Magnitude:** 266.9 | **LOC:** 721 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **28**; blast radius 19.768; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (58.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `OnClose` **(Interface Declarations)** (Impact: 1.5)
    * *Intent:* // Virtual event handlers, overide them in your derived class
  * `OnIdle` **(Interface Declarations)** (Impact: 1.5)
  * `OnMouseEvents` **(Interface Declarations)** (Impact: 1.5)
  * `OnPaint` **(Interface Declarations)** (Impact: 1.5)
  * `OnMenuFileExit` **(Interface Declarations)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 250`, Function Declarations `func_start: 117`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Duplicated Logic `duplicate_logic: 52`
* *Architecture:* Public / Exported Surface `api: 81`, Imports & Includes `import: 28`
* *Defense:* Documentation Blocks `doc: 16`, Immutability (const/readonly/final) `immutability_locks: 48`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 19.768
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.245098
  * `Imports (Out-Degree: 0):` bitmap.h, button.h, checkbox.h, choice.h, colour.h, combobox.h, dialog.h, font.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/util.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.693)
- **Top Global Matches:** file_cluster_4: 5.693, file_cluster_15: 8.111, file_cluster_16: 9.386
- **Magnitude:** 265.06 | **LOC:** 380 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **1**; blast radius 52.723; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ParseMoney` **(Compute Cores)** (Impact: 43.6)
  * `FormatMoney` **(Compute Cores)** (Impact: 16.2)
  * `strprintf` **(Compute Cores)** (Impact: 15.4)
  * `AddTimeData` **(Compute Cores)** (Impact: 13.7)
  * `my_snprintf` **(Many-Argument Workhorses)** (Impact: 9.7)
    * *Intent:* // Safer snprintf // - prints up to limit-1 characters // - output string is always null terminated ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 36`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 52.723
  * `Betweenness (structural):` 0.129935 | `Closeness (structural):` 0.389423
  * `Imports (Out-Degree: 3):` headers.h
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/util.h` (CPP | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.785)
- **Top Global Matches:** file_cluster_15: 7.785, file_cluster_11: 8.45, file_cluster_0: 8.572
- **Magnitude:** 177.7 | **LOC:** 400 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); blast radius 111.186; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.4%), Guard Balance (formerly Safety Score) (60.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `OutputDebugStringF` **(Many-Argument Workhorses)** (Impact: 18.7)
  * `HexStr` **(Generic / Templated Code)** (Impact: 8.5)
  * `HexNumStr` **(Generic / Templated Code)** (Impact: 6.5)
  * `Hash` **(Many-Argument Workhorses)** (Impact: 3.4)
  * `roundint` **(Type Conversions)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 34`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 41`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 111.186
  * `Betweenness (structural):` 0.103269 | `Closeness (structural):` 0.50625
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `src/irc.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.252)
- **Top Global Matches:** file_cluster_4: 6.252, file_cluster_6: 8.276, file_cluster_15: 12.513
- **Magnitude:** 174.64 | **LOC:** 289 | **CtrlFlow:** 27.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 8.731; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.6%), Complexity Load (formerly Cognitive Load) (39.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ThreadIRCSeed` **(Compute Cores)** (Impact: 52.1)
  * `RecvLine` **(Compute Cores)** (Impact: 22.5)
  * `RecvUntil` **(Compute Cores)** (Impact: 18.7)
  * `RecvLineIRC` **(Compute Cores)** (Impact: 9.8)
  * `Send` **(Compute Cores)** (Impact: 7.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 1`
* *Defense:* Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.731
  * `Betweenness (structural):` 0.000396 | `Closeness (structural):` 0.153409
  * `Imports (Out-Degree: 6):` headers.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/db.h` (CPP | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.565)
- **Top Global Matches:** file_cluster_15: 6.565, file_cluster_11: 7.776, file_cluster_0: 8.162
- **Magnitude:** 170.26 | **LOC:** 421 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **1**; blast radius 16.218; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (54.2%), Guard Balance (formerly Safety Score) (54.0%), Complexity Load (formerly Cognitive Load) (11.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ReadAtCursor` **(Many-Argument Workhorses)** (Impact: 26.5)
  * `Write` **(Many-Argument Workhorses)** (Impact: 7.3)
  * `Read` **(Type Conversions)** (Impact: 6.6)
  * `Erase` **(Generic / Templated Code)** (Impact: 5.2)
  * `TxnBegin` **(Interface Declarations)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 46`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.218
  * `Betweenness (structural):` 0.009922 | `Closeness (structural):` 0.259615
  * `Imports (Out-Degree: 2):` db_cxx.h
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/market.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.138)
- **Top Global Matches:** file_cluster_15: 6.138, file_cluster_11: 7.793, file_cluster_16: 8.072
- **Magnitude:** 120.42 | **LOC:** 265 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 11.215; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (87.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AddAtomsAndPropagate` **(Many-Argument Workhorses)** (Impact: 18.4)
  * `CUser::AddAtom` **(Compute Cores)** (Impact: 15.5)
  * `CReview::AcceptReview` **(I/O & Config Routines)** (Impact: 7.8)
  * `AdvertInsert` **(Compute Cores)** (Impact: 5.6)
  * `CProduct::CheckProduct` **(I/O & Config Routines)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 20`, Commented-Out Code `dead_code: 6`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.215
  * `Betweenness (structural):` 0.00624 | `Closeness (structural):` 0.194712
  * `Imports (Out-Degree: 7):` headers.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/base58.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.833)
- **Top Global Matches:** file_cluster_15: 4.833, file_cluster_16: 7.407, file_cluster_11: 7.89
- **Magnitude:** 118.42 | **LOC:** 202 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 12.521; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.4%), Guard Balance (formerly Safety Score) (65.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DecodeBase58` **(Compute Cores)** (Impact: 23.0)
  * `EncodeBase58` **(Compute Cores)** (Impact: 10.5)
  * `DecodeBase58Check` **(Compute Cores)** (Impact: 7.8)
  * `AddressToHash160` **(Compute Cores)** (Impact: 7.6)
  * `DecodeBase58` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.521
  * `Betweenness (structural):` 0.001411 | `Closeness (structural):` 0.241071
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/sha.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.693)
- **Top Global Matches:** file_cluster_15: 5.693, file_cluster_17: 7.002, file_cluster_2: 7.695
- **Magnitude:** 81.24 | **LOC:** 555 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 204.256; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (82.9%), Complexity Load (formerly Cognitive Load) (69.5%), Guard Balance (formerly Safety Score) (55.1%), Debt Markers (formerly Tech Debt) (37.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SHA512::Transform` **(Many-Argument Workhorses)** (Impact: 7.2)
  * `SHA256::Transform` **(Compute Cores)** (Impact: 4.7)
  * `SHA512_SSE2_Transform` **(Many-Argument Workhorses)** (Impact: 3.7)
    * *Intent:* // put assembly version in separate function, otherwise MSVC 2005 SP1 doesn't generate correct code ...
  * `SHA1::Transform` **(Many-Argument Workhorses)** (Impact: 3.6)
  * `SHA384::InitState` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 41`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 204.256
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.260417
  * `Imports (Out-Degree: 1):` assert.h, memory.h, sha.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/key.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.729)
- **Top Global Matches:** file_cluster_15: 5.729, file_cluster_11: 7.023, file_cluster_16: 8.149
- **Magnitude:** 64.32 | **LOC:** 157 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); blast radius 14.069; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.7%), Mutation Surface (formerly State Flux) (42.0%), Connectivity (formerly Api Exposure) (40.9%), Complexity Load (formerly Cognitive Load) (14.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Sign` **(Parameter Forwarders)** (Impact: 4.3)
  * `Verify` **(Parameter Forwarders)** (Impact: 4.3)
  * `Sign` **(Compute Cores)** (Impact: 4.0)
  * `Verify` **(Compute Cores)** (Impact: 3.8)
  * `GetPrivKey` **(I/O & Config Routines)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 7`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.069
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.268601
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/ui.h` (CPP | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.239)
- **Top Global Matches:** file_cluster_12: 6.239, file_cluster_11: 7.269, file_cluster_15: 8.209
- **Magnitude:** 52.2 | **LOC:** 419 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 9.876; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (86.8%), Guard Balance (formerly Safety Score) (52.3%), Connectivity (formerly Api Exposure) (30.9%), Complexity Load (formerly Cognitive Load) (2.4%)
- **Documentation Coverage:** 93.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CGetTextFromUserDialog` **(Many-Argument Workhorses)** (Impact: 6.2)
    * *Intent:* /** Constructor */
  * `OnKeyDown` **(Compute Cores)** (Impact: 6.0)
  * `OnKeyDown` **(Interface Declarations)** (Impact: 1.5)
  * `OnKeyDown` **(Interface Declarations)** (Impact: 1.5)
    * *Intent:* // Event handlers
  * `OnKeyDown` **(Interface Declarations)** (Impact: 1.5)
    * *Intent:* // Event handlers
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 149`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 2`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 17`
* *Defense:* Documentation Blocks `doc: 14`, Immutability (const/readonly/final) `immutability_locks: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.876
  * `Betweenness (structural):` 0.024194 | `Closeness (structural):` 0.215426
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/market.h` (CPP | Tier 0)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.18)
- **Top Global Matches:** file_cluster_11: 5.18, file_cluster_2: 7.019, file_cluster_17: 7.175
- **Magnitude:** 38.48 | **LOC:** 183 | **CtrlFlow:** 5.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 11.238; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (78.5%), Guard Balance (formerly Safety Score) (56.1%), Connectivity (formerly Api Exposure) (39.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SetNull` **(Interface Declarations)** (Impact: 1.4)
  * `CReview` **(I/O & Config Routines)** (Impact: 1.4)
  * `CProduct` **(I/O & Config Routines)** (Impact: 1.3)
  * `GetAtomCount` **(Interface Declarations)** (Impact: 1.2)
  * `CUser` **(I/O & Config Routines)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 13`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* Public / Exported Surface `api: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.238
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.235465
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/sha.h` (CPP | Tier 0)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.607)
- **Top Global Matches:** file_cluster_11: 6.607, file_cluster_17: 7.067, file_cluster_15: 7.219
- **Magnitude:** 32.0 | **LOC:** 178 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **1**; blast radius 230.733; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (49.7%), Connectivity (formerly Api Exposure) (42.1%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ByteReverse` **(Parameter Forwarders)** (Impact: 2.4)
  * `ByteReverse` **(Parameter Forwarders)** (Impact: 2.3)
  * `rotlFixed` **(Generic / Templated Code)** (Impact: 2.0)
  * `rotrFixed` **(Generic / Templated Code)** (Impact: 2.0)
  * `ByteReverse` **(Parameter Forwarders)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 230.733
  * `Betweenness (structural):` 0.011257 | `Closeness (structural):` 0.347222
  * `Imports (Out-Degree: 1):` stdlib.h
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 5.873)
- **Top Global Matches:** file_cluster_7: 5.873, file_cluster_12: 7.534, file_cluster_5: 9.359
- **Magnitude:** 19.84 | **LOC:** 84 | **CtrlFlow:** 5.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (68.5%), Debt Markers (formerly Tech Debt) (36.0%), Dead Code Surface (formerly Dead Code) (17.7%), Connectivity (formerly Api Exposure) (4.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `obj/ui_res.o` **(Interface Declarations)** (Impact: 1.4)
  * `all` **(State Mutators)** (Impact: 1.1)
  * `headers.h.gch` **(I/O & Config Routines)** (Impact: 1.1)
  * `obj/util.o` **(I/O & Config Routines)** (Impact: 1.1)
  * `obj/script.o` **(I/O & Config Routines)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.553
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/ui.cpp` (CPP) | Magnitude: 1885.14 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1904), Branches & Conditionals (branch: 353), State Mutation (state_mutation: 328), Pointers & Addressing (pointers: 327)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/uibase.cpp` (CPP) | Magnitude: 390.42 | Delta: **0.143** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1184), Pointers & Addressing (pointers: 868), Calls & Signatures With Arguments (args: 400), Variable Declarations (core_var_decl: 259)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/util.cpp` -> **Severity: 12.993** (Bridge: 0.1299 * Flux: 99.9997%)
- `src/util.h` -> **Severity: 10.167** (Bridge: 0.1033 * Flux: 98.4507%)
- `src/main.cpp` -> **Severity: 4.203** (Bridge: 0.042 * Flux: 99.9986%)
- `src/ui.cpp` -> **Severity: 3.86** (Bridge: 0.0386 * Flux: 99.9903%)
- `src/net.cpp` -> **Severity: 3.446** (Bridge: 0.0345 * Flux: 99.9902%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/util.h` -> **Severity: 30.387** (Embedded: 0.5062 * Error Risk: 60.0237%)
- `src/util.cpp` -> **Severity: 26.307** (Embedded: 0.3894 * Error Risk: 67.5536%)
- `src/serialize.h` -> **Severity: 23.709** (Embedded: 0.375 * Error Risk: 63.2245%)
- `src/uint256.h` -> **Severity: 18.769** (Embedded: 0.2531 * Error Risk: 74.151%)
- `src/bignum.h` -> **Severity: 17.883** (Embedded: 0.2686 * Error Risk: 66.5787%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/sha.h` -> **Severity: 23073.3** (Blast Radius: 230.733 * Doc Risk: 100.0%)
- `src/sha.cpp` -> **Severity: 20425.6** (Blast Radius: 204.256 * Doc Risk: 100.0%)
- `src/util.h` -> **Severity: 11118.6** (Blast Radius: 111.186 * Doc Risk: 100.0%)
- `src/serialize.h` -> **Severity: 5510.3** (Blast Radius: 55.103 * Doc Risk: 100.0%)
- `src/util.cpp` -> **Severity: 5272.3** (Blast Radius: 52.723 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`memory_alloc`:** 291 literal sites + 1 sites through wrappers = 292

- `AddOrphanTx` (function, memory_alloc, primitive): 1 call sites in 1 files -- `src/main.cpp`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3865 call pairs -- scoped 30.7%, unique 2.6%, ambiguous 16.4%, external 50.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| cpp | 3865 | 30.7% | 2.6% | 16.4% | 50.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 12 source files by call graph, 16 headers by include count, 5 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/util.cpp` | 10 | 99 | 97 |
| `src/net.cpp` | 6 | 29 | 39 |
| `src/db.cpp` | 4 (+1 possible) | 18 | 21 |
| `src/main.cpp` | 4 | 25 | 34 |
| `src/market.cpp` | 3 | 6 | 7 |

| Header | Files that include it |
|---|---|
| `src/headers.h` | 8 |
| `src/sha.h` | 3 |
| `src/uibase.h` | 2 |
| `src/base58.h` | 1 |
| `src/bignum.h` | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| openssl | 6 | 76 | 28 |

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
