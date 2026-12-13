# ARCHITECTURAL_BRIEF: xv6-public
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/mit-pdos/xv6-public.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 88 analyzed artifact(s), 8124 LOC.
- **Load-bearing artifact:** `types.h` -- 46 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `console.c` -- pulls in 12 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `usertests.c` at magnitude 1266.0 (structural weight, not risk).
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
| Total Artifacts | 102 |
| Analyzed Artifacts (Scanned) | 88 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 14 |
| Total LOC | 8124 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 86.3% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.298 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2716 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 14.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.9277 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 5 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 68 | 7297 | 77.3% |
| ASSEMBLY | 7 | 201 | 8.0% |
| PERL | 5 | 194 | 5.7% |
| SHELL | 4 | 222 | 4.5% |
| PLAINTEXT | 2 | 0 | 2.3% |
| MAKEFILE | 1 | 210 | 1.1% |
| MARKDOWN | 1 | 0 | 1.1% |

## 4.1 SOURCE ENCODINGS
All 88 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 25%, Large Core Modules (3) 16%, Compute Cores Files 11%, Data / Markup / Trivial 10%, Interface Declarations Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 85 | 96.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 3 | 3.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 14*

**Composition by Extension & Reason:**
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Unsupported Format (.undeterminable)
- `.el`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.tmpl`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ld`: 1x Excluded (Unsupported Extension: '.ld')
- `.list`: 1x Excluded (Unsupported Extension: '.list')
- `.spec`: 1x Excluded (Unsupported Extension: '.spec')
- `.p`: 1x Excluded (Unsupported Extension: '.p')
- `.ftr`: 1x Excluded (Unsupported Extension: '.ftr')
- `.hdr`: 1x Excluded (Unsupported Extension: '.hdr')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 97.5 | 30.9 | 17.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.5 | 49.8 | 62.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 31.9 | 23.4 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 14.2 | 2.4 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 12.2 | 4.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 57.2 | 91.7 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 64.6 | 1.6 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 67.0 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 63 | 17 | 2 | `vm.c` |
| cleanup | 96 | 21 | 2 | `usertests.c` |
| guards | 165 | 30 | 6 | `x86.h` |
| danger | 647 | 45 | 8 | `usertests.c` |
| concurrency | 19 | 13 | 1 | `usertests.c` |
| connectivity | 552 | 70 | 15 | `defs.h` |
| io | 278 | 31 | 4 | `usertests.c` |
| crypto | 0 | 0 | 0 | - |
| ipc | 66 | 15 | 1 | `usertests.c` |
| time | 2 | 2 | 0 | `cuth` |
| serialization | 3 | 1 | 0 | `Makefile` |
| regex | 39 | 6 | 0 | `runoff` |
| events | 1 | 1 | 0 | `trapasm.S` |
| tests | 0 | 0 | 0 | - |
| docs | 1 | 1 | 0 | `fs.c` |
| debt | 364 | 26 | 4 | `usertests.c` |
| mutation | 1709 | 52 | 42 | `usertests.c` |
| dead_code | 164 | 53 | 5 | `sysfile.c` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 72 | 5 | 0 | `log.c` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `usertests.c` (Hits: 89)
- `Makefile` (Hits: 45)
- `runoff` (Hits: 24)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **types.h** (`types.h`) — 46 inbound connections
2. **param.h** (`param.h`) — 25 inbound connections
3. **defs.h** (`defs.h`) — 24 inbound connections
4. **proc.c** (`proc.c`) — 21 inbound connections
5. **stat.h** (`stat.h`) — 20 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **console.c** (`console.c`) — 12 outbound dependencies
2. **ide.c** (`ide.c`) — 12 outbound dependencies
3. **fs.c** (`fs.c`) — 11 outbound dependencies
4. **memide.c** (`memide.c`) — 11 outbound dependencies
5. **sysfile.c** (`sysfile.c`) — 11 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `gettoken` **(Many-Argument Workhorses)** (@ `sh.c`) -> Impact: **49.2** | LOC: 44
- `subdir` **(I/O & Config Routines)** (@ `usertests.c`) -> Impact: **48.1** | LOC: 182
- `exec` **(Many-Argument Workhorses)** (@ `exec.c`) -> Impact: **43.4** | LOC: 105
- `printf` **(Many-Argument Workhorses)** (@ `printf.c`) -> Impact: **42.4** | LOC: 47
  * *Intent:* // Print to the given fd. Only understands %d, %x, %p, %s.
- `trap` **(Compute Cores)** (@ `trap.c`) -> Impact: **39.2** | LOC: 77
  * *Intent:* //PAGEBREAK: 41
