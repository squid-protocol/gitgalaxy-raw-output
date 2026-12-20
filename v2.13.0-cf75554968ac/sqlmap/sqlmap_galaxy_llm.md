# ARCHITECTURAL_BRIEF: sqlmap
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/sqlmapproject/sqlmap.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 510 analyzed artifact(s), 39974 LOC.
- **Load-bearing artifact:** `lib/core/enums.py` -- 200 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `lib/core/common.py` -- pulls in 70 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lib/core/common.py` at magnitude 6517.94 (structural weight, not risk).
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
| Total Artifacts | 653 |
| Analyzed Artifacts (Scanned) | 510 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 143 |
| Total LOC | 39974 |
| Volatility Index | 0.004 |
| % Scanned of codebase = | 78.1% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3126 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2814 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.6919 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 7 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 412 | 38946 | 80.8% |
| MARKDOWN | 34 | 0 | 6.7% |
| PLAINTEXT | 15 | 0 | 2.9% |
| XML | 15 | 0 | 2.9% |
| SHELL | 12 | 236 | 2.4% |
| SQLITE | 10 | 30 | 2.0% |
| YAML | 3 | 330 | 0.6% |
| CPP | 3 | 27 | 0.6% |
| DB2_SQL | 2 | 7 | 0.4% |
| C | 2 | 353 | 0.4% |
| POSTGRESQL | 1 | 14 | 0.2% |
| PERL | 1 | 31 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 510 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Parameter Forwarders Files 27%, Data / Markup / Trivial 27%, Compute Cores Files 22%, Large Core Modules (2) 8%, Large Core Modules (3) 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 461 | 90.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 49 | 9.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 143*

**Composition by Extension & Reason:**
- `.py`: 75x Excluded (ignored directory: thirdparty), 1x Excluded (Saturation: Line 29 exceeds 500 chars)
- `.so_`: 27x Excluded (Unsupported Extension: '.so_')
- `.dll_`: 6x Excluded (Unsupported Extension: '.dll_')
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: thirdparty)
- `.xml`: 1x Excluded (Massive Static Asset Blob: 4246 LOC), 1x Excluded (Static Asset Blob without Intent: 1613 LOC), 1x Excluded (Static Asset Blob without Intent: 1576 LOC)
- `.txt`: 1x Excluded (Lexical Monotony: High structural repetition detected in 2855 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 3423 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 10181 LOC)
- `.exe_`: 3x Excluded (Unsupported Extension: '.exe_')
- `.asp_`: 2x Excluded (Unsupported Extension: '.asp_')
- `.aspx_`: 2x Excluded (Unsupported Extension: '.aspx_')
- `.cfm_`: 2x Excluded (Unsupported Extension: '.cfm_')
- `.jsp_`: 2x Excluded (Unsupported Extension: '.jsp_')
- `.php_`: 2x Excluded (Unsupported Extension: '.php_')
- `.tx_`: 1x Excluded (Unsupported Extension: '.tx_')
- `.wav`: 1x Excluded (Explicitly Denied Extension: '.wav')
- `.sln`: 1x Unsupported Format (.sln)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 96.2 | 24.6 | 7.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.6 | 50.8 | 54.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 95.9 | 14.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 13.2 | 2.4 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 24.5 | 20.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 66.4 | 91.7 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 7.3 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.4 | 0.7 | 0.8 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 4.6 | 5.2 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 62.2 | 73.4 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 494 | 81 | 2 | `lib/core/common.py` |
| cleanup | 309 | 76 | 2 | `lib/core/common.py` |
| guards | 1885 | 126 | 10 | `lib/core/common.py` |
| danger | 1524 | 184 | 7 | `lib/core/option.py` |
| concurrency | 117 | 27 | 0 | `lib/utils/brute.py` |
| connectivity | 1970 | 385 | 6 | `lib/core/common.py` |
| io | 302 | 61 | 1 | `lib/core/common.py` |
| crypto | 11 | 6 | 0 | `lib/utils/hash.py` |
| ipc | 47 | 17 | 0 | `lib/core/update.py` |
| time | 83 | 30 | 0 | `lib/techniques/blind/inference.py` |
| serialization | 22 | 7 | 0 | `lib/core/common.py` |
| regex | 729 | 108 | 2 | `lib/core/common.py` |
| events | 1286 | 151 | 7 | `lib/controller/checks.py` |
| tests | 5 | 3 | 0 | `sqlmap.py` |
| docs | 1088 | 410 | 2 | `lib/core/common.py` |
| debt | 105 | 31 | 0 | `lib/utils/sgmllib.py` |
| mutation | 23765 | 386 | 90 | `lib/core/common.py` |
| dead_code | 173 | 104 | 2 | `extra/vulnserver/vulnserver.py` |
| credential | 18 | 8 | 0 | `lib/core/settings.py` |
| threat | 6 | 4 | 0 | `lib/core/settings.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `lib/core/common.py` (Hits: 44)
- `lib/core/option.py` (Hits: 20)
- `extra/icmpsh/icmpsh_m.py` (Hits: 17)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **enums.py** (`lib/core/enums.py`) — 200 inbound connections
2. **data.py** (`lib/core/data.py`) — 174 inbound connections
3. **common.py** (`lib/core/common.py`) — 162 inbound connections
4. **exception.py** (`lib/core/exception.py`) — 137 inbound connections
5. **settings.py** (`lib/core/settings.py`) — 135 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **common.py** (`lib/core/common.py`) — 70 outbound dependencies
2. **option.py** (`lib/core/option.py`) — 57 outbound dependencies
3. **handler.py** (`lib/controller/handler.py`) — 37 outbound dependencies
4. **connect.py** (`lib/request/connect.py`) — 35 outbound dependencies
5. **patch.py** (`lib/core/patch.py`) — 34 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `queryPage` **(Many-Argument Workhorses)** (@ `lib/request/connect.py`) -> Impact: **1270.6** | LOC: 624
  * *Intent:* """ This method calls a function to get the target URL page content and returns its page ratio (0 <= ratio <= 1) or a boolean value representing False...
- `bisection` **(Many-Argument Workhorses)** (@ `lib/techniques/blind/inference.py`) -> Impact: **783.0** | LOC: 670
  * *Intent:* """ Bisection algorithm that can be used to perform blind SQL injection on an affected host """
- `checkSqlInjection` **(Many-Argument Workhorses)** (@ `lib/controller/checks.py`) -> Impact: **659.6** | LOC: 753
  * *Intent:* # Store here the details about boundaries and payload used to # successfully inject injection = InjectionDict() # Localized thread data needed for som...
- `getColumns` **(Many-Argument Workhorses)** (@ `plugins/generic/databases.py`) -> Impact: **531.2** | LOC: 484
- `getPage` **(Many-Argument Workhorses)** (@ `lib/request/connect.py`) -> Impact: **449.3** | LOC: 755
  * *Intent:* """ This method connects to the target URL or proxy and returns the target URL page content """
- `getValue` **(Many-Argument Workhorses)** (@ `lib/request/inject.py`) -> Impact: **395.2** | LOC: 183
  * *Intent:* """ Called each time sqlmap inject a SQL query on the SQL injection affected parameter. """
- `dumpTable` **(Many-Argument Workhorses)** (@ `plugins/generic/entries.py`) -> Impact: **275.5** | LOC: 418
- `getChar` **(Many-Argument Workhorses)** (@ `lib/techniques/blind/inference.py`) -> Impact: **250.2** | LOC: 242
  * *Intent:* """ continuousOrder means that distance between each two neighbour's numerical values is exactly 1 """
