# ARCHITECTURAL_BRIEF: ncdu
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/rofl0r/ncdu.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 33 analyzed artifact(s), 4086 LOC.
- **Load-bearing artifact:** `src/global.h` -- 21 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/global.h` -- pulls in 19 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/util.c` at magnitude 583.46 (structural weight, not risk).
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
| Total Artifacts | 36 |
| Analyzed Artifacts (Scanned) | 33 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 3 |
| Total LOC | 4086 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 91.7% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.1959 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.5914 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 69.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.0887 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 28 | 3757 | 84.8% |
| PLAINTEXT | 2 | 0 | 6.1% |
| MARKDOWN | 1 | 0 | 3.0% |
| M4 | 1 | 55 | 3.0% |
| PERL | 1 | 274 | 3.0% |

## 4.1 SOURCE ENCODINGS
All 33 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 24%, Large Core Modules (3) 24%, Declarative / Non-Code 21%, Compute Cores Files 12%, Encapsulated Accessors Files 12%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 30 | 90.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 3 | 9.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 3*

**Composition by Extension & Reason:**
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.am`: 1x Excluded (Unsupported Extension: '.am')
- `.sh`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 86.8 | 43.7 | 62.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 90.1 | 45.6 | 63.8 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 98.7 | 28.3 | 13.1 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 36.0 | 2.4 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 84.7 | 22.4 | 5.6 | 40.1 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 55.6 | 100.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 60.0 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 39 | 8 | 4 | `deps/khashl.h` |
| cleanup | 32 | 9 | 3 | `src/path.c` |
| guards | 208 | 21 | 18 | `deps/khashl.h` |
| danger | 66 | 14 | 6 | `src/main.c` |
| concurrency | 0 | 0 | 0 | - |
| connectivity | 172 | 28 | 15 | `src/util.h` |
| io | 51 | 8 | 3 | `src/dir_export.c` |
| crypto | 0 | 0 | 0 | - |
| ipc | 1 | 1 | 0 | `doc/ncdu.pod` |
| time | 8 | 4 | 1 | `src/browser.c` |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 2 | 2 | 0 | `configure.ac` |
| tests | 0 | 0 | 0 | - |
| docs | 1 | 1 | 0 | `doc/ncdu.pod` |
| debt | 50 | 11 | 2 | `src/main.c` |
| mutation | 1204 | 20 | 106 | `src/dirlist.c` |
| dead_code | 50 | 15 | 4 | `src/util.c` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 1 | 1 | 0 | `src/main.c` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.6667**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/dir_export.c` (Hits: 34)
- `src/exclude.c` (Hits: 4)
- `src/main.c` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **global.h** (`src/global.h`) — 21 inbound connections
2. **util.c** (`src/util.c`) — 14 inbound connections
3. **browser.c** (`src/browser.c`) — 6 inbound connections
4. **util.h** (`src/util.h`) — 6 inbound connections
5. **main.c** (`src/main.c`) — 4 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **global.h** (`src/global.h`) — 19 outbound dependencies
2. **dir_scan.c** (`src/dir_scan.c`) — 11 outbound dependencies
3. **main.c** (`src/main.c`) — 8 outbound dependencies
4. **shell.c** (`src/shell.c`) — 8 outbound dependencies
5. **path.c** (`src/path.c`) — 7 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `browse_key` **(Compute Cores)** (@ `src/browser.c`) -> Impact: **149.8** | LOC: 225
- `argv_parse` **(Many-Argument Workhorses)** (@ `src/main.c`) -> Impact: **83.8** | LOC: 151
  * *Intent:* /* parse command line */