- `concreate` **(I/O & Config Routines)** (@ `usertests.c`) -> Impact: **32.5** | LOC: 90
  * *Intent:* // test concurrent create/link/unlink of the same file
- `sbrktest` **(I/O & Config Routines)** (@ `usertests.c`) -> Impact: **31.7** | LOC: 134
- `cprintf` **(Compute Cores)** (@ `console.c`) -> Impact: **30.3** | LOC: 51
  * *Intent:* //PAGEBREAK: 50 // Print to the console. only understands %d, %x, %p, %s.
- `consoleintr` **(Compute Cores)** (@ `console.c`) -> Impact: **27.6** | LOC: 43
- `runcmd` **(Compute Cores)** (@ `sh.c`) -> Impact: **26.4** | LOC: 75
  * *Intent:* // Execute cmd. Never returns.

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `__monolith__` | 88 | 7239.48 | 29.89% | 30.77% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `sysproc.c` -> **99.9626%** Exposure
- `ulib.c` -> **99.8151%** Exposure
- `sleeplock.c` -> **99.593%** Exposure
- `bootasm.S` -> **99.5242%** Exposure
- `memide.c` -> **97.0688%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `bio.c` -> **100.0%** Exposure
- `bootmain.c` -> **100.0%** Exposure
- `console.c` -> **100.0%** Exposure
- `exec.c` -> **100.0%** Exposure
- `fs.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `sysfile.c` -> **13** Orphaned Functions | **0** Duplicates
- `proc.c` -> **11** Orphaned Functions | **0** Duplicates
- `vm.c` -> **9** Orphaned Functions | **0** Duplicates
- `sysproc.c` -> **8** Orphaned Functions | **0** Duplicates
- `ulib.c` -> **8** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `4` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `288` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `usertests.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.213)
- **Top Global Matches:** file_cluster_4: 9.213, file_cluster_6: 10.965, file_cluster_9: 13.119
- **Magnitude:** 1266.0 | **LOC:** 1804 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 7.138; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (95.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `subdir` **(I/O & Config Routines)** (Impact: 48.1)
  * `concreate` **(I/O & Config Routines)** (Impact: 32.5)
    * *Intent:* // test concurrent create/link/unlink of the same file
  * `sbrktest` **(I/O & Config Routines)** (Impact: 31.7)
  * `createdelete` **(I/O & Config Routines)** (Impact: 25.6)
    * *Intent:* // four processes create and delete different files in same directory
  * `sharedfd` **(I/O & Config Routines)** (Impact: 17.5)
    * *Intent:* // More file system tests // two processes write to the same file descriptor // is the offset shared...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 251 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 758
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 296`, Structural Keywords (return/def/void/export) `structural_boundaries: 88`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 205`, State Mutation `state_mutation: 256`, Commented-Out Code `dead_code: 5`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 89`, Public / Exported Surface `api: 39`, Imports & Includes `import: 9`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 51`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.138
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` fcntl.h, fs.h, memlayout.h, param.h, stat.h, syscall.h, traps.h, types.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fs.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.549)
- **Top Global Matches:** file_cluster_15: 6.549, file_cluster_16: 6.838, file_cluster_9: 8.152
- **Magnitude:** 519.36 | **LOC:** 671 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **11**; blast radius 12.08; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.1%), Complexity Load (formerly Cognitive Load) (66.9%)
- **Documentation Coverage:** 97.619% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `writei` **(Many-Argument Workhorses)** (Impact: 26.1)
    * *Intent:* // PAGEBREAK! // Write data to inode. // Caller must hold ip->lock.
  * `readi` **(Many-Argument Workhorses)** (Impact: 21.4)
    * *Intent:* //PAGEBREAK! // Read data from inode. // Caller must hold ip->lock.
  * `namex` **(C Struct Operations)** (Impact: 19.7)
    * *Intent:* // Look up and return the inode for a path name. // If parent != 0, return the inode for the parent ...
  * `iget` **(C Struct Operations)** (Impact: 15.5)
    * *Intent:* // Find the inode with number inum on device dev // and return the in-memory copy. Does not lock // ...
  * `dirlookup` **(Compute Cores)** (Impact: 15.2)
    * *Intent:* // Look for a directory entry in a directory. // If found, set *poff to byte offset of entry.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 89 instances
* *State Mutation (weighted view):* 284
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 106`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 17`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.08
  * `Betweenness (structural):` 0.013963 | `Closeness (structural):` 0.175758
  * `Imports (Out-Degree: 18):` buf.h, defs.h, file.h, fs.h, mmu.h, param.h, proc.h, sleeplock.h...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `sh.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.554)