- `start` **(I/O & Config Routines)** (@ `lib/controller/controller.py`) -> Impact: **248.3** | LOC: 527
  * *Intent:* """ This function calls a function that performs checks on both URL stability and all GET, POST, Cookie and User-Agent parameters to check if they are...
- `getPrivileges` **(Many-Argument Workhorses)** (@ `plugins/generic/users.py`) -> Impact: **234.6** | LOC: 292

*Function archetypes referenced above:*
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `lib/core` | 32 | 18470.16 | 43.5% | 0.5% |
| `plugins/generic` | 13 | 6884.7 | 59.97% | 0.0% |
| `lib/utils` | 21 | 6668.96 | 59.43% | 4.57% |
| `lib/request` | 15 | 6539.42 | 46.06% | 7.62% |
| `lib/controller` | 5 | 3543.08 | 53.77% | 0.0% |
| `lib/takeover` | 8 | 2675.98 | 58.79% | 1.24% |
| `tamper` | 70 | 2135.54 | 23.62% | 62.99% |
| `lib/techniques/blind` | 2 | 1771.0 | 39.67% | 0.0% |
| `lib/techniques/union` | 3 | 1625.52 | 50.22% | 0.0% |
| `plugins/dbms/mssqlserver` | 7 | 1299.86 | 38.22% | 11.68% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `lib/utils/sgmllib.py` -> **95.9181%** Exposure
- `plugins/dbms/sqlite/connector.py` -> **93.5379%** Exposure
- `plugins/dbms/access/connector.py` -> **81.7574%** Exposure
- `plugins/dbms/cratedb/connector.py` -> **81.7574%** Exposure
- `plugins/dbms/cubrid/connector.py` -> **81.7574%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `extra/cloak/cloak.py` -> **100.0%** Exposure
- `extra/dbgtool/dbgtool.py` -> **100.0%** Exposure
- `extra/icmpsh/icmpsh_m.py` -> **100.0%** Exposure
- `extra/vulnserver/vulnserver.py` -> **100.0%** Exposure
- `lib/controller/checks.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `extra/vulnserver/vulnserver.py` -> **5** Orphaned Functions | **0** Duplicates
- `lib/utils/sgmllib.py` -> **5** Orphaned Functions | **0** Duplicates
- `plugins/dbms/sqlite/connector.py` -> **3** Orphaned Functions | **0** Duplicates
- `plugins/dbms/access/connector.py` -> **2** Orphaned Functions | **0** Duplicates
- `plugins/dbms/cache/connector.py` -> **2** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `lib/core/settings.py` -> **99.9998%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### 📡 API Network Audit (Set Theory)
- **Shadow APIs (Critical):** `0` undocumented endpoints actively listening.
- **Ghost APIs (Bloat):** `12` endpoints documented but missing from code.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `12` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2516` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lib/core/common.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.548)
- **Top Global Matches:** file_cluster_4: 7.548, file_cluster_12: 10.833, file_cluster_6: 12.085
- **Magnitude:** 6517.94 | **LOC:** 5657 | **CtrlFlow:** 39.4% | **Authorship Centralization:** 90.0%
- **Blast Radius:** changing it is visible to **162** in-repo importer(s); it depends on **70**; blast radius 38.848; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 18.8053% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseRequestFile` **(Many-Argument Workhorses)** (Impact: 140.3)
    * *Intent:* """ Parses WebScarab and Burp logs and adds results to the target URL list >>> handle, reqFile = tem...
  * `paramToDict` **(Many-Argument Workhorses)** (Impact: 131.6)
    * *Intent:* """ Split the parameters into names and values, check if these parameters are within the testable pa...
  * `findPageForms` **(Many-Argument Workhorses)** (Impact: 107.3)
    * *Intent:* """ Parses given page content for possible forms (Note: still not implemented for Python3) >>> findP...
  * `_parseBurpLog` **(Compute Cores)** (Impact: 99.4)
    * *Intent:* """ Parses Burp logs """
  * `readInput` **(Many-Argument Workhorses)** (Impact: 89.5)
    * *Intent:* """ Reads input from terminal """
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 1054 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 3357
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1004`, Structural Keywords (return/def/void/export) `structural_boundaries: 951`, Calls & Signatures With Arguments `args: 228`, Function Declarations `func_start: 221`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 79`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 1249`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 44`, Public / Exported Surface `api: 212`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 208`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 190`, Documentation Blocks `doc: 175`, Resource Cleanup (close/free/dispose) `cleanup: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 38.848
  * `Betweenness (structural):` 0.013275 | `Closeness (structural):` 0.401154
  * `Imports (Out-Degree: 18):` __future__, _mssql, binascii, codecs, contextlib, copy, ctypes, curses...
  * `Imported By (In-Degree: 162):` (Excluded from Brief to save tokens)

### `lib/core/option.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.874)
- **Top Global Matches:** file_cluster_6: 8.874, file_cluster_4: 13.95, file_cluster_8: 14.766
- **Magnitude:** 3474.0 | **LOC:** 3000 | **CtrlFlow:** 31.8% | **Authorship Centralization:** 87.5%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **57**; blast radius 1.119; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.1%)
- **Documentation Coverage:** 45.7627% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_basicOptionValidation` **(I/O & Config Routines)** (Impact: 170.2)
  * `_cleanupOptions` **(I/O & Config Routines)** (Impact: 112.2)
    * *Intent:* """ Cleanup configuration attributes. """
  * `_setMetasploit` **(I/O & Config Routines)** (Impact: 45.9)
  * `_mergeOptions` **(Many-Argument Workhorses)** (Impact: 44.2)
    * *Intent:* """ Merge command line options with configuration file and default options. @param inputOptions: opt...
  * `_setHTTPHandlers` **(I/O & Config Routines)** (Impact: 39.0)
    * *Intent:* """ Check and set the HTTP/SOCKS proxy for all HTTP requests. """
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 702 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 2389
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 576`, Structural Keywords (return/def/void/export) `structural_boundaries: 476`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 83`, State Mutation `state_mutation: 985`
* *Architecture:* File & Network I/O `io: 20`, Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 161`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 107`, Documentation Blocks `doc: 40`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.119
  * `Betweenness (structural):` 0.000834 | `Closeness (structural):` 0.010478
  * `Imports (Out-Degree: 31):` __future__, codecs, collections, functools, glob, inspect, json, lib.controller.checks...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/request/connect.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.528)
- **Top Global Matches:** file_cluster_8: 6.528, file_cluster_6: 14.334, file_cluster_4: 23.035
- **Magnitude:** 3408.02 | **LOC:** 1659 | **CtrlFlow:** 48.0% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **35**; blast radius 3.156; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.2%), Guard Balance (formerly Safety Score) (90.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 45.4545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `queryPage` **(Many-Argument Workhorses)** (Impact: 1270.6)
    * *Intent:* """ This method calls a function to get the target URL page content and returns its page ratio (0 <=...
  * `getPage` **(Many-Argument Workhorses)** (Impact: 449.3)
    * *Intent:* """ This method connects to the target URL or proxy and returns the target URL page content """
  * `_connReadProxy` **(Stateful Encapsulated Methods)** (Impact: 27.6)
  * `_retryProxy` **(Compute Cores)** (Impact: 24.1)
  * `_randomizeParameter` **(Stateful Encapsulated Methods)** (Impact: 11.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 497 instances
* *State Mutation (weighted view):* 1566
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 475`, Structural Keywords (return/def/void/export) `structural_boundaries: 347`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 572`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 5`, Imports & Includes `import: 136`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.156
  * `Betweenness (structural):` 0.004316 | `Closeness (structural):` 0.139354
  * `Imports (Out-Degree: 16):` binascii, httpx, inspect, lib.core.agent, lib.core.common, lib.core.compat, lib.core.convert, lib.core.data...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `lib/controller/checks.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.863)
- **Top Global Matches:** file_cluster_8: 7.863, file_cluster_3: 18.084, file_cluster_6: 19.174
- **Magnitude:** 2304.64 | **LOC:** 1600 | **CtrlFlow:** 44.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **28**; blast radius 1.041; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.6%), Guard Balance (formerly Safety Score) (89.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 51.5152% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `checkSqlInjection` **(Many-Argument Workhorses)** (Impact: 659.6)
    * *Intent:* # Store here the details about boundaries and payload used to # successfully inject injection = Inje...
  * `heuristicCheckSqlInjection` **(Many-Argument Workhorses)** (Impact: 84.3)
  * `checkConnection` **(Compute Cores)** (Impact: 68.2)
  * `checkFalsePositives` **(Compute Cores)** (Impact: 35.8)
    * *Intent:* """ Checks for false positives (only in single special cases) """
  * `checkDynamicContent` **(Many-Argument Workhorses)** (Impact: 25.3)
    * *Intent:* """ This function checks for the dynamic content in the provided pages """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 390 instances
* *State Mutation (weighted view):* 1277
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 345`, Structural Keywords (return/def/void/export) `structural_boundaries: 290`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 497`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 15`, Imports & Includes `import: 98`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.041
  * `Betweenness (structural):` 0.000433 | `Closeness (structural):` 0.009946
  * `Imports (Out-Degree: 20):` copy, extra.beep.beep, lib.core.agent, lib.core.common, lib.core.compat, lib.core.convert, lib.core.data, lib.core.datatype...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/core/agent.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.741)