- `dir_scan_item` **(C Struct Operations)** (@ `src/dir_scan.c`) -> Impact: **53.4** | LOC: 78
  * *Intent:* /* Scans and adds a single item. Recurses into dir_walk() again if this is a * directory. Assumes we're chdir'ed in the directory in which this item *...
- `yopt_next` **(Compute Cores)** (@ `deps/yopt.h`) -> Impact: **48.0** | LOC: 60
  * *Intent:* /* Return values: * 0 -> Non-option argument, val is its value * -1 -> Last argument has been processed * -2 -> Error, val will contain the error mess...
- `formatsize` **(Compute Cores)** (@ `src/util.c`) -> Impact: **47.9** | LOC: 22
- `iteminfo` **(I/O & Config Routines)** (@ `src/dir_import.c`) -> Impact: **46.5** | LOC: 89
  * *Intent:* /* Reads a JSON object representing a struct dir/dir_ext item. Writes to * ctx->buf_dir, ctx->buf_ext and ctx->buf_name. */
- `delete_key` **(Compute Cores)** (@ `src/delete.c`) -> Impact: **45.2** | LOC: 56
- `path_real_rec` **(Many-Argument Workhorses)** (@ `src/path.c`) -> Impact: **42.0** | LOC: 78
  * *Intent:* /* NOTE: cwd and the memory cur points to are unreliable after calling this * function. * TODO: This code is rather fragile and inefficient. A rewrite...
- `dirlist_cmp` **(Compute Cores)** (@ `src/dirlist.c`) -> Impact: **38.8** | LOC: 48
- `browse_draw_graph` **(Stateful Encapsulated Methods)** (@ `src/browser.c`) -> Impact: **38.2** | LOC: 37

*Function archetypes referenced above:*
  * **C Struct Operations**: operates on C structs and pointers (data-structure logic)
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src` | 26 | 4136.02 | 44.11% | 31.81% |
| `deps` | 2 | 282.82 | 77.86% | 5.36% |
| `__monolith__` | 4 | 21.88 | 0.0% | 0.0% |
| `doc` | 1 | 20.48 | 9.14% | 12.43% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/util.c` -> **98.7126%** Exposure
- `src/quit.c` -> **97.0688%** Exposure
- `src/exclude.c` -> **91.5138%** Exposure
- `src/dir_common.c` -> **83.7809%** Exposure
- `src/shell.c` -> **81.7574%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `deps/yopt.h` -> **100.0%** Exposure
- `src/browser.c` -> **100.0%** Exposure
- `src/delete.c` -> **100.0%** Exposure
- `src/dir_mem.c` -> **100.0%** Exposure
- `src/dir_scan.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/util.c` -> **13** Orphaned Functions | **0** Duplicates
- `src/dir_common.c` -> **7** Orphaned Functions | **0** Duplicates
- `src/delete.c` -> **4** Orphaned Functions | **0** Duplicates
- `src/dirlist.c` -> **4** Orphaned Functions | **0** Duplicates
- `src/exclude.c` -> **4** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `117` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/util.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.161)
- **Top Global Matches:** file_cluster_4: 5.161, file_cluster_6: 9.332, file_cluster_16: 12.107
- **Magnitude:** 583.46 | **LOC:** 435 | **CtrlFlow:** 31.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **7**; blast radius 56.232; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.7%), Guard Balance (formerly Safety Score) (89.5%), Complexity Load (formerly Cognitive Load) (81.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `formatsize` **(Compute Cores)** (Impact: 47.9)
  * `fmtmode` **(Stateful Encapsulated Methods)** (Impact: 25.1)
  * `freedir_hlnk` **(C Struct Operations)** (Impact: 20.0)
    * *Intent:* /* removes item from the hlnk circular linked list and size counts of the parents */
  * `getpath` **(Stateful Encapsulated Methods)** (Impact: 14.6)
  * `freedir` **(Compute Cores)** (Impact: 14.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 115 instances
* *State Mutation (weighted view):* 348
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 91`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 118`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 19`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 56.232
  * `Betweenness (structural):` 0.100588 | `Closeness (structural):` 0.4375
  * `Imports (Out-Degree: 2):` locale.h, ncurses.h, stdarg.h, stdlib.h, string.h, unistd.h, util.h
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `src/browser.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.029)
- **Top Global Matches:** file_cluster_8: 8.029, file_cluster_6: 17.953, file_cluster_3: 20.234
- **Magnitude:** 573.28 | **LOC:** 568 | **CtrlFlow:** 40.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **5**; blast radius 26.948; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `browse_key` **(Compute Cores)** (Impact: 149.8)
  * `browse_draw_graph` **(Stateful Encapsulated Methods)** (Impact: 38.2)
  * `browse_draw_flag` **(Stateful Encapsulated Methods)** (Impact: 25.1)
  * `browse_draw_info` **(Compute Cores)** (Impact: 23.4)
  * `browse_draw_items` **(C Struct Operations)** (Impact: 22.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 80 instances
* *State Mutation (weighted view):* 249
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 163`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* State Mutation `state_mutation: 89`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.948
  * `Betweenness (structural):` 0.042288 | `Closeness (structural):` 0.226852
  * `Imports (Out-Degree: 10):` global.h, ncurses.h, stdlib.h, string.h, time.h
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/dirlist.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.139)
- **Top Global Matches:** file_cluster_8: 8.139, file_cluster_6: 10.07, file_cluster_4: 18.354
- **Magnitude:** 496.58 | **LOC:** 399 | **CtrlFlow:** 40.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 14.891; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.1%), Complexity Load (formerly Cognitive Load) (84.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dirlist_cmp` **(Compute Cores)** (Impact: 38.8)
  * `dirlist_sort` **(Compute Cores)** (Impact: 29.2)
  * `dirlist_top` **(Compute Cores)** (Impact: 24.6)
    * *Intent:* * -2 = selected = first item in the list (faster version of '1') * -3 = top should be considered as ...
  * `dirlist_get` **(Compute Cores)** (Impact: 15.9)
  * `dirlist_set_sort` **(Compute Cores)** (Impact: 14.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 98 instances
* *State Mutation (weighted view):* 299
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 87`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 103`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.891
  * `Betweenness (structural):` 0.000252 | `Closeness (structural):` 0.170139
  * `Imports (Out-Degree: 3):` global.h, stdlib.h, string.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/dir_import.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.108)
- **Top Global Matches:** file_cluster_6: 6.108, file_cluster_4: 10.788, file_cluster_8: 15.038
- **Magnitude:** 423.34 | **LOC:** 616 | **CtrlFlow:** 33.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 11.152; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `iteminfo` **(I/O & Config Routines)** (Impact: 46.5)
    * *Intent:* /* Reads a JSON object representing a struct dir/dir_ext item. Writes to * ctx->buf_dir, ctx->buf_ex...
  * `rstring_esc` **(Stateful Encapsulated Methods)** (Impact: 33.1)
  * `rval` **(Compute Cores)** (Impact: 21.5)
    * *Intent:* /* (Recursively) parse and consume any JSON value. The result is discarded. */
  * `fill` **(Stateful Encapsulated Methods)** (Impact: 20.3)
    * *Intent:* /* Fills readbuf with data from the stream. *buf will have at least n (< * READ_BUF_SIZE) bytes avai...
  * `item` **(Stateful Encapsulated Methods)** (Impact: 17.8)
    * *Intent:* /* Recursively reads a file or directory item */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 58 instances
* *State Mutation (weighted view):* 181
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 119`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 65`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.152
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.165541
  * `Imports (Out-Degree: 4):` errno.h, global.h, limits.h, stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/dir_scan.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.599)