- **Top Global Matches:** file_cluster_4: 5.554, file_cluster_6: 8.574, file_cluster_15: 12.146
- **Magnitude:** 407.26 | **LOC:** 494 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.138; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.8%), Complexity Load (formerly Cognitive Load) (66.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gettoken` **(Many-Argument Workhorses)** (Impact: 49.2)
  * `runcmd` **(Compute Cores)** (Impact: 26.4)
    * *Intent:* // Execute cmd. Never returns.
  * `parseredirs` **(Many-Argument Workhorses)** (Impact: 15.2)
  * `nulterminate` **(Compute Cores)** (Impact: 15.0)
    * *Intent:* // NUL-terminate all the counted strings.
  * `parseexec` **(Compute Cores)** (Impact: 12.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 57 instances
* *State Mutation (weighted view):* 191
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 50`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 77`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 32`, Imports & Includes `import: 3`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.138
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` fcntl.h, types.h, user.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `proc.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.763)
- **Top Global Matches:** file_cluster_15: 6.763, file_cluster_16: 7.018, file_cluster_11: 7.346
- **Magnitude:** 377.26 | **LOC:** 535 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **8**; blast radius 23.916; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `procdump` **(C Struct Operations)** (Impact: 11.6)
    * *Intent:* //PAGEBREAK: 36 // Print a process listing to console. For debugging. // Runs when user types ^P on ...
  * `sleep` **(Compute Cores)** (Impact: 10.5)
    * *Intent:* // Atomically release lock and sleep on chan. // Reacquires lock when awakened.
  * `growproc` **(Compute Cores)** (Impact: 9.4)
    * *Intent:* // Grow current process's memory by n bytes. // Return 0 on success, -1 on failure.
  * `exit` **(I/O & Config Routines)** (Impact: 9.1)
    * *Intent:* // Exit the current process. Does not return. // An exited process remains in the zombie state // un...
  * `wait` **(I/O & Config Routines)** (Impact: 9.1)
    * *Intent:* // Wait for a child process to exit and return its pid. // Return -1 if this process has no children...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 75 instances
* *State Mutation (weighted view):* 244
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 94`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 8`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 23.916
  * `Betweenness (structural):` 0.054232 | `Closeness (structural):` 0.261261
  * `Imports (Out-Degree: 18):` defs.h, memlayout.h, mmu.h, param.h, proc.h, spinlock.h, types.h, x86.h
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `vm.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.02)
- **Top Global Matches:** file_cluster_12: 8.02, file_cluster_7: 8.104, file_cluster_5: 9.571
- **Magnitude:** 307.56 | **LOC:** 395 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 9.176; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loaduvm` **(Many-Argument Workhorses)** (Impact: 18.2)
    * *Intent:* // Load a program segment into pgdir. addr must be page-aligned // and the pages from addr to addr+s...
  * `deallocuvm` **(Many-Argument Workhorses)** (Impact: 15.2)
    * *Intent:* // Deallocate user pages to bring the process size from oldsz to // newsz. oldsz and newsz need not ...
  * `copyuvm` **(Type Conversions)** (Impact: 13.7)
    * *Intent:* // Given a parent process's page table, create a copy // of it for a child.
  * `allocuvm` **(Many-Argument Workhorses)** (Impact: 13.4)
    * *Intent:* // Allocate page tables and physical memory to grow process from oldsz to // newsz, which need not b...
  * `mappages` **(Stateful Encapsulated Methods)** (Impact: 13.3)
    * *Intent:* // Create PTEs for virtual addresses starting at va that refer to // physical addresses starting at ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 154
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 56`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 8`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.176
  * `Betweenness (structural):` 0.003387 | `Closeness (structural):` 0.153439
  * `Imports (Out-Degree: 13):` defs.h, elf.h, memlayout.h, mmu.h, param.h, proc.h, types.h, x86.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `sysfile.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.732)
- **Top Global Matches:** file_cluster_15: 7.732, file_cluster_16: 7.819, file_cluster_9: 7.913
- **Magnitude:** 289.64 | **LOC:** 445 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 7.138; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (73.9%), Complexity Load (formerly Cognitive Load) (72.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create` **(Many-Argument Workhorses)** (Impact: 24.5)
  * `sys_open` **(I/O & Config Routines)** (Impact: 15.4)
  * `argfd` **(C Struct Operations)** (Impact: 14.8)
    * *Intent:* // Fetch the nth word-sized system call argument as a file descriptor // and return both the descrip...
  * `sys_unlink` **(I/O & Config Routines)** (Impact: 13.8)
    * *Intent:* //PAGEBREAK!
  * `sys_link` **(I/O & Config Routines)** (Impact: 10.4)
    * *Intent:* // Create the path new as a link to the same inode as old.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* State Mutation `state_mutation: 45`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 11`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.138
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 18):` defs.h, fcntl.h, file.h, fs.h, mmu.h, param.h, proc.h, sleeplock.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `console.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.448)
- **Top Global Matches:** file_cluster_6: 7.448, file_cluster_8: 9.808, file_cluster_4: 15.403
- **Magnitude:** 281.56 | **LOC:** 300 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **12**; blast radius 15.621; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.1%), Complexity Load (formerly Cognitive Load) (74.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cprintf` **(Compute Cores)** (Impact: 30.3)
    * *Intent:* //PAGEBREAK: 50 // Print to the console. only understands %d, %x, %p, %s.
  * `consoleintr` **(Compute Cores)** (Impact: 27.6)
  * `printint` **(Stateful Encapsulated Methods)** (Impact: 17.2)
  * `consoleread` **(Many-Argument Workhorses)** (Impact: 15.8)
  * `cgaputc` **(Stateful Encapsulated Methods)** (Impact: 14.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 145
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 51`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 7`, Imports & Includes `import: 12`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.621
  * `Betweenness (structural):` 0.021655 | `Closeness (structural):` 0.189542
  * `Imports (Out-Degree: 18):` defs.h, file.h, fs.h, memlayout.h, mmu.h, param.h, proc.h, sleeplock.h...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `mkfs.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.287)