- **Top Global Matches:** file_cluster_8: 9.741, file_cluster_3: 14.854, file_cluster_6: 22.029
- **Magnitude:** 2267.22 | **LOC:** 1285 | **CtrlFlow:** 47.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **11**; blast radius 5.061; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.7%)
- **Documentation Coverage:** 29.4118% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `payload` **(Many-Argument Workhorses)** (Impact: 217.8)
    * *Intent:* """ This method replaces the affected parameter with the SQL injection statement to request """
  * `limitQuery` **(Many-Argument Workhorses)** (Impact: 130.4)
    * *Intent:* """ Take in input a query string and return its limited query string. Example: Input: SELECT user FR...
  * `forgeUnionQuery` **(Many-Argument Workhorses)** (Impact: 121.0)
    * *Intent:* """ Take in input an query (pseudo query) string and return its processed UNION ALL SELECT query. Ex...
  * `concatQuery` **(Many-Argument Workhorses)** (Impact: 87.4)
    * *Intent:* """ Take in input a query string and return its processed nulled, casted and concatenated query stri...
  * `prefixQuery` **(Many-Argument Workhorses)** (Impact: 70.9)
    * *Intent:* """ This method defines how the input expression has to be escaped to perform the injection dependin...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 383 instances
* *State Mutation (weighted view):* 1185
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 306`, Structural Keywords (return/def/void/export) `structural_boundaries: 177`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 419`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 53`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.061
  * `Betweenness (structural):` 0.000318 | `Closeness (structural):` 0.150276
  * `Imports (Out-Degree: 9):` lib.core.common, lib.core.compat, lib.core.convert, lib.core.data, lib.core.dicts, lib.core.enums, lib.core.exception, lib.core.settings...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `plugins/generic/databases.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 10.748)