- **Top Global Matches:** file_cluster_8: 8.599, file_cluster_6: 10.394, file_cluster_4: 18.511
- **Magnitude:** 328.18 | **LOC:** 406 | **CtrlFlow:** 34.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 13.442; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.8%), Guard Balance (formerly Safety Score) (73.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dir_scan_item` **(C Struct Operations)** (Impact: 53.4)
    * *Intent:* /* Scans and adds a single item. Recurses into dir_walk() again if this is a * directory. Assumes we...
  * `process` **(Compute Cores)** (Impact: 22.5)
  * `dir_scan_recurse` **(Compute Cores)** (Impact: 22.3)
    * *Intent:* /* Tries to recurse into the current directory item (buf_dir is assumed to be the current dir) */
  * `is_kernfs` **(Stateful Encapsulated Methods)** (Impact: 22.0)
    * *Intent:* int exclude_kernfs; /* Exclude Linux pseudo filesystems */
  * `dir_read` **(C Struct Operations)** (Impact: 17.3)
    * *Intent:* /* Reads all filenames in the currently chdir'ed directory and stores it as a * nul-separated list o...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 52 instances
* *State Mutation (weighted view):* 160
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 56`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 11`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.442
  * `Betweenness (structural):` 0.012937 | `Closeness (structural):` 0.197581
  * `Imports (Out-Degree: 6):` dirent.h, errno.h, global.h, magic.h, stdlib.h, string.h, attr.h, stat.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/path.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.95)
- **Top Global Matches:** file_cluster_6: 9.95, file_cluster_8: 14.156, file_cluster_4: 15.754
- **Magnitude:** 260.46 | **LOC:** 247 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 12.601; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.9%), Complexity Load (formerly Cognitive Load) (86.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `path_real_rec` **(Many-Argument Workhorses)** (Impact: 42.0)
    * *Intent:* /* NOTE: cwd and the memory cur points to are unreliable after calling this * function. * TODO: This...
  * `path_split` **(Stateful Encapsulated Methods)** (Impact: 22.7)
    * *Intent:* cur is modified, and res has to be free()d after use */
  * `path_absolute` **(Stateful Encapsulated Methods)** (Impact: 11.4)
    * *Intent:* /* copies path and prepends cwd if needed, to ensure an absolute path return value has to be free()'...
  * `path_chdir` **(Compute Cores)** (Impact: 8.1)
  * `path_real` **(Compute Cores)** (Impact: 4.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 166
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 56`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 7`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.601
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.153125
  * `Imports (Out-Degree: 2):` errno.h, global.h, limits.h, stdio.h, stdlib.h, string.h, unistd.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/main.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.831)
- **Top Global Matches:** file_cluster_8: 7.831, file_cluster_6: 17.968, file_cluster_3: 20.093
- **Magnitude:** 242.28 | **LOC:** 360 | **CtrlFlow:** 31.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 38.869; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.8%), Complexity Load (formerly Cognitive Load) (60.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `argv_parse` **(Many-Argument Workhorses)** (Impact: 83.8)
    * *Intent:* /* parse command line */
  * `input_handle` **(Compute Cores)** (Impact: 30.4)
    * *Intent:* /* wait: * -1: non-blocking, always draw screen * 0: blocking wait for input and always draw screen ...
  * `main` **(Compute Cores)** (Impact: 22.4)
    * *Intent:* /* main program */
  * `init_nc` **(I/O & Config Routines)** (Impact: 11.2)
    * *Intent:* /* Initializes ncurses only when not done yet. */
  * `screen_draw` **(Stateful Encapsulated Methods)** (Impact: 8.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 13`, State Mutation `state_mutation: 25`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 3`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 38.869
  * `Betweenness (structural):` 0.140289 | `Closeness (structural):` 0.255208
  * `Imports (Out-Degree: 14):` errno.h, global.h, stdio.h, stdlib.h, string.h, time.h, unistd.h, yopt.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/dir_mem.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.772)
- **Top Global Matches:** file_cluster_6: 5.772, file_cluster_4: 10.625, file_cluster_8: 14.959
- **Magnitude:** 226.26 | **LOC:** 216 | **CtrlFlow:** 32.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 13.442; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.9%), Complexity Load (formerly Cognitive Load) (83.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `item` **(Many-Argument Workhorses)** (Impact: 36.6)
  * `hlink_check` **(C Struct Operations)** (Impact: 18.5)
    * *Intent:* /* checks an individual file for hard links and updates its cicrular linked * list, also updates the...
  * `final` **(Stateful Encapsulated Methods)** (Impact: 14.3)
  * `item_add` **(Stateful Encapsulated Methods)** (Impact: 7.9)
    * *Intent:* /* Add item to the correct place in the memory structure */
  * `hlink_init` **(C Struct Operations)** (Impact: 4.8)
    * *Intent:* /* recursively checks a dir structure for hard links and fills the lookup array */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 47`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.442
  * `Betweenness (structural):` 0.016835 | `Closeness (structural):` 0.197581
  * `Imports (Out-Degree: 6):` global.h, khashl.h, stdlib.h, string.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/delete.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.274)