- **Top Global Matches:** file_cluster_12: 6.287, file_cluster_15: 7.872, file_cluster_7: 9.423
- **Magnitude:** 202.78 | **LOC:** 298 | **CtrlFlow:** 7.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 7.138; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.4%), Complexity Load (formerly Cognitive Load) (61.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Many-Argument Workhorses)** (Impact: 19.0)
  * `iappend` **(Many-Argument Workhorses)** (Impact: 16.1)
  * `wsect` **(Compute Cores)** (Impact: 5.8)
  * `rsect` **(Compute Cores)** (Impact: 5.8)
  * `balloc` **(Defensive Guards)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 30 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 60`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 17`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.138
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` assert.h, fcntl.h, fs.h, param.h, stat.h, stdio.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `string.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.527)
- **Top Global Matches:** file_cluster_15: 5.527, file_cluster_16: 7.844, file_cluster_17: 8.468
- **Magnitude:** 174.14 | **LOC:** 106 | **CtrlFlow:** 24.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 11.997; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `memmove` **(Compute Cores)** (Impact: 12.9)
  * `strncmp` **(Compute Cores)** (Impact: 10.4)
  * `safestrcpy` **(Compute Cores)** (Impact: 8.7)
    * *Intent:* // Like strncpy but guaranteed to NUL-terminate.
  * `strncpy` **(Defensive Guards)** (Impact: 8.6)
  * `memset` **(Type Conversions)** (Impact: 8.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 96
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.997
  * `Betweenness (structural):` 9.4e-05 | `Closeness (structural):` 0.189655
  * `Imports (Out-Degree: 2):` types.h, x86.h
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `runoff` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.571)
- **Top Global Matches:** file_cluster_7: 7.571, file_cluster_14: 8.202, file_cluster_12: 10.631
- **Magnitude:** 163.14 | **LOC:** 247 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (87.6%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (32.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pad` **(I/O & Config Routines)** (Impact: 1.1)
    * *Intent:* # pad stdin to multiple of 120 lines
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 8`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 24`
* *Defense:* Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.138
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `runoff1` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.713)
- **Top Global Matches:** file_cluster_2: 4.713, file_cluster_17: 6.549, file_cluster_15: 7.296
- **Magnitude:** 154.78 | **LOC:** 109 | **CtrlFlow:** 38.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.6%), Complexity Load (formerly Cognitive Load) (82.2%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 138
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`
* *Risk/State:* State Mutation `state_mutation: 46`
* *Architecture:* File & Network I/O `io: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.138
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `defs.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 6.212)
- **Top Global Matches:** file_cluster_17: 6.212, file_cluster_2: 7.334, file_cluster_11: 7.391
- **Magnitude:** 144.78 | **LOC:** 191 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); blast radius 26.337; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (55.3%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 191`, Calls & Signatures With Arguments `args: 114`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`
* *Architecture:* Public / Exported Surface `api: 127`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 26.337
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.294253
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `mp.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.522)
- **Top Global Matches:** file_cluster_12: 8.522, file_cluster_7: 9.732, file_cluster_5: 10.458
- **Magnitude:** 136.8 | **LOC:** 140 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 7.457; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.8%), Complexity Load (formerly Cognitive Load) (72.0%), Debt Markers (formerly Tech Debt) (16.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mpinit` **(I/O & Config Routines)** (Impact: 15.4)
  * `mpconfig` **(C Struct Operations)** (Impact: 10.8)
    * *Intent:* // Search for an MP configuration table. For now, // don't accept the default configurations (physad...
  * `mpsearch1` **(Stateful Encapsulated Methods)** (Impact: 7.5)
    * *Intent:* // Look for an MP structure in the len bytes at addr.
  * `mpsearch` **(C Struct Operations)** (Impact: 5.9)
    * *Intent:* // Search for the MP Floating Pointer Structure, which according to the // spec is in one of the fol...
  * `sum` **(Stateful Encapsulated Methods)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 30`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.457
  * `Betweenness (structural):` 0.000178 | `Closeness (structural):` 0.011494
  * `Imports (Out-Degree: 9):` defs.h, memlayout.h, mmu.h, mp.h, param.h, proc.h, types.h, x86.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `exec.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 7.631)