- **Top Global Matches:** file_cluster_3: 10.748, file_cluster_8: 16.096, file_cluster_6: 28.484
- **Magnitude:** 2090.22 | **LOC:** 1125 | **CtrlFlow:** 47.9% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 1.727; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (92.8%), Complexity Load (formerly Cognitive Load) (86.4%), Mutation Surface (formerly State Flux) (85.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getColumns` **(Many-Argument Workhorses)** (Impact: 531.2)
  * `getTables` **(Many-Argument Workhorses)** (Impact: 210.4)
  * `getDbs` **(Compute Cores)** (Impact: 74.9)
  * `getStatements` **(Compute Cores)** (Impact: 47.7)
  * `_tableGetCount` **(Stateful Encapsulated Methods)** (Impact: 21.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 365 instances
* *State Mutation (weighted view):* 1135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 365`, Structural Keywords (return/def/void/export) `structural_boundaries: 150`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 405`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 50`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.727
  * `Betweenness (structural):` 0.000204 | `Closeness (structural):` 0.047282
  * `Imports (Out-Degree: 10):` lib.core.agent, lib.core.common, lib.core.data, lib.core.decorators, lib.core.dicts, lib.core.enums, lib.core.exception, lib.core.settings...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/techniques/blind/inference.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.174)
- **Top Global Matches:** file_cluster_3: 6.174, file_cluster_8: 20.67, file_cluster_6: 33.608
- **Magnitude:** 1759.96 | **LOC:** 758 | **CtrlFlow:** 47.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 1.332; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.3%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bisection` **(Many-Argument Workhorses)** (Impact: 783.0)
    * *Intent:* """ Bisection algorithm that can be used to perform blind SQL injection on an affected host """
  * `getChar` **(Many-Argument Workhorses)** (Impact: 250.2)
    * *Intent:* """ continuousOrder means that distance between each two neighbour's numerical values is exactly 1 "...
  * `blindThread` **(I/O & Config Routines)** (Impact: 28.1)
  * `tryHint` **(Compute Cores)** (Impact: 14.0)
  * `validateChar` **(Compute Cores)** (Impact: 13.6)
    * *Intent:* """ Used in inference - in time-based SQLi if original and retrieved value are not equal there will ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 206 instances
* *State Mutation (weighted view):* 646
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 196`, Structural Keywords (return/def/void/export) `structural_boundaries: 154`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 234`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 56`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.332
  * `Betweenness (structural):` 0.000928 | `Closeness (structural):` 0.121162
  * `Imports (Out-Degree: 12):` __future__, lib.core.agent, lib.core.common, lib.core.data, lib.core.enums, lib.core.exception, lib.core.settings, lib.core.threads...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/utils/hash.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.553)
- **Top Global Matches:** file_cluster_6: 7.553, file_cluster_4: 11.13, file_cluster_8: 16.321
- **Magnitude:** 1599.2 | **LOC:** 1331 | **CtrlFlow:** 34.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **29**; blast radius 1.176; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.6%)
- **Documentation Coverage:** 25.6757% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dictionaryAttack` **(Many-Argument Workhorses)** (Impact: 149.4)
  * `_bruteProcessVariantA` **(Many-Argument Workhorses)** (Impact: 76.6)
  * `_bruteProcessVariantB` **(Many-Argument Workhorses)** (Impact: 76.0)
  * `attackDumpedTable` **(I/O & Config Routines)** (Impact: 52.2)
  * `unix_md5_passwd` **(Many-Argument Workhorses)** (Impact: 37.1)
    * *Intent:* """ Reference(s): http://www.sabren.net/code/python/crypt/md5crypt.py >>> unix_md5_passwd(password='...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 273 instances
* *Async & Concurrency (weighted view):* 30
* *State Mutation (weighted view):* 862
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 241`, Structural Keywords (return/def/void/export) `structural_boundaries: 253`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 316`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 33`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 74`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 28`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.176
  * `Betweenness (structural):` 0.00027 | `Closeness (structural):` 0.04002
  * `Imports (Out-Degree: 10):` Crypto.Cipher.DES, __future__, base64, binascii, crypt, gc, hashlib, lib.core.common...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/request/inject.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.681)
- **Top Global Matches:** file_cluster_8: 5.681, file_cluster_6: 14.16, file_cluster_3: 22.968
- **Magnitude:** 1187.24 | **LOC:** 567 | **CtrlFlow:** 45.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **56** in-repo importer(s); it depends on **22**; blast radius 9.774; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.6%)
- **Documentation Coverage:** 61.5385% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getValue` **(Many-Argument Workhorses)** (Impact: 395.2)
    * *Intent:* """ Called each time sqlmap inject a SQL query on the SQL injection affected parameter. """
  * `_goInferenceProxy` **(Many-Argument Workhorses)** (Impact: 151.4)
    * *Intent:* """ Retrieve the output of a SQL query characted by character taking advantage of an blind SQL injec...
  * `_goInference` **(Many-Argument Workhorses)** (Impact: 81.7)
  * `_goInferenceFields` **(Many-Argument Workhorses)** (Impact: 23.5)
  * `goStacked` **(Compute Cores)** (Impact: 14.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 149 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 468
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 152`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 170`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 60`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.774
  * `Betweenness (structural):` 0.010604 | `Closeness (structural):` 0.183857
  * `Imports (Out-Degree: 18):` __future__, lib.core.agent, lib.core.bigarray, lib.core.common, lib.core.compat, lib.core.data, lib.core.decorators, lib.core.dicts...
  * `Imported By (In-Degree: 56):` (Excluded from Brief to save tokens)

### `plugins/generic/search.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 12.122)
- **Top Global Matches:** file_cluster_3: 12.122, file_cluster_8: 31.113, file_cluster_1: 40.891
- **Magnitude:** 1054.86 | **LOC:** 641 | **CtrlFlow:** 41.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 1.727; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (95.6%), Complexity Load (formerly Cognitive Load) (82.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `searchColumn` **(Compute Cores)** (Impact: 143.9)
  * `searchTable` **(Compute Cores)** (Impact: 113.4)
  * `searchDb` **(Compute Cores)** (Impact: 51.2)
  * `search` **(Compute Cores)** (Impact: 12.1)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 230 instances
* *State Mutation (weighted view):* 717
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 178`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 257`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.727
  * `Betweenness (structural):` 0.000157 | `Closeness (structural):` 0.047282
  * `Imports (Out-Degree: 8):` lib.core.agent, lib.core.common, lib.core.data, lib.core.enums, lib.core.exception, lib.core.settings, lib.request, lib.utils.brute...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/controller/controller.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.201)