- **Top Global Matches:** file_cluster_8: 8.274, file_cluster_6: 9.807, file_cluster_4: 17.926
- **Magnitude:** 210.06 | **LOC:** 254 | **CtrlFlow:** 37.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 13.442; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `delete_key` **(Compute Cores)** (Impact: 45.2)
  * `delete_dir` **(Compute Cores)** (Impact: 27.6)
  * `delete_process` **(I/O & Config Routines)** (Impact: 10.6)
  * `delete_draw_confirm` **(Stateful Encapsulated Methods)** (Impact: 10.2)
  * `delete_draw` **(Compute Cores)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 35`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.442
  * `Betweenness (structural):` 0.009913 | `Closeness (structural):` 0.197581
  * `Imports (Out-Degree: 6):` errno.h, global.h, string.h, unistd.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `deps/yopt.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.784)
- **Top Global Matches:** file_cluster_8: 8.784, file_cluster_6: 10.297, file_cluster_4: 18.25
- **Magnitude:** 174.46 | **LOC:** 199 | **CtrlFlow:** 36.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 11.152; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.8%), Complexity Load (formerly Cognitive Load) (73.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `yopt_next` **(Compute Cores)** (Impact: 48.0)
    * *Intent:* /* Return values: * 0 -> Non-option argument, val is its value * -1 -> Last argument has been proces...
  * `_yopt_find` **(Stateful Encapsulated Methods)** (Impact: 27.1)
  * `yopt_init` **(Encapsulated Accessors)** (Impact: 2.6)
    * *Intent:* /* opts must be an array of options, terminated with an option with val=0 */
  * `_yopt_err` **(Encapsulated Accessors)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 88
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 34`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.152
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.180288
  * `Imports (Out-Degree: 0):` stdarg.h, stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/dir_common.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.341)
- **Top Global Matches:** file_cluster_12: 7.341, file_cluster_7: 9.348, file_cluster_16: 9.826
- **Magnitude:** 152.58 | **LOC:** 233 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 15.426; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (83.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dir_key` **(Compute Cores)** (Impact: 16.5)
    * *Intent:* /* This function can't be called unless dir_ui == 2 * (Doesn't really matter either way). */
  * `draw_progress` **(Stateful Encapsulated Methods)** (Impact: 15.8)
  * `dir_draw` **(I/O & Config Routines)** (Impact: 13.4)
  * `curpath_resize` **(Encapsulated Accessors)** (Impact: 6.0)
    * *Intent:* char *dir_fatalerr; /* Error message on a fatal error. (NULL if there was no fatal error) */ int dir...
  * `dir_curpath_leave` **(I/O & Config Routines)** (Impact: 5.5)
    * *Intent:* /* removes last component from dir_curpath */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 23`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.426
  * `Betweenness (structural):` 0.001512 | `Closeness (structural):` 0.185606
  * `Imports (Out-Degree: 3):` global.h, stdarg.h, stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/dir_export.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.412)
- **Top Global Matches:** file_cluster_6: 6.412, file_cluster_4: 10.903, file_cluster_8: 15.182
- **Magnitude:** 127.2 | **LOC:** 195 | **CtrlFlow:** 33.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 11.152; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (64.2%), Guard Balance (formerly Safety Score) (61.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `output_info` **(Many-Argument Workhorses)** (Impact: 36.8)
  * `output_string` **(Stateful Encapsulated Methods)** (Impact: 20.7)
  * `item` **(Stateful Encapsulated Methods)** (Impact: 15.6)
    * *Intent:* /* Note on error handling: For convenience, we just keep writing to *stream * without checking the r...
  * `dir_export_init` **(Compute Cores)** (Impact: 6.4)
  * `output_int` **(Stateful Encapsulated Methods)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 13`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 34`, Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.152
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.170139
  * `Imports (Out-Degree: 2):` global.h, stdio.h, stdlib.h, string.h, time.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/help.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.145)
- **Top Global Matches:** file_cluster_8: 7.145, file_cluster_6: 17.525, file_cluster_3: 19.976
- **Magnitude:** 116.86 | **LOC:** 213 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 13.442; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.9%), Guard Balance (formerly Safety Score) (65.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `help_key` **(Compute Cores)** (Impact: 35.8)
  * `help_draw` **(I/O & Config Routines)** (Impact: 13.6)
  * `help_init` **(Interface Declarations)** (Impact: 1.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.442
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.197581
  * `Imports (Out-Degree: 3):` global.h, ncurses.h, string.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `deps/khashl.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.653)