- **Top Global Matches:** file_cluster_1: 7.631, file_cluster_3: 48.495, file_cluster_8: 70.233
- **Magnitude:** 136.28 | **LOC:** 115 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 9.711; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.5%), Guard Balance (formerly Safety Score) (83.6%), Debt Markers (formerly Tech Debt) (19.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exec` **(Many-Argument Workhorses)** (Impact: 43.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 30`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.711
  * `Betweenness (structural):` 0.004004 | `Closeness (structural):` 0.045977
  * `Imports (Out-Degree: 14):` defs.h, elf.h, memlayout.h, mmu.h, param.h, proc.h, types.h, x86.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `printf.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.786)
- **Top Global Matches:** file_cluster_8: 6.786, file_cluster_6: 17.387, file_cluster_3: 19.896
- **Magnitude:** 135.12 | **LOC:** 86 | **CtrlFlow:** 34.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.138; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `printf` **(Many-Argument Workhorses)** (Impact: 42.4)
    * *Intent:* // Print to the given fd. Only understands %d, %x, %p, %s.
  * `printint` **(Stateful Encapsulated Methods)** (Impact: 19.2)
  * `putc` **(Encapsulated Accessors)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 23`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.138
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` stat.h, types.h, user.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `log.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.537)
- **Top Global Matches:** file_cluster_16: 6.537, file_cluster_15: 8.224, file_cluster_2: 9.314
- **Magnitude:** 124.48 | **LOC:** 235 | **CtrlFlow:** 12.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **7**; blast radius 10.501; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.9%), Complexity Load (formerly Cognitive Load) (62.5%), Debt Markers (formerly Tech Debt) (48.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `log_write` **(Compute Cores)** (Impact: 10.9)
    * *Intent:* // Caller has modified b->data and is done with the buffer. // Record the block number and pin in th...
  * `begin_op` **(Compute Cores)** (Impact: 6.8)
    * *Intent:* // called at the start of each FS system call.
  * `end_op` **(I/O & Config Routines)** (Impact: 6.5)
    * *Intent:* // called at the end of each FS system call. // commits if this was the last outstanding operation.
  * `initlog` **(Compute Cores)** (Impact: 3.5)
  * `install_trans` **(C Struct Operations)** (Impact: 2.7)
    * *Intent:* // Copy committed blocks from log to their home location
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* State Mutation `state_mutation: 27`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.501
  * `Betweenness (structural):` 0.0035 | `Closeness (structural):` 0.161111
  * `Imports (Out-Degree: 11):` buf.h, defs.h, fs.h, param.h, sleeplock.h, spinlock.h, types.h
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `umalloc.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.47)
- **Top Global Matches:** file_cluster_9: 8.47, file_cluster_12: 9.324, file_cluster_16: 10.692
- **Magnitude:** 120.44 | **LOC:** 91 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 8.363; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.7%), Complexity Load (formerly Cognitive Load) (71.8%), Debt Markers (formerly Tech Debt) (23.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `free` **(Compute Cores)** (Impact: 15.2)
  * `malloc` **(Compute Cores)** (Impact: 12.7)
  * `morecore` **(Stateful Encapsulated Methods)** (Impact: 5.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 27`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 4`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.363
  * `Betweenness (structural):` 0.0001 | `Closeness (structural):` 0.022989
  * `Imports (Out-Degree: 4):` param.h, stat.h, types.h, user.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `ulib.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.932)