- **Top Global Matches:** file_cluster_8: 9.201, file_cluster_6: 14.972, file_cluster_4: 23.205
- **Magnitude:** 1030.26 | **LOC:** 795 | **CtrlFlow:** 47.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 0.92; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.8%), Complexity Load (formerly Cognitive Load) (82.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 55.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start` **(I/O & Config Routines)** (Impact: 248.3)
    * *Intent:* """ This function calls a function that performs checks on both URL stability and all GET, POST, Coo...
  * `_selectInjection` **(I/O & Config Routines)** (Impact: 21.1)
    * *Intent:* """ Selection function for injection place, parameters and type. """
  * `_randomFillBlankFields` **(Stateful Encapsulated Methods)** (Impact: 15.0)
  * `_formatInjection` **(Stateful Encapsulated Methods)** (Impact: 14.0)
  * `_saveToHashDB` **(Stateful Encapsulated Methods)** (Impact: 13.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 220 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 683
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 202`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 243`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 71`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.92
  * `Betweenness (structural):` 0.001655 | `Closeness (structural):` 0.00262
  * `Imports (Out-Degree: 12):` __future__, lib.controller.action, lib.controller.checks, lib.core.agent, lib.core.common, lib.core.compat, lib.core.data, lib.core.decorators...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `plugins/generic/users.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 11.528)
- **Top Global Matches:** file_cluster_3: 11.528, file_cluster_8: 14.025, file_cluster_6: 26.464
- **Magnitude:** 1010.78 | **LOC:** 676 | **CtrlFlow:** 50.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **15**; blast radius 1.727; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.8%), Complexity Load (formerly Cognitive Load) (84.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getPrivileges` **(Many-Argument Workhorses)** (Impact: 234.6)
  * `getPasswordHashes` **(Compute Cores)** (Impact: 123.4)
  * `getUsers` **(Compute Cores)** (Impact: 48.7)
  * `isDba` **(Compute Cores)** (Impact: 20.2)
  * `getCurrentUser` **(Parameter Forwarders)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 179 instances
* *State Mutation (weighted view):* 559
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 187`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 201`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 43`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.727
  * `Betweenness (structural):` 0.000487 | `Closeness (structural):` 0.047282
  * `Imports (Out-Degree: 13):` lib.core.agent, lib.core.common, lib.core.compat, lib.core.convert, lib.core.data, lib.core.dicts, lib.core.enums, lib.core.exception...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `plugins/generic/entries.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 11.585)
- **Top Global Matches:** file_cluster_3: 11.585, file_cluster_8: 30.901, file_cluster_1: 40.746
- **Magnitude:** 1004.72 | **LOC:** 647 | **CtrlFlow:** 39.1% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **15**; blast radius 1.795; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dumpTable` **(Many-Argument Workhorses)** (Impact: 275.5)
  * `dumpFoundColumn` **(Many-Argument Workhorses)** (Impact: 59.2)
  * `dumpFoundTables` **(Compute Cores)** (Impact: 35.8)
  * `dumpAll` **(Defensive Guards)** (Impact: 17.6)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 187 instances
* *State Mutation (weighted view):* 599
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 165`, Structural Keywords (return/def/void/export) `structural_boundaries: 121`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 225`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.795
  * `Betweenness (structural):` 0.000503 | `Closeness (structural):` 0.049184
  * `Imports (Out-Degree: 12):` lib.core.agent, lib.core.bigarray, lib.core.common, lib.core.convert, lib.core.data, lib.core.dicts, lib.core.enums, lib.core.exception...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/core/target.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.501)
- **Top Global Matches:** file_cluster_6: 8.501, file_cluster_4: 9.518, file_cluster_12: 15.919
- **Magnitude:** 927.98 | **LOC:** 782 | **CtrlFlow:** 37.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **23**; blast radius 0.936; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.7%)
- **Documentation Coverage:** 20.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_setRequestParams` **(I/O & Config Routines)** (Impact: 166.5)
    * *Intent:* """ Check and set the parameters and perform checks on 'data' option for HTTP method POST. """
  * `_resumeHashDBValues` **(Stateful Encapsulated Methods)** (Impact: 22.6)
    * *Intent:* """ Resume stored data values from HashDB """
  * `process` **(Defensive Guards)** (Impact: 20.0)
  * `initTargetEnv` **(I/O & Config Routines)** (Impact: 14.6)
    * *Intent:* """ Initialize target environment. """
  * `_resumeDBMS` **(I/O & Config Routines)** (Impact: 14.4)
    * *Intent:* """ Resume stored DBMS information from HashDB """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 190 instances
* *State Mutation (weighted view):* 622
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 173`, Structural Keywords (return/def/void/export) `structural_boundaries: 193`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 242`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 3`, Imports & Includes `import: 75`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.936
  * `Betweenness (structural):` 0.000116 | `Closeness (structural):` 0.002947
  * `Imports (Out-Degree: 13):` functools, lib.core.common, lib.core.compat, lib.core.convert, lib.core.data, lib.core.datatype, lib.core.dicts, lib.core.dump...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/core/dump.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.904)
- **Top Global Matches:** file_cluster_4: 7.904, file_cluster_6: 7.995, file_cluster_12: 14.189
- **Magnitude:** 907.28 | **LOC:** 730 | **CtrlFlow:** 35.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 0.932; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dbTableValues` **(Many-Argument Workhorses)** (Impact: 154.6)
  * `dbTableColumns` **(Many-Argument Workhorses)** (Impact: 55.6)
  * `userSettings` **(Stateful Encapsulated Methods)** (Impact: 38.6)
  * `dbTables` **(Compute Cores)** (Impact: 35.0)
  * `dbColumns` **(Many-Argument Workhorses)** (Impact: 32.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 126 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 406
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 176`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 154`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 53`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.932
  * `Betweenness (structural):` 1.7e-05 | `Closeness (structural):` 0.003143
  * `Imports (Out-Degree: 10):` hashlib, lib.core.common, lib.core.compat, lib.core.convert, lib.core.data, lib.core.dicts, lib.core.enums, lib.core.exception...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/utils/api.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.176)
- **Top Global Matches:** file_cluster_12: 7.176, file_cluster_15: 8.431, file_cluster_4: 9.278
- **Magnitude:** 821.32 | **LOC:** 919 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **32**; blast radius 1.025; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.9%), Connectivity (formerly Api Exposure) (67.9%)
- **Documentation Coverage:** 60.1942% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `client` **(Many-Argument Workhorses)** (Impact: 77.2)
    * *Intent:* """ REST-JSON API client """
  * `write` **(Many-Argument Workhorses)** (Impact: 32.8)
  * `server` **(Many-Argument Workhorses)** (Impact: 31.9)
    * *Intent:* """ REST-JSON API server """
  * `execute` **(Defensive Guards)** (Impact: 16.9)
  * `_client` **(Stateful Encapsulated Methods)** (Impact: 14.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 101 instances
* *Api Near Db Sink:* 4 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 361
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 258`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 159`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 54`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 62`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 21`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.025
  * `Betweenness (structural):` 4.1e-05 | `Closeness (structural):` 0.003929
  * `Imports (Out-Degree: 15):` __future__, contextlib, eventlet, gevent, lib.core.common, lib.core.compat, lib.core.convert, lib.core.data...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/techniques/union/use.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 11.487)