- **Top Global Matches:** file_cluster_12: 7.653, file_cluster_7: 8.774, file_cluster_16: 8.837
- **Magnitude:** 108.36 | **LOC:** 350 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 10.696; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.6%), Guard Balance (formerly Safety Score) (66.5%), Connectivity (formerly Api Exposure) (32.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `kh_hash_str` **(Encapsulated Accessors)** (Impact: 4.5)
  * `kh_hash_uint32` **(Encapsulated Accessors)** (Impact: 1.9)
  * `kh_hash_uint64` **(Encapsulated Accessors)** (Impact: 1.9)
  * `__kh_h2b` **(Encapsulated Accessors)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 10 instances
* *Amplified Cascading Flux:* 3 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 72`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.696
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.152853
  * `Imports (Out-Degree: 0):` limits.h, stdlib.h, string.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/exclude.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.997)
- **Top Global Matches:** file_cluster_12: 8.997, file_cluster_9: 9.052, file_cluster_16: 10.636
- **Magnitude:** 106.84 | **LOC:** 139 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 13.056; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (91.5%), Guard Balance (formerly Safety Score) (78.8%), Complexity Load (formerly Cognitive Load) (71.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exclude_addfile` **(Compute Cores)** (Impact: 10.9)
  * `exclude_match` **(Compute Cores)** (Impact: 10.5)
  * `has_cachedir_tag` **(Stateful Encapsulated Methods)** (Impact: 9.9)
  * `exclude_add` **(Type Conversions)** (Impact: 3.4)
  * `exclude_clear` **(I/O & Config Routines)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.056
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.180147
  * `Imports (Out-Degree: 2):` fnmatch.h, global.h, stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/dir.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 5.694)