- **Top Global Matches:** file_cluster_12: 6.932, file_cluster_7: 8.534, file_cluster_15: 9.181
- **Magnitude:** 120.42 | **LOC:** 107 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **5**; blast radius 14.223; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.8%), Guard Balance (formerly Safety Score) (79.4%), Complexity Load (formerly Cognitive Load) (64.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gets` **(Compute Cores)** (Impact: 9.5)
  * `strchr` **(Type Conversions)** (Impact: 5.6)
  * `strcmp` **(Compute Cores)** (Impact: 5.5)
  * `atoi` **(Compute Cores)** (Impact: 4.7)
  * `memmove` **(Parameter Forwarders)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 9`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.223
  * `Betweenness (structural):` 0.001314 | `Closeness (structural):` 0.068966
  * `Imports (Out-Degree: 5):` fcntl.h, stat.h, types.h, user.h, x86.h
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `grep.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 5.95)
- **Top Global Matches:** file_cluster_9: 5.95, file_cluster_15: 8.516, file_cluster_16: 9.034
- **Magnitude:** 118.56 | **LOC:** 108 | **CtrlFlow:** 28.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.138; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `matchhere` **(Compute Cores)** (Impact: 14.5)
    * *Intent:* // matchhere: search for re at beginning of text
  * `matchstar` **(Compute Cores)** (Impact: 12.4)
    * *Intent:* // matchstar: search for c*re at beginning of text
  * `grep` **(Compute Cores)** (Impact: 11.7)
  * `main` **(Compute Cores)** (Impact: 10.0)
  * `match` **(Compute Cores)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 17`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 8`, Imports & Includes `import: 3`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.138
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` stat.h, types.h, user.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bio.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.566)
- **Top Global Matches:** file_cluster_15: 6.566, file_cluster_16: 7.841, file_cluster_11: 8.866
- **Magnitude:** 109.08 | **LOC:** 145 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 8.839; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (88.0%), Guard Balance (formerly Safety Score) (79.5%), Complexity Load (formerly Cognitive Load) (62.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bget` **(C Struct Operations)** (Impact: 13.8)
    * *Intent:* // Look through buffer cache for block on device dev. // If not found, allocate a buffer. // In eith...
  * `brelse` **(Compute Cores)** (Impact: 5.3)
    * *Intent:* // Release a locked buffer. // Move to the head of the MRU list.
  * `bread` **(Compute Cores)** (Impact: 4.0)
    * *Intent:* // Return a locked buf with the contents of the indicated block.
  * `bwrite` **(Parameter Forwarders)** (Impact: 3.2)
    * *Intent:* // Write b's contents to disk. Must be locked.
  * `binit` **(I/O & Config Routines)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 74
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 26`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.839
  * `Betweenness (structural):` 0.000439 | `Closeness (structural):` 0.123932
  * `Imports (Out-Degree: 9):` buf.h, defs.h, fs.h, param.h, sleeplock.h, spinlock.h, types.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pipe.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.82)
- **Top Global Matches:** file_cluster_9: 8.82, file_cluster_12: 10.934, file_cluster_15: 11.999
- **Magnitude:** 108.48 | **LOC:** 122 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 9.437; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (76.3%), Complexity Load (formerly Cognitive Load) (75.0%), Guard Balance (formerly Safety Score) (71.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pipealloc` **(Compute Cores)** (Impact: 13.9)
  * `piperead` **(Compute Cores)** (Impact: 13.1)
  * `pipeclose` **(Type Conversions)** (Impact: 11.2)
  * `pipewrite` **(Compute Cores)** (Impact: 11.1)
    * *Intent:* //PAGEBREAK: 40
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 9`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.437
  * `Betweenness (structural):` 0.002007 | `Closeness (structural):` 0.115079
  * `Imports (Out-Degree: 13):` defs.h, file.h, fs.h, mmu.h, param.h, proc.h, sleeplock.h, spinlock.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `file.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.316)
- **Top Global Matches:** file_cluster_15: 6.316, file_cluster_11: 7.628, file_cluster_16: 8.126
- **Magnitude:** 106.38 | **LOC:** 158 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 9.54; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (95.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `filewrite` **(Many-Argument Workhorses)** (Impact: 22.0)
    * *Intent:* //PAGEBREAK! // Write to file f.
  * `fileread` **(Compute Cores)** (Impact: 10.9)
    * *Intent:* // Read from file f.
  * `fileclose` **(Compute Cores)** (Impact: 9.7)
    * *Intent:* // Close file f. (Decrement ref count, close when reaches 0.)
  * `filestat` **(Parameter Forwarders)** (Impact: 4.0)
    * *Intent:* // Get metadata about file f.
  * `filealloc` **(Interface Declarations)** (Impact: 3.8)
    * *Intent:* // Allocate a file structure.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.54
  * `Betweenness (structural):` 0.005151 | `Closeness (structural):` 0.15847
  * `Imports (Out-Degree: 11):` defs.h, file.h, fs.h, param.h, sleeplock.h, spinlock.h, types.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `syscall.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.902)