- **Top Global Matches:** file_cluster_3: 11.487, file_cluster_8: 14.17, file_cluster_6: 26.613
- **Magnitude:** 819.76 | **LOC:** 468 | **CtrlFlow:** 45.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **20**; blast radius 1.556; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.3%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unionUse` **(Many-Argument Workhorses)** (Impact: 219.4)
    * *Intent:* """ This function tests for an UNION SQL injection on the target URL then call its subsidiary functi...
  * `_oneShotUnionUse` **(Many-Argument Workhorses)** (Impact: 107.0)
  * `unionThread` **(Compute Cores)** (Impact: 49.7)
  * `configUnion` **(Stateful Encapsulated Methods)** (Impact: 20.7)
  * `_configUnionCols` **(Stateful Encapsulated Methods)** (Impact: 10.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 119 instances
* *State Mutation (weighted view):* 390
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 152`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 56`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.556
  * `Betweenness (structural):` 0.000331 | `Closeness (structural):` 0.124344
  * `Imports (Out-Degree: 15):` json, lib.core.agent, lib.core.bigarray, lib.core.common, lib.core.compat, lib.core.convert, lib.core.data, lib.core.dicts...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/takeover/metasploit.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.637)
- **Top Global Matches:** file_cluster_4: 5.637, file_cluster_16: 10.271, file_cluster_6: 10.489
- **Magnitude:** 816.14 | **LOC:** 706 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 2.248; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_controlMsfCmd` **(Many-Argument Workhorses)** (Impact: 52.6)
  * `_forgeMsfPayloadCmd` **(Stateful Encapsulated Methods)** (Impact: 38.5)
  * `_selectPayload` **(Compute Cores)** (Impact: 37.8)
  * `_skeletonSelection` **(Many-Argument Workhorses)** (Impact: 33.5)
  * `_forgeMsfCliCmd` **(Stateful Encapsulated Methods)** (Impact: 24.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 146 instances
* *State Mutation (weighted view):* 489
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 118`, Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 197`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 6`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.248
  * `Betweenness (structural):` 0.000392 | `Closeness (structural):` 0.047282
  * `Imports (Out-Degree: 8):` __future__, errno, extra.cloak.cloak, lib.core.common, lib.core.convert, lib.core.data, lib.core.enums, lib.core.exception...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/techniques/union/test.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 11.8)
- **Top Global Matches:** file_cluster_3: 11.8, file_cluster_8: 32.688, file_cluster_1: 37.807
- **Magnitude:** 794.72 | **LOC:** 403 | **CtrlFlow:** 45.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **15**; blast radius 0.915; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.3%)
- **Documentation Coverage:** 55.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_findUnionCharCount` **(Many-Argument Workhorses)** (Impact: 176.1)
    * *Intent:* """ Finds number of columns affected by UNION based injection """
  * `_unionPosition` **(Many-Argument Workhorses)** (Impact: 83.1)
  * `_unionTestByCharBruteforce` **(Many-Argument Workhorses)** (Impact: 71.8)
    * *Intent:* """ This method tests if the target URL is affected by an union SQL injection vulnerability. The tes...
  * `_orderByTechnique` **(Stateful Encapsulated Methods)** (Impact: 43.4)
  * `_fuzzUnionCols` **(Stateful Encapsulated Methods)** (Impact: 41.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 104 instances
* *State Mutation (weighted view):* 338
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 113`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 130`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.915
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.007556
  * `Imports (Out-Degree: 11):` itertools, lib.core.agent, lib.core.common, lib.core.compat, lib.core.data, lib.core.decorators, lib.core.dicts, lib.core.enums...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/techniques/error/use.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.174)
- **Top Global Matches:** file_cluster_3: 7.174, file_cluster_8: 20.767, file_cluster_6: 33.566
- **Magnitude:** 748.42 | **LOC:** 471 | **CtrlFlow:** 46.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 1.332; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_oneShotErrorUse` **(Many-Argument Workhorses)** (Impact: 168.1)
  * `errorUse` **(Many-Argument Workhorses)** (Impact: 114.3)
    * *Intent:* """ Retrieve the output of a SQL query taking advantage of the error-based SQL injection vulnerabili...
  * `_errorFields` **(Many-Argument Workhorses)** (Impact: 63.1)
  * `errorThread` **(Defensive Guards)** (Impact: 14.6)
  * `_formatPartialContent` **(Stateful Encapsulated Methods)** (Impact: 4.9)
    * *Intent:* """ Prepares (possibly hex-encoded) partial content for safe console output """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 113 instances
* *State Mutation (weighted view):* 371
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 145`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 54`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.332
  * `Betweenness (structural):` 0.000244 | `Closeness (structural):` 0.121162
  * `Imports (Out-Degree: 15):` __future__, lib.core.agent, lib.core.bigarray, lib.core.common, lib.core.compat, lib.core.convert, lib.core.data, lib.core.dicts...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `plugins/dbms/mssqlserver/enumeration.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 24.352)
- **Top Global Matches:** file_cluster_3: 24.352, file_cluster_1: 26.023, file_cluster_8: 45.603
- **Magnitude:** 698.4 | **LOC:** 447 | **CtrlFlow:** 38.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 0.955; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.9%), Complexity Load (formerly Cognitive Load) (80.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `searchColumn` **(Compute Cores)** (Impact: 86.2)
  * `getTables` **(Compute Cores)** (Impact: 73.0)
  * `searchTable` **(Compute Cores)** (Impact: 44.8)
  * `getPrivileges` **(Many-Argument Workhorses)** (Impact: 15.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 147 instances
* *State Mutation (weighted view):* 467
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 173`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.955
  * `Betweenness (structural):` 0.000127 | `Closeness (structural):` 0.003368
  * `Imports (Out-Degree: 12):` lib.core.agent, lib.core.common, lib.core.compat, lib.core.data, lib.core.enums, lib.core.exception, lib.core.settings, lib.request...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/utils/tui.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.838)