- **Top Global Matches:** file_cluster_17: 5.694, file_cluster_2: 7.915, file_cluster_15: 8.017
- **Magnitude:** 35.6 | **LOC:** 142 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 33.017; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (69.9%), Debt Markers (formerly Tech Debt) (37.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 20`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 33.017
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.359375
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/util.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 7.553)
- **Top Global Matches:** file_cluster_17: 7.553, file_cluster_16: 7.772, file_cluster_12: 8.537
- **Magnitude:** 31.82 | **LOC:** 196 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 68.186; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (75.7%), Complexity Load (formerly Cognitive Load) (73.8%), Guard Balance (formerly Safety Score) (52.4%), Debt Markers (formerly Tech Debt) (32.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dir_ext_ptr` **(Encapsulated Accessors)** (Impact: 3.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 68.186
  * `Betweenness (structural):` 0.004872 | `Closeness (structural):` 0.398026
  * `Imports (Out-Degree: 1):` global.h, ncurses.h
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/shell.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.096)
- **Top Global Matches:** file_cluster_9: 8.096, file_cluster_11: 8.219, file_cluster_15: 8.663
- **Magnitude:** 31.1 | **LOC:** 83 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 13.442; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (81.8%), Guard Balance (formerly Safety Score) (67.1%), Complexity Load (formerly Cognitive Load) (57.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `shell_draw` **(I/O & Config Routines)** (Impact: 10.1)
  * `shell_init` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 8`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.442
  * `Betweenness (structural):` 0.001546 | `Closeness (structural):` 0.204167
  * `Imports (Out-Degree: 4):` config.h, dirlist.h, global.h, ncurses.h, stdlib.h, wait.h, unistd.h, util.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/global.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 6.592)
- **Top Global Matches:** file_cluster_17: 6.592, file_cluster_2: 8.144, file_cluster_15: 8.724
- **Magnitude:** 28.32 | **LOC:** 133 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **19**; blast radius 285.015; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (84.7%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 2`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 19`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 285.015
  * `Betweenness (structural):` 0.201226 | `Closeness (structural):` 0.657609
  * `Imports (Out-Degree: 10):` browser.h, config.h, delete.h, dir.h, dirlist.h, exclude.h, help.h, inttypes.h...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `src/dirlist.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 4.399)
- **Top Global Matches:** file_cluster_17: 4.399, file_cluster_2: 6.526, file_cluster_11: 7.124
- **Magnitude:** 27.44 | **LOC:** 87 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 35.873; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (69.9%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 7`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 35.873
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.351744
  * `Imports (Out-Degree: 1):` global.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `doc/ncdu.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.564)
- **Top Global Matches:** file_cluster_2: 3.564, file_cluster_13: 5.411, file_cluster_17: 5.691
- **Magnitude:** 20.48 | **LOC:** 446 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.3%), Debt Markers (formerly Tech Debt) (12.4%), Complexity Load (formerly Cognitive Load) (9.1%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.792
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/exclude.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 3.945)
- **Top Global Matches:** file_cluster_17: 3.945, file_cluster_2: 6.533, file_cluster_15: 6.942
- **Magnitude:** 19.16 | **LOC:** 36 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 33.017; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (51.9%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 5`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 33.017
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.359375
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/delete.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 3.763)
- **Top Global Matches:** file_cluster_17: 3.763, file_cluster_2: 5.502, file_cluster_13: 6.228
- **Magnitude:** 18.16 | **LOC:** 38 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 33.017; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (46.6%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 4`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 33.017
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.34375
  * `Imports (Out-Degree: 1):` global.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/quit.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.07)