- **Top Global Matches:** file_cluster_12: 6.902, file_cluster_15: 8.76, file_cluster_7: 8.948
- **Magnitude:** 92.1 | **LOC:** 146 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 8.745; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (63.0%), Complexity Load (formerly Cognitive Load) (34.6%), Debt Markers (formerly Tech Debt) (31.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `argptr` **(Type Conversions)** (Impact: 10.7)
    * *Intent:* // Fetch the nth word-sized system call argument as a pointer // to a block of memory of size bytes....
  * `fetchstr` **(Type Conversions)** (Impact: 7.7)
    * *Intent:* // Fetch the nul-terminated string at addr from the current process. // Doesn't actually copy the st...
  * `syscall` **(Compute Cores)** (Impact: 5.8)
  * `fetchint` **(Type Conversions)** (Impact: 5.7)
    * *Intent:* // User code makes a system call with INT T_SYSCALL. // System call number in %eax. // Arguments on ...
  * `argstr` **(Parameter Forwarders)** (Impact: 3.9)
    * *Intent:* // Fetch the nth word-sized system call argument as a string pointer. // Check that the pointer is v...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 9`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.745
  * `Betweenness (structural):` 0.001216 | `Closeness (structural):` 0.041051
  * `Imports (Out-Degree: 10):` defs.h, memlayout.h, mmu.h, param.h, proc.h, syscall.h, types.h, x86.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `ide.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 8.827)
- **Top Global Matches:** file_cluster_16: 8.827, file_cluster_15: 9.478, file_cluster_9: 9.494
- **Magnitude:** 83.66 | **LOC:** 169 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 7.138; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.8%), Complexity Load (formerly Cognitive Load) (55.5%), Debt Markers (formerly Tech Debt) (51.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `iderw` **(Compute Cores)** (Impact: 12.9)
    * *Intent:* //PAGEBREAK! // Sync buf with disk. // If B_DIRTY is set, write buf to disk, clear B_DIRTY, set B_VA...
  * `idestart` **(Stateful Encapsulated Methods)** (Impact: 12.7)
    * *Intent:* // Start the request for b. Caller must hold idelock.
  * `ideintr` **(I/O & Config Routines)** (Impact: 6.5)
    * *Intent:* // Interrupt handler.
  * `idewait` **(Stateful Encapsulated Methods)** (Impact: 6.2)
    * *Intent:* // Wait for IDE disk to become ready.
  * `ideinit` **(I/O & Config Routines)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 12`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 3`, Imports & Includes `import: 12`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.138
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` buf.h, defs.h, fs.h, memlayout.h, mmu.h, param.h, proc.h, sleeplock.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `spinlock.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.05)
- **Top Global Matches:** file_cluster_12: 7.05, file_cluster_7: 8.569, file_cluster_5: 9.642
- **Magnitude:** 82.44 | **LOC:** 127 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **8**; blast radius 16.743; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (76.1%), Guard Balance (formerly Safety Score) (72.3%), Complexity Load (formerly Cognitive Load) (66.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getcallerpcs` **(Compute Cores)** (Impact: 11.2)
    * *Intent:* // Record the current call stack in pcs[] by following the %ebp chain.
  * `popcli` **(Compute Cores)** (Impact: 5.5)
  * `acquire` **(Compute Cores)** (Impact: 5.2)
    * *Intent:* // Acquire the lock. // Loops (spins) until the lock is acquired. // Holding a lock for a long time ...
  * `release` **(Compute Cores)** (Impact: 4.0)
    * *Intent:* // Release the lock.
  * `holding` **(Parameter Forwarders)** (Impact: 3.3)
    * *Intent:* // Check whether this cpu is holding the lock.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.743
  * `Betweenness (structural):` 0.005709 | `Closeness (structural):` 0.214815
  * `Imports (Out-Degree: 9):` defs.h, memlayout.h, mmu.h, param.h, proc.h, spinlock.h, types.h, x86.h
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `memide.c` (C) | Magnitude: 29.38 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Pointers & Addressing (pointers: 14), Imports & Includes (import: 11), Branches & Conditionals (branch: 6)
- `uart.c` (C) | Magnitude: 34.54 | Delta: **0.127** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Calls & Signatures With Arguments (args: 19), File & Network I/O (io: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `vm.c` (C) | Magnitude: 307.56 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 201), Pointers & Addressing (pointers: 85), State Mutation (state_mutation: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 52)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `sysfile.c` (C) | Magnitude: 289.64 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 286), Pointers & Addressing (pointers: 103), Structural Keywords (return/def/void/export) (structural_boundaries: 93), Branches & Conditionals (branch: 57)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `main.c` (C) | Magnitude: 28.02 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Calls & Signatures With Arguments (args: 8), Imports & Includes (import: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `Makefile` (MAKEFILE) | Magnitude: 55.2 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 147), File & Network I/O (io: 45), Variable Declarations (core_var_decl: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 26)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `kbd.c` (C) | Magnitude: 55.96 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Bitwise Operations (bitwise_ops: 17), State Mutation (state_mutation: 12), Branches & Conditionals (branch: 11)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `proc.c` -> **Severity: 5.423** (Bridge: 0.0542 * Flux: 100.0%)
- `console.c` -> **Severity: 2.166** (Bridge: 0.0217 * Flux: 100.0%)
- `fs.c` -> **Severity: 1.396** (Bridge: 0.014 * Flux: 100.0%)
- `spinlock.c` -> **Severity: 0.571** (Bridge: 0.0057 * Flux: 100.0%)
- `lapic.c` -> **Severity: 0.521** (Bridge: 0.0053 * Flux: 98.6719%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `proc.c` -> **Severity: 20.989** (Embedded: 0.2613 * Error Risk: 80.3357%)
- `defs.h` -> **Severity: 16.28** (Embedded: 0.2943 * Error Risk: 55.3256%)
- `string.c` -> **Severity: 16.174** (Embedded: 0.1897 * Error Risk: 85.2835%)
- `x86.h` -> **Severity: 16.149** (Embedded: 0.3116 * Error Risk: 51.8174%)
- `spinlock.c` -> **Severity: 15.537** (Embedded: 0.2148 * Error Risk: 72.3279%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `x86.h` -> **Severity: 3173.7** (Blast Radius: 31.737 * Doc Risk: 100.0%)
- `proc.c` -> **Severity: 2391.6** (Blast Radius: 23.916 * Doc Risk: 100.0%)
- `spinlock.c` -> **Severity: 1674.3** (Blast Radius: 16.743 * Doc Risk: 100.0%)
- `console.c` -> **Severity: 1562.1** (Blast Radius: 15.621 * Doc Risk: 100.0%)
- `ulib.c` -> **Severity: 1422.3** (Blast Radius: 14.223 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 359 literal sites + 9 sites through wrappers = 368
- **`memory_alloc`:** 9 literal sites + 5 sites through wrappers = 14
- **`panics_and_aborts`:** 247 literal sites + 9 sites through wrappers = 256

- `panic` (function, debug_prints, primitive): 9 call sites in 1 files -- `sh.c`
- `panic` (function, panics_and_aborts, primitive): 9 call sites in 1 files -- `sh.c`
- `backcmd` (function, memory_alloc, primitive): 1 call sites in 1 files -- `sh.c`
- `execcmd` (function, memory_alloc, primitive): 1 call sites in 1 files -- `sh.c`
- `listcmd` (function, memory_alloc, primitive): 1 call sites in 1 files -- `sh.c`
- `parsepipe` (function, memory_alloc, via pipecmd): 1 call sites in 1 files -- `sh.c`
- `pipecmd` (function, memory_alloc, primitive): 1 call sites in 1 files -- `sh.c`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1270 call pairs -- scoped 39.9%, unique 20.9%, ambiguous 16.6%, external 22.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 1227 | 41.2% | 21.4% | 17.2% | 20.1% |
| shell | 36 | 2.8% | 0.0% | 0.0% | 97.2% |
| perl | 5 | 0.0% | 0.0% | 0.0% | 100.0% |
| assembly | 2 | 0.0% | 100.0% | 0.0% | 0.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 56 source files by call graph, 22 headers by include count, 10 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `proc.c` | 21 (+9 possible) | 64 | 113 |
| `spinlock.c` | 13 | 55 | 134 |
| `console.c` | 10 (+9 possible) | 11 | 25 |
| `fs.c` | 7 | 21 | 55 |
| `string.c` | 6 (+13 possible) | 9 | 32 |

| Header | Files that include it |
|---|---|
| `types.h` | 46 |
| `param.h` | 25 |
| `defs.h` | 24 |
| `stat.h` | 20 |
| `x86.h` | 20 |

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