- **Top Global Matches:** file_cluster_6: 8.838, file_cluster_4: 13.454, file_cluster_8: 15.622
- **Magnitude:** 682.02 | **LOC:** 769 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.935; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (54.4%)
- **Documentation Coverage:** 19.0476% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_show_console` **(Many-Argument Workhorses)** (Impact: 40.1)
    * *Intent:* """Show console output from sqlmap"""
  * `_draw_current_tab` **(Many-Argument Workhorses)** (Impact: 36.1)
    * *Intent:* """Draw the current tab content"""
  * `run` **(Compute Cores)** (Impact: 32.4)
    * *Intent:* """Main UI loop"""
  * `_import_config` **(Many-Argument Workhorses)** (Impact: 26.2)
    * *Intent:* """Import configuration from a file"""
  * `_export_config` **(Compute Cores)** (Impact: 23.6)
    * *Intent:* """Export current configuration to a file"""
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 122 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 401
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 157`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 5`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 16`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.935
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003929
  * `Imports (Out-Degree: 6):` curses, fcntl, lib.core.common, lib.core.data, lib.core.defaults, lib.core.enums, lib.core.exception, lib.core.settings...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/request/basic.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.789)
- **Top Global Matches:** file_cluster_8: 11.789, file_cluster_3: 14.408, file_cluster_6: 23.711
- **Magnitude:** 649.9 | **LOC:** 456 | **CtrlFlow:** 45.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **22**; blast radius 1.269; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.2%)
- **Documentation Coverage:** 44.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decodePage` **(Many-Argument Workhorses)** (Impact: 99.2)
    * *Intent:* """ Decode compressed/charset HTTP response >>> getText(decodePage(b"<html>foo&amp;bar</html>", None...
  * `processResponse` **(Many-Argument Workhorses)** (Impact: 90.9)
  * `forgeHeaders` **(Compute Cores)** (Impact: 64.5)
    * *Intent:* """ Prepare HTTP Cookie, HTTP User-Agent and HTTP Referer headers to use when performing the HTTP re...
  * `checkCharEncoding` **(Many-Argument Workhorses)** (Impact: 56.6)
    * *Intent:* """ Checks encoding name, repairs common misspellings and adjusts to proper namings used in codecs m...
  * `parseResponse` **(Compute Cores)** (Impact: 8.7)
    * *Intent:* """ @param page: the page to parse to feed the knowledge base htmlFp (back-end DBMS fingerprint base...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 98 instances
* *State Mutation (weighted view):* 301
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 139`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 105`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 8`, Imports & Includes `import: 54`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.269
  * `Betweenness (structural):` 0.001967 | `Closeness (structural):` 0.104607
  * `Imports (Out-Degree: 10):` codecs, gzip, io, lib.core.common, lib.core.convert, lib.core.data, lib.core.decorators, lib.core.dicts...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/utils/sgmllib.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.678)