- **Top Global Matches:** file_cluster_11: 5.07, file_cluster_15: 6.092, file_cluster_2: 7.266
- **Magnitude:** 17.4 | **LOC:** 51 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 13.442; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (97.1%), Mutation Surface (formerly State Flux) (69.0%), Guard Balance (formerly Safety Score) (52.9%), Complexity Load (formerly Cognitive Load) (11.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `quit_key` **(Compute Cores)** (Impact: 7.6)
  * `quit_draw` **(Interface Declarations)** (Impact: 1.3)
  * `quit_init` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.442
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.197581
  * `Imports (Out-Degree: 3):` global.h, ncurses.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/browser.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 3.552)
- **Top Global Matches:** file_cluster_17: 3.552, file_cluster_2: 5.34, file_cluster_13: 6.218
- **Magnitude:** 16.64 | **LOC:** 38 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 33.017; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (40.1%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 3`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 33.017
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.34375
  * `Imports (Out-Degree: 1):` global.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/exclude.c` (C) | Magnitude: 106.84 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Pointers & Addressing (pointers: 30), State Mutation (state_mutation: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/shell.c` (C) | Magnitude: 31.1 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Imports & Includes (import: 8), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/main.c` -> **Severity: 14.026** (Bridge: 0.1403 * Flux: 99.9764%)
- `src/util.c` -> **Severity: 10.059** (Bridge: 0.1006 * Flux: 100.0%)
- `src/browser.c` -> **Severity: 4.229** (Bridge: 0.0423 * Flux: 100.0%)
- `src/dir_mem.c` -> **Severity: 1.683** (Bridge: 0.0168 * Flux: 100.0%)
- `src/dir_scan.c` -> **Severity: 1.294** (Bridge: 0.0129 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/util.c` -> **Severity: 39.177** (Embedded: 0.4375 * Error Risk: 89.5475%)
- `src/util.h` -> **Severity: 20.839** (Embedded: 0.398 * Error Risk: 52.3567%)
- `src/main.c` -> **Severity: 19.601** (Embedded: 0.2552 * Error Risk: 76.8048%)
- `src/dir_mem.c` -> **Severity: 17.169** (Embedded: 0.1976 * Error Risk: 86.8971%)
- `src/browser.c` -> **Severity: 16.771** (Embedded: 0.2269 * Error Risk: 73.9273%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/util.h` -> **Severity: 6818.6** (Blast Radius: 68.186 * Doc Risk: 100.0%)
- `src/util.c` -> **Severity: 5623.2** (Blast Radius: 56.232 * Doc Risk: 100.0%)
- `src/main.c` -> **Severity: 3886.9** (Blast Radius: 38.869 * Doc Risk: 100.0%)
- `src/browser.c` -> **Severity: 2694.8** (Blast Radius: 26.948 * Doc Risk: 100.0%)
- `src/dir_common.c` -> **Severity: 1542.6** (Blast Radius: 15.426 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`memory_alloc`:** 13 literal sites + 41 sites through wrappers = 54

- `xmalloc` (function, memory_alloc, primitive): 16 call sites in 7 files -- `src/util.c`
- `xrealloc` (function, memory_alloc, primitive): 9 call sites in 4 files -- `src/util.c`
- `dir_curpath_set` (function, memory_alloc, via curpath_resize): 4 call sites in 2 files -- `src/dir_common.c`
- `curpath_resize` (function, memory_alloc, via xrealloc): 2 call sites in 1 files -- `src/dir_common.c`
- `dir_curpath_enter` (function, memory_alloc, via curpath_resize): 2 call sites in 2 files -- `src/dir_common.c`
- `dir_scan_init` (function, memory_alloc, via dir_curpath_set): 2 call sites in 2 files -- `src/dir_scan.c`
- `exclude_add` (function, memory_alloc, via xcalloc): 2 call sites in 2 files -- `src/exclude.c`
- `xcalloc` (function, memory_alloc, primitive): 2 call sites in 2 files -- `src/util.c`
- `nstack_init` (macro, memory_alloc, via xmalloc): 1 call sites in 1 files -- `src/util.h`
- `nstack_push` (macro, memory_alloc, via xrealloc): 1 call sites in 1 files -- `src/util.h`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 647 call pairs -- scoped 36.8%, unique 7.3%, ambiguous 0.0%, external 56.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 647 | 36.8% | 7.3% | 0.0% | 56.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 15 source files by call graph, 13 headers by include count, 5 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/util.c` | 14 | 39 | 48 |
| `src/browser.c` | 6 | 8 | 14 |
| `src/main.c` | 4 | 9 | 25 |
| `src/dir_common.c` | 3 | 23 | 27 |
| `src/dirlist.c` | 3 | 5 | 17 |

| Header | Files that include it |
|---|---|
| `src/global.h` | 21 |
| `src/util.h` | 3 |
| `src/dirlist.h` | 2 |
| `deps/khashl.h` | 1 |
| `deps/yopt.h` | 1 |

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