- **Top Global Matches:** file_cluster_15: 6.678, file_cluster_12: 7.336, file_cluster_16: 7.784
- **Magnitude:** 625.22 | **LOC:** 575 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.871; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (95.9%), Guard Balance (formerly Safety Score) (80.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 78.1609% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `goahead` **(Compute Cores)** (Impact: 62.7)
    * *Intent:* # Internal -- handle data as far as reasonable. May leave state # and data to be processed by a subs...
  * `parse_starttag` **(Stateful Encapsulated Methods)** (Impact: 27.3)
    * *Intent:* # Internal -- handle starttag, return length or -1 if not terminated
  * `finish_endtag` **(Defensive Guards)** (Impact: 20.6)
    * *Intent:* # Internal -- finish processing of end tag
  * `test` **(Defensive Guards)** (Impact: 17.3)
  * `_convert_ref` **(Stateful Encapsulated Methods)** (Impact: 10.8)
    * *Intent:* # Internal -- convert entity or character reference
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 98 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 324
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 128`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 44`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 12`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.871
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, _markupbase, markupbase, re, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `plugins/generic/takeover.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.114)
- **Top Global Matches:** file_cluster_4: 7.114, file_cluster_6: 10.407, file_cluster_9: 11.167
- **Magnitude:** 624.94 | **LOC:** 482 | **CtrlFlow:** 31.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **10**; blast radius 12.972; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `osPwn` **(Compute Cores)** (Impact: 83.9)
  * `osShell` **(Defensive Guards)** (Impact: 21.5)
  * `osSmb` **(Compute Cores)** (Impact: 19.4)
  * `regAdd` **(Compute Cores)** (Impact: 19.3)
  * `osCmd` **(Compute Cores)** (Impact: 18.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 125 instances
* *State Mutation (weighted view):* 404
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 154`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 11`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.972
  * `Betweenness (structural):` 0.006592 | `Closeness (structural):` 0.072179
  * `Imports (Out-Degree: 8):` impacket, lib.core.common, lib.core.data, lib.core.enums, lib.core.exception, lib.takeover.abstraction, lib.takeover.icmpsh, lib.takeover.metasploit...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `extra/shutils/pypi.sh` (SHELL) | Magnitude: 32.84 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Variable Declarations (core_var_decl: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 20), snake_case Names (design_snake_case: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `lib/core/compat.py` (PYTHON) | Magnitude: 375.74 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 192), Structural Keywords (return/def/void/export) (structural_boundaries: 87), State Mutation (state_mutation: 76), Variable Declarations (core_var_decl: 67)
- `plugins/dbms/informix/syntax.py` (PYTHON) | Magnitude: 34.32 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 14), State Mutation (state_mutation: 6), Variable Declarations (core_var_decl: 6)
- `plugins/dbms/mimersql/connector.py` (PYTHON) | Magnitude: 17.54 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Defensive Checks (assert/try/guards) (safety: 8), Imports & Includes (import: 7)
- `plugins/dbms/monetdb/connector.py` (PYTHON) | Magnitude: 17.54 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Defensive Checks (assert/try/guards) (safety: 8), Imports & Includes (import: 7)
- `plugins/dbms/vertica/connector.py` (PYTHON) | Magnitude: 17.54 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Defensive Checks (assert/try/guards) (safety: 8), Imports & Includes (import: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `lib/utils/xrange.py` (PYTHON) | Magnitude: 76.42 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Branches & Conditionals (branch: 13), Calls & Signatures With Arguments (args: 12)
- `plugins/dbms/access/syntax.py` (PYTHON) | Magnitude: 10.08 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Space Indentation (indent_spaces: 5), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2)
- `plugins/dbms/altibase/syntax.py` (PYTHON) | Magnitude: 10.08 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Space Indentation (indent_spaces: 5), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2)
- `plugins/dbms/clickhouse/syntax.py` (PYTHON) | Magnitude: 10.08 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Space Indentation (indent_spaces: 5), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2)
- `plugins/dbms/db2/syntax.py` (PYTHON) | Magnitude: 10.08 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Space Indentation (indent_spaces: 5), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `plugins/dbms/firebird/fingerprint.py` (PYTHON) | Magnitude: 159.0 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), Structural Keywords (return/def/void/export) (structural_boundaries: 49), State Mutation (state_mutation: 38), Variable Declarations (core_var_decl: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `lib/core/dump.py` (PYTHON) | Magnitude: 907.28 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 503), Branches & Conditionals (branch: 176), Variable Declarations (core_var_decl: 162), State Mutation (state_mutation: 154)
- `lib/core/patch.py` (PYTHON) | Magnitude: 218.56 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 128), Structural Keywords (return/def/void/export) (structural_boundaries: 108), State Mutation (state_mutation: 52), Imports & Includes (import: 47)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `lib/utils/sqlalchemy.py` (PYTHON) | Magnitude: 133.98 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Structural Keywords (return/def/void/export) (structural_boundaries: 46), State Mutation (state_mutation: 27), Branches & Conditionals (branch: 21)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `lib/core/common.py` -> **Miroslav Stampar** (90.0% isolated ownership) | Magnitude: 6517.94
- `lib/core/option.py` -> **Miroslav Stampar** (87.5% isolated ownership) | Magnitude: 3474.0
- `lib/controller/checks.py` -> **Miroslav Stampar** (100.0% isolated ownership) | Magnitude: 2304.64
- `lib/core/agent.py` -> **Miroslav Stampar** (100.0% isolated ownership) | Magnitude: 2267.22
- `lib/techniques/blind/inference.py` -> **Miroslav Stampar** (100.0% isolated ownership) | Magnitude: 1759.96

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lib/core/common.py` -> **Severity: 1.328** (Bridge: 0.0133 * Flux: 100.0%)
- `lib/request/inject.py` -> **Severity: 1.06** (Bridge: 0.0106 * Flux: 100.0%)
- `plugins/generic/takeover.py` -> **Severity: 0.659** (Bridge: 0.0066 * Flux: 100.0%)
- `plugins/generic/enumeration.py` -> **Severity: 0.628** (Bridge: 0.0063 * Flux: 100.0%)
- `lib/request/connect.py` -> **Severity: 0.432** (Bridge: 0.0043 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lib/core/enums.py` -> **Severity: 39.631** (Embedded: 0.476 * Error Risk: 83.2605%)
- `lib/core/common.py` -> **Severity: 35.024** (Embedded: 0.4012 * Error Risk: 87.3074%)
- `lib/core/settings.py` -> **Severity: 29.026** (Embedded: 0.3484 * Error Risk: 83.3215%)
- `lib/core/data.py` -> **Severity: 24.83** (Embedded: 0.436 * Error Risk: 56.9546%)
- `lib/core/log.py` -> **Severity: 24.495** (Embedded: 0.2698 * Error Risk: 90.8038%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib/core/log.py` -> **Severity: 2566.0** (Blast Radius: 25.66 * Doc Risk: 100.0%)
- `lib/core/datatype.py` -> **Severity: 2532.78** (Blast Radius: 32.811 * Doc Risk: 77.193%)
- `plugins/generic/syntax.py` -> **Severity: 1618.3** (Blast Radius: 16.183 * Doc Risk: 100.0%)
- `lib/core/compat.py` -> **Severity: 1439.75** (Blast Radius: 23.036 * Doc Risk: 62.5%)
- `plugins/generic/filesystem.py` -> **Severity: 1351.812** (Blast Radius: 16.093 * Doc Risk: 84.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 757 literal sites + 12 sites through wrappers = 769

- `getSafeExString` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `lib/utils/sqlalchemy.py`
- `getPageTemplate` (function, panics_and_aborts, primitive): 2 call sites in 2 files -- `lib/core/common.py`
- `setHTTPHandlers` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `lib/request/connect.py`
- `_pympTempLeakPatch` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `lib/core/option.py`
- `setHTTPHandlers` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `lib/utils/search.py`
- `setVerbosity` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `lib/controller/checks.py`
- `shellExec` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `lib/core/convert.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 9765 call pairs -- scoped 39.7%, unique 0.0%, ambiguous 11.5%, external 48.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 9667 | 40.1% | 0.0% | 11.6% | 48.3% |
| shell | 49 | 2.0% | 0.0% | 0.0% | 98.0% |
| c | 42 | 14.3% | 0.0% | 0.0% | 85.7% |
| cpp | 5 | 0.0% | 0.0% | 0.0% | 100.0% |
| db2_sql | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 372 source files by call graph, 1 headers by include count, 137 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `lib/core/common.py` | 118 (+44 possible) | 388 | 496 |
| `lib/core/convert.py` | 76 | 206 | 324 |
| `lib/utils/xrange.py` | 67 (+5 possible) | 97 | 216 |
| `lib/request/inject.py` | 56 | 108 | 139 |
| `lib/core/bigarray.py` | 50 (+3 possible) | 117 | 230 |

| Header | Files that include it |
|---|---|
| `extra/runcmd/src/runcmd/stdafx.h` | 2 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| thirdparty | 51 | 98 | 0 |
| pymssql | 5 | 5 | 0 |
| _mssql | 4 | 4 | 0 |
| psycopg2 | 4 | 6 | 0 |
| pymysql | 4 | 4 | 0 |
| ibm_db_dbi | 3 | 3 | 0 |
| impacket | 3 | 3 | 0 |
| jaydebeapi | 3 | 3 | 0 |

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
