# ARCHITECTURAL_BRIEF: MS-DOS
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/microsoft/MS-DOS.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1003 analyzed artifact(s), 302665 LOC.
- **Load-bearing artifact:** `v4.0/src/INC/DOSSYM.INC` -- 94 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `v4.0/src/INC/DOSSYM.INC` -- pulls in 22 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `v4.0/src/SELECT/GET_STAT.C` at magnitude 9771.12 (structural weight, not risk).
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
| Total Artifacts | 1555 |
| Analyzed Artifacts (Scanned) | 1003 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 552 |
| Total LOC | 302665 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 64.5% |
| Dominant Lang | ASSEMBLY |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.798 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2846 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.0067 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 99 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| ASSEMBLY | 828 | 274383 | 82.6% |
| C | 148 | 27817 | 14.8% |
| PLAINTEXT | 8 | 0 | 0.8% |
| BATCH | 7 | 128 | 0.7% |
| MAKEFILE | 7 | 307 | 0.7% |
| MARKDOWN | 3 | 0 | 0.3% |
| LIVECODE | 2 | 30 | 0.2% |

## 4.1 SOURCE ENCODINGS
> 102 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 901 |
| cp1252 | cp1252-fallback | 80 |
| latin-1 | latin-1-fallback | 22 |

> 50 guessed file(s) read as double-byte text that decodes strictly as shift_jis: if that is the estate's code page, rescan with `--source-encoding shift_jis` (or the right one of those). E.g. `v4.0/src/CMD/FASTOPEN/FASTOPEN.TXT`, `v4.0/src/CMD/CHKDSK/CHKINIT.ASM`, `v4.0/src/CMD/FASTOPEN/FASTINIT.ASM`, `v4.0/src/CMD/FORMAT/FOREXEC.ASM`, `v4.0/src/CMD/FORMAT/FORINIT.ASM` and 45 more.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 47%, Parameter Forwarders Files 17%, Large Core Modules (3) 16%, Large Core Modules 6%, Data / Markup / Trivial 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 992 | 98.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 11 | 1.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 552*

**Composition by Extension & Reason:**
- `.asm`: 62x Excluded (Binary Format Detected), 15x Zero-Density Threshold (LOC: 256, Signals: 0), 12x Excluded (ignored directory: DEBUG)
- `no_extension`: 66x Unsupported Format (.undeterminable), 5x Unresolved Ambiguity (No Retainable Structure), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.lnk`: 50x Unsupported Format (.lnk), 1x Excluded (ignored directory: DEBUG)
- `.skl`: 48x Unsupported Format (.skl), 1x Excluded (ignored directory: DEBUG)
- `.exe`: 45x Excluded (Explicitly Denied Extension: '.EXE')
- `.com`: 29x Excluded (Binary Format Detected)
- `.md`: 21x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.inc`: 2x Zero-Density Threshold (LOC: 64, Signals: 0), 1x Excluded (ignored directory: DEBUG), 1x Excluded (Embedded Array/Matrix Payload: 5603 commas in 802 LOC)
- `.lib`: 18x Excluded (Explicitly Denied Extension: '.LIB'), 1x Unsupported Format (.lib)
- `.obj`: 18x Excluded (Explicitly Denied Extension: '.OBJ')
- `.equ`: 17x Unsupported Format (.equ)
- `.doc`: 15x Excluded (Explicitly Denied Extension: '.DOC')
- `.bas`: 13x Excluded (Binary Format Detected), 1x Excluded (Unsupported Extension: '.BAS')
- `.ext`: 14x Unsupported Format (.ext)
- `.pdf`: 12x Excluded (Explicitly Denied Extension: '.pdf')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 90.7 | 7.1 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 88.6 | 22.6 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 11.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 21.7 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 10.0 | 3.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 17.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 5.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 47.2 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 7367 | 389 | 21 | `v2.0/source/DEBASM.ASM` |
| cleanup | 8 | 6 | 0 | `v4.0/src/TOOLS/BLD/INC/IO.H` |
| guards | 8904 | 498 | 24 | `v2.0/source/DOSSYM_v211.ASM` |
| danger | 991 | 158 | 1 | `v4.0/src/CMD/BACKUP/BACKUP.C` |
| concurrency | 715 | 160 | 2 | `v1.25/source/ASM.ASM` |
| connectivity | 6723 | 613 | 15 | `v4.0/src/CMD/FDISK/DOSCALL.H` |
| io | 673 | 71 | 0 | `v4.0/src/DEV/XMA2EMS/DIAGS.ASM` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 9 | 2 | 0 | `v4.0/src/TOOLS/BLD/INC/TIME.H` |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 308 | 91 | 0 | `v1.25/source/COMMAND.ASM` |
| tests | 43 | 10 | 0 | `v4.0/src/CMD/RESTORE/RTOLD1.C` |
| docs | 360 | 40 | 0 | `v4.0/src/CMD/FDISK/DOSCALL.H` |
| debt | 527 | 133 | 1 | `v4.0/src/CMD/BACKUP/BACKUP.C` |
| mutation | 14178 | 476 | 29 | `v4.0/src/CMD/BACKUP/BACKUP.C` |
| dead_code | 5160 | 390 | 14 | `v4.0/src/DOS/EXTATTR.ASM` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 12 | 2 | 0 | `v4.0/src/TOOLS/BLD/INC/MATH.H` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `v4.0/src/DEV/XMA2EMS/DIAGS.ASM` (Hits: 89)
- `v4.0/src/DEV/XMA2EMS/XMA1DIAG.INC` (Hits: 89)
- `v1.25/source/IO.ASM` (Hits: 68)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **DOSSYM.INC** (`v4.0/src/INC/DOSSYM.INC`) — 94 inbound connections
2. **STRUC.INC** (`v4.0/src/INC/STRUC.INC`) — 57 inbound connections
3. **SYSMSG.INC** (`v4.0/src/INC/SYSMSG.INC`) — 45 inbound connections
4. **DOSSYM.ASM** (`v2.0/source/DOSSYM.ASM`) — 18 inbound connections
5. **CASTRUC.INC** (`v4.0/src/SELECT/CASTRUC.INC`) — 15 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **DOSSYM.INC** (`v4.0/src/INC/DOSSYM.INC`) — 22 outbound dependencies
2. **SMDOSSYM.INC** (`v4.0/src/INC/SMDOSSYM.INC`) — 17 outbound dependencies
3. **MEMMINC.ASM** (`v4.0/src/MEMM/MEMM/MEMMINC.ASM`) — 17 outbound dependencies
4. **KEYBCMD.ASM** (`v4.0/src/CMD/KEYB/KEYBCMD.ASM`) — 16 outbound dependencies
5. **STDDATA.ASM** (`v4.0/src/DOS/STDDATA.ASM`) — 16 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `START` **(Many-Argument Workhorses)** (@ `v4.0/src/CMD/SYS/SYS1.ASM`) -> Impact: **312.7** | LOC: 3343
- `main` **(Many-Argument Workhorses)** (@ `v4.0/src/CMD/REPLACE/REPLACE.C`) -> Impact: **240.3** | LOC: 476
  * *Intent:* /* dexit load_msg */ /* dfree parser_prep */ /* display_exit putbyte */ /* display_msg putdword */ /* doadd putword */ /* docopy restore */ /* dodir s...
- `restore_a_file` **(Many-Argument Workhorses)** (@ `v4.0/src/CMD/RESTORE/RTFILE.C`) -> Impact: **209.1** | LOC: 542
  * *Intent:* /* file under the proper path. If the path is not found, build */ /* the path. */ /* It then enter a loop to do reading the source disk and */ /* writ...
- `START` **(Many-Argument Workhorses)** (@ `v4.0/src/CMD/TREE/TREE.ASM`) -> Impact: **184.9** | LOC: 1476
- `valid_input_date` **(Many-Argument Workhorses)** (@ `v4.0/src/CMD/RESTORE/RTT2.C`) -> Impact: **161.6** | LOC: 236
  * *Intent:* /* */ /* EFFECTS: */ /* */ /* INTERNAL REFERENCES: */ /* ROUTINES: */ /* usererror */ /* unexperror */ /* putmsg */ /* set_reset_test_flag */ /* */ /*...
- `check_target_filespec` **(Many-Argument Workhorses)** (@ `v4.0/src/CMD/RESTORE/RESTPARS.C`) -> Impact: **135.4** | LOC: 353
  * *Intent:* /* for user to "Insert diskette for drive %1" */ qregs.x.ax = SETLOGICALDRIVE; /*;AN000;8*/ qregs.h.bl = srcddir[0] - 'A' + 1; /*;AN000;8*/ intdos(&qr...
- `next_level_down` **(Many-Argument Workhorses)** (@ `v4.0/src/CMD/SYS/SYS2.ASM`) -> Impact: **133.5** | LOC: 1083
- `search_src_disk_old` **(Many-Argument Workhorses)** (@ `v4.0/src/CMD/RESTORE/RTOLD.C`) -> Impact: **131.0** | LOC: 219
  * *Intent:* /* cammand line. */ /* */ /* Whenever there is a file found, subroutine filespecmatch */ /* is called to match the file path, and file extension. */ /...
- `findfile_new` **(Many-Argument Workhorses)** (@ `v4.0/src/CMD/RESTORE/RTNEW1.C`) -> Impact: **123.9** | LOC: 201
  * *Intent:* /* /* SUBROUTINE NAME : findfile_new /* /* DESCRIPTIVE NAME : Find a file with matching file name from /* the file CONTROL.xxx. /* /* FUNCTION: For ne...
- `dorestore` **(Many-Argument Workhorses)** (@ `v4.0/src/CMD/RESTORE/RTDO.C`) -> Impact: **120.3** | LOC: 313
  * *Intent:* /* 5. Check whether the diskette contains old or new data /* format. /* 6. ouput "file were backup xx-xx-xx" /* /* For each diskette, do the following...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `v4.0/src/CMD/FDISK` | 38 | 38835.17 | 33.99% | 0.0% |
| `v4.0/src/SELECT` | 61 | 12766.88 | 3.83% | 8.04% |
| `v4.0/src/DOS` | 83 | 7948.24 | 6.84% | 15.26% |
| `v2.0/source` | 39 | 6434.54 | 6.71% | 11.01% |
| `v1.25/source` | 7 | 5658.16 | 13.53% | 17.83% |
| `v4.0/src/CMD/COMMAND` | 39 | 5584.86 | 7.21% | 37.21% |
| `v4.0/src/BIOS` | 34 | 4842.7 | 5.57% | 15.93% |
| `v4.0/src/DEV/PRINTER` | 10 | 4777.06 | 13.09% | 21.08% |
| `v4.0/src/INC` | 76 | 4486.32 | 5.44% | 4.32% |
| `v4.0/src/CMD/RESTORE` | 23 | 3951.96 | 34.63% | 32.2% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `v4.0/src/DEV/XMAEM/XMAEM.MAK` -> **100.0%** Exposure
- `v4.0/src/DEV/XMAEM/INDEEMU.ASM` -> **99.9932%** Exposure
- `v2.0/source/MSHEAD.ASM` -> **99.9925%** Exposure
- `v4.0/src/INC/MSHEAD.ASM` -> **99.9925%** Exposure
- `v4.0/src/DEV/XMAEM/INDEI15.ASM` -> **99.972%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `v4.0/src/CMD/ATTRIB/ATTRIB.C` -> **100.0%** Exposure
- `v4.0/src/CMD/BACKUP/BACKUP.C` -> **100.0%** Exposure
- `v4.0/src/CMD/FC/FC.C` -> **100.0%** Exposure
- `v4.0/src/CMD/FC/FGETL.C` -> **100.0%** Exposure
- `v4.0/src/CMD/FC/NTOI.C` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `v4.0/src/DEV/PRINTER/CPSPM10.ASM` -> **136** Orphaned Functions | **0** Duplicates
- `v4.0/src/CMD/FASTOPEN/FASTINIT.ASM` -> **70** Orphaned Functions | **0** Duplicates
- `v4.0/src/DEV/SMARTDRV/SMARTDRV.ASM` -> **55** Orphaned Functions | **2** Duplicates
- `v4.0/src/DEV/RAMDRIVE/RAMDRIVE.ASM` -> **45** Orphaned Functions | **2** Duplicates
- `v4.0/src/INC/SHELLRD.INC` -> **43** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `46` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2385` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `v4.0/src/SELECT/GET_STAT.C` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.027)
- **Top Global Matches:** file_cluster_2: 4.027, file_cluster_17: 4.993, file_cluster_15: 5.766
- **Magnitude:** 9771.12 | **LOC:** 1217 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.662; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.3%), Complexity Load (formerly Cognitive Load) (66.5%), Connectivity (formerly Api Exposure) (65.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 165 instances
* *State Mutation (weighted view):* 610
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 280`, Commented-Out Code `dead_code: 5`
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` dos.h, extern.h, get_stat.h, stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `v4.0/src/CMD/FDISK/D_MENUS.C` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.55)
- **Top Global Matches:** file_cluster_12: 5.55, file_cluster_7: 6.7, file_cluster_2: 6.828
- **Magnitude:** 5842.18 | **LOC:** 942 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.662; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (76.5%), Complexity Load (formerly Cognitive Load) (68.0%), Connectivity (formerly Api Exposure) (4.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 59 instances
* *State Mutation (weighted view):* 238
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 120`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` ctype.h, dos.h, extern.h, fdisk.h, fdiskmsg.h, stdio.h, string.h, subtype.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `v4.0/src/CMD/FDISK/FDISK.C` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.689)
- **Top Global Matches:** file_cluster_12: 5.689, file_cluster_2: 6.06, file_cluster_17: 6.951
- **Magnitude:** 5802.42 | **LOC:** 1122 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.662; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (77.3%), Complexity Load (formerly Cognitive Load) (67.0%), Connectivity (formerly Api Exposure) (56.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 282
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 144`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` ctype.h, dos.h, doscall.h, extern.h, fdisk.h, fdiskmsg.h, msgret.h, process.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `v4.0/src/CMD/FDISK/C_MENUS.C` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.429)
- **Top Global Matches:** file_cluster_12: 5.429, file_cluster_7: 5.562, file_cluster_2: 7.684
- **Magnitude:** 5633.04 | **LOC:** 1068 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.662; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.0%), Complexity Load (formerly Cognitive Load) (69.1%), Connectivity (formerly Api Exposure) (5.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 168
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 76`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` dos.h, extern.h, fdisk.h, fdiskmsg.h, stdio.h, subtype.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `v4.0/src/CMD/FDISK/INPUT.C` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.85)
- **Top Global Matches:** file_cluster_2: 3.85, file_cluster_17: 5.048, file_cluster_15: 5.825
- **Magnitude:** 5557.71 | **LOC:** 674 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.662; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (73.3%), Complexity Load (formerly Cognitive Load) (69.8%), Connectivity (formerly Api Exposure) (6.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 71 instances
* *State Mutation (weighted view):* 251
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 91`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 109`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 9`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` ctype.h, dos.h, doscall.h, extern.h, fdisk.h, fdiskmsg.h, stdio.h, string.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `v4.0/src/CMD/FDISK/DISPLAY.C` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.588)
- **Top Global Matches:** file_cluster_2: 4.588, file_cluster_17: 5.608, file_cluster_15: 6.181
- **Magnitude:** 2249.84 | **LOC:** 407 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.662; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (79.6%), Complexity Load (formerly Cognitive Load) (70.6%), Dead Code Surface (formerly Dead Code) (8.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 172
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 82`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` ctype.h, dos.h, doscall.h, extern.h, fdisk.h, fdiskmsg.h, stdio.h, subtype.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `v4.0/src/CMD/FDISK/MAIN.C` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.47)
- **Top Global Matches:** file_cluster_2: 4.47, file_cluster_17: 5.866, file_cluster_15: 6.457
- **Magnitude:** 2205.17 | **LOC:** 333 | **CtrlFlow:** 34.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.662; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (79.8%), Guard Balance (formerly Safety Score) (72.2%), Connectivity (formerly Api Exposure) (3.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 12`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` ctype.h, dos.h, doscall.h, extern.h, fdisk.h, fdiskmsg.h, msgret.h, process.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `v4.0/src/CMD/BACKUP/BACKUP.C` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.159)
- **Top Global Matches:** file_cluster_4: 9.159, file_cluster_12: 9.186, file_cluster_7: 10.642
- **Magnitude:** 2183.78 | **LOC:** 4385 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 2.069; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.4%), Connectivity (formerly Api Exposure) (61.7%)
- **Documentation Coverage:** 74.2268% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `display_msg` **(Compute Cores)** (Impact: 56.7)
    * *Intent:* /************************************************************/
  * `check_path_validity` **(Compute Cores)** (Impact: 45.6)
    * *Intent:* sublist.one = 0; /*;AN000;p2592*/ sublist.max_width1 = (BYTE)strlen(t); /*;AN000;p2592*/ sublist.min...
  * `check_date` **(Compute Cores)** (Impact: 33.6)
    * *Intent:* else /*;AN000;4*/ display_it (ax,STDERR,1,NOWAIT,(BYTE)PARSEERROR); /*;AN000;6*/ return_code = RETCO...
  * `parser` **(Many-Argument Workhorses)** (Impact: 28.3)
    * *Intent:* dta_addr = (struct FileFindBuf *)&dta; /* Get address of FindFile buffer */ return; /*;AN000;6*/ } /...
  * `see_if_it_should_be_backed_up` **(I/O & Config Routines)** (Impact: 26.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 330 instances
* *State Mutation (weighted view):* 1185
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 408`, Structural Keywords (return/def/void/export) `structural_boundaries: 254`, Calls & Signatures With Arguments `args: 143`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 49`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 109`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 525`, Commented-Out Code `dead_code: 35`, FIXME / HACK Markers `fragile_debt: 17`
* *Architecture:* Public / Exported Surface `api: 93`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 96`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.069
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.002885
  * `Imports (Out-Degree: 1):` backpars.h, backup.h, direct.h, dos.h, doscalls.h, malloc.h, process.h, stdlib.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `v1.25/source/ASM.ASM` (ASSEMBLY | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.809)
- **Top Global Matches:** file_cluster_15: 5.809, file_cluster_11: 7.268, file_cluster_16: 8.153
- **Magnitude:** 1825.8 | **LOC:** 4006 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); blast radius 8.591; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.5%), Complexity Load (formerly Cognitive Load) (20.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `NWAIT` **(Many-Argument Workhorses)** (Impact: 29.0)
  * `FACTOR` **(Compute Cores)** (Impact: 25.5)
  * `REGCHK` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `GRP3` **(Compute Cores)** (Impact: 21.5)
  * `MROPS` **(Many-Argument Workhorses)** (Impact: 19.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 125 instances
* *State Mutation (weighted view):* 401
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 319`, Structural Keywords (return/def/void/export) `structural_boundaries: 1739`, Calls & Signatures With Arguments `args: 1914`, Function Declarations `func_start: 477`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 151`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* None
* *Defense:* Locks & Synchronization `sync_locks: 47`, Immutability (const/readonly/final) `immutability_locks: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 8.591
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.015711
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `v1.25/source/MSDOS.ASM` (ASSEMBLY | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.332)
- **Top Global Matches:** file_cluster_15: 6.332, file_cluster_11: 7.444, file_cluster_16: 8.496
- **Magnitude:** 1710.08 | **LOC:** 4031 | **CtrlFlow:** 7.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); blast radius 3.133; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (76.8%), Guard Balance (formerly Safety Score) (55.2%), Connectivity (formerly Api Exposure) (47.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SETDATE` **(Many-Argument Workhorses)** (Impact: 16.9)
  * `SMALREC` **(Type Conversions)** (Impact: 12.8)
  * `LOAD` **(Type Conversions)** (Impact: 12.5)
  * `INCHK` **(Many-Argument Workhorses)** (Impact: 12.4)
  * `GETCH` **(Compute Cores)** (Impact: 12.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 87 instances
* *State Mutation (weighted view):* 315
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 248`, Structural Keywords (return/def/void/export) `structural_boundaries: 1819`, Calls & Signatures With Arguments `args: 1835`, Function Declarations `func_start: 404`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 141`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 31`
* *Defense:* Locks & Synchronization `sync_locks: 22`, Immutability (const/readonly/final) `immutability_locks: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.133
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.008204
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `v4.0/src/DEV/SMARTDRV/SMARTDRV.ASM` (ASSEMBLY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.218)
- **Top Global Matches:** file_cluster_15: 7.218, file_cluster_12: 7.951, file_cluster_11: 8.332
- **Magnitude:** 1694.0 | **LOC:** 7587 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.662; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (57.2%), Guard Balance (formerly Safety Score) (54.3%), Mutation Surface (formerly State Flux) (48.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pbw$4` **(Many-Argument Workhorses)** (Impact: 23.3)
    * *Intent:* ; ; error exit ;
  * `FIRST_ARG` **(Compute Cores)** (Impact: 20.2)
  * `do_it` **(Many-Argument Workhorses)** (Impact: 18.3)
  * `CHECK_SYS` **(Compute Cores)** (Impact: 15.1)
  * `GET_AVAIL` **(Compute Cores)** (Impact: 13.5)
    * *Intent:* ; ; Allocate drive memory ;
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 75 instances
* *State Mutation (weighted view):* 247
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 299`, Structural Keywords (return/def/void/export) `structural_boundaries: 2077`, Calls & Signatures With Arguments `args: 1977`, Function Declarations `func_start: 393`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 97`, Commented-Out Code `dead_code: 35`, FIXME / HACK Markers `fragile_debt: 8`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 55`
* *Architecture:* File & Network I/O `io: 21`, Public / Exported Surface `api: 18`, Imports & Includes `import: 7`
* *Defense:* Locks & Synchronization `sync_locks: 14`, Immutability (const/readonly/final) `immutability_locks: 44`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ab_macro.asm, above.asm, devsym.asm, emm.asm, loadall.asm, mi.asm, syscall.asm
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `v4.0/src/CMD/FDISK/PROFILE.C` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.545)
- **Top Global Matches:** file_cluster_2: 2.545, file_cluster_17: 4.666, file_cluster_15: 5.648
- **Magnitude:** 1565.09 | **LOC:** 802 | **CtrlFlow:** 8.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.662; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (78.2%), Complexity Load (formerly Cognitive Load) (58.8%), Connectivity (formerly Api Exposure) (30.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 106 instances
* *State Mutation (weighted view):* 378
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 166`, Commented-Out Code `dead_code: 3`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` ctype.h, doscall.h, fdiskc.msg, profile.h, subtype.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `v4.0/src/CMD/REPLACE/REPLACE.C` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.587)
- **Top Global Matches:** file_cluster_4: 9.587, file_cluster_6: 11.625, file_cluster_12: 12.875
- **Magnitude:** 1529.18 | **LOC:** 2048 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.662; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Many-Argument Workhorses)** (Impact: 240.3)
    * *Intent:* /* dexit load_msg */ /* dfree parser_prep */ /* display_exit putbyte */ /* display_msg putdword */ /...
  * `display_msg` **(Many-Argument Workhorses)** (Impact: 97.5)
    * *Intent:* /* outline (string for replacement parm) */ /* */ /* OUTPUT: none */ /* */ /* NORMAL EXIT: The corre...
  * `docopy` **(Many-Argument Workhorses)** (Impact: 89.6)
    * *Intent:* /*ÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄ*/
  * `dodir` **(Many-Argument Workhorses)** (Impact: 38.3)
    * *Intent:* /*ÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄ*/
  * `doadd` **(Many-Argument Workhorses)** (Impact: 23.8)
    * *Intent:* /*ÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄÄ*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 192 instances
* *State Mutation (weighted view):* 816
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 243`, Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 73`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 432`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` comsub.h, dos.h, replacep.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `v4.0/src/CMD/ATTRIB/ATTRIB.C` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.46)
- **Top Global Matches:** file_cluster_6: 8.46, file_cluster_4: 12.933, file_cluster_8: 15.627
- **Magnitude:** 1486.9 | **LOC:** 2686 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.662; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Parse_it` **(Many-Argument Workhorses)** (Impact: 86.2)
    * *Intent:* /* Output: various control variables are set */ /* */ /* Normal exit: status = NOERROR */ /* */ /* E...
  * `Extended_attrib` **(Many-Argument Workhorses)** (Impact: 56.9)
    * *Intent:* /* Output: none */ /* */ /* Normal exit: */ /* */ /* Error exit: None */ /* */ /* Internal Reference...
  * `Print_ext_attrib` **(Many-Argument Workhorses)** (Impact: 52.3)
    * *Intent:* /* Output: none */ /* */ /* Normal exit: target = source */ /* */ /* Error exit: None */ /* */ /* In...
  * `Do_dir` **(Many-Argument Workhorses)** (Impact: 31.5)
    * *Intent:* /* Output: none */ /* */ /* Normal exit: */ /* */ /* Error exit: None */ /* */ /* Internal Reference...
  * `Special_attrib` **(Many-Argument Workhorses)** (Impact: 22.9)
    * *Intent:* /* Output: none */ /* */ /* Normal exit: */ /* */ /* Error exit: None */ /* */ /* Internal Reference...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 271 instances
* *State Mutation (weighted view):* 1015
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 210`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 61`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 473`, Commented-Out Code `dead_code: 13`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 7`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` attrib.h, dos.h, io.h, msgret.h, parse.h, stdio.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `v4.0/src/DEV/PRINTER/CPSPM10.ASM` (ASSEMBLY | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.489)
- **Top Global Matches:** file_cluster_15: 5.489, file_cluster_11: 6.907, file_cluster_16: 8.052
- **Magnitude:** 1470.4 | **LOC:** 3852 | **CtrlFlow:** 7.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.803; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.0%), Debt Markers (formerly Tech Debt) (94.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DST_SLTLP` **(Many-Argument Workhorses)** (Impact: 13.0)
  * `DST_BUFNXT` **(Many-Argument Workhorses)** (Impact: 10.2)
    * *Intent:* ;; ;; ;; **** NEXT IN LOOP ****
  * `DST_BUFLP` **(Many-Argument Workhorses)** (Impact: 9.6)
    * *Intent:* ;;
  * `SET_DID` **(Many-Argument Workhorses)** (Impact: 9.4)
    * *Intent:* ;;
  * `COMMON_INTR` **(Type Conversions)** (Impact: 9.1)
    * *Intent:* ;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;; ; ; Common interrupt entry : ; at entry, BUFn (CS:BX) of ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 136 instances
* *State Mutation (weighted view):* 440
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 180`, Structural Keywords (return/def/void/export) `structural_boundaries: 1365`, Calls & Signatures With Arguments `args: 1445`, Function Declarations `func_start: 348`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 168`, Commented-Out Code `dead_code: 4`, Unreferenced Definitions `unreferenced_by_name: 136`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.803
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000962
  * `Imports (Out-Degree: 1):` CPSPEQU.INC
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `v4.0/src/CMD/FDISK/SPACE.C` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.355)
- **Top Global Matches:** file_cluster_2: 3.355, file_cluster_17: 5.193, file_cluster_15: 5.994
- **Magnitude:** 1431.43 | **LOC:** 440 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.662; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.1%), Complexity Load (formerly Cognitive Load) (64.1%), Dead Code Surface (formerly Dead Code) (17.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 252
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 130`, Commented-Out Code `dead_code: 5`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` dos.h, extern.h, fdisk.h, subtype.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `v4.0/src/DEV/RAMDRIVE/RAMDRIVE.ASM` (ASSEMBLY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.19)
- **Top Global Matches:** file_cluster_15: 7.19, file_cluster_12: 8.331, file_cluster_11: 8.38
- **Magnitude:** 1219.02 | **LOC:** 6218 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 0.88; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (75.5%), Guard Balance (formerly Safety Score) (52.9%), Mutation Surface (formerly State Flux) (28.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `FIRST_ARG` **(Compute Cores)** (Impact: 23.8)
  * `CHECK_DOS_VOL` **(Many-Argument Workhorses)** (Impact: 18.0)
    * *Intent:* ; EXIT: ; CARRY SET - error, message already printed ; CARRY CLEAR ; INIT_DRIVE set ; SECTOR_BUFFER ...
  * `GET_AVAIL` **(Compute Cores)** (Impact: 16.8)
    * *Intent:* ; ; Allocate drive memory ;
  * `CHECK_SYS` **(Compute Cores)** (Impact: 15.1)
  * `FATSUB` **(Compute Cores)** (Impact: 11.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 229`, Structural Keywords (return/def/void/export) `structural_boundaries: 1434`, Calls & Signatures With Arguments `args: 1378`, Function Declarations `func_start: 308`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 50`, Commented-Out Code `dead_code: 76`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 11`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 45`
* *Architecture:* File & Network I/O `io: 17`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.88
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.005349
  * `Imports (Out-Degree: 0):` ab_macro.inc, above.inc, devsym.inc, dirent.inc, emm.inc, loadall.inc, mi.inc, syscall.inc
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `v4.0/src/CMD/FDISK/DISKOUT.C` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.655)
- **Top Global Matches:** file_cluster_2: 3.655, file_cluster_17: 5.261, file_cluster_15: 6.007
- **Magnitude:** 1185.8 | **LOC:** 355 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.662; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.4%), Complexity Load (formerly Cognitive Load) (62.1%), Connectivity (formerly Api Exposure) (4.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 184
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 102`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` dos.h, extern.h, fdisk.h, subtype.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `v4.0/src/CMD/FDISK/VDISPLAY.C` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.702)
- **Top Global Matches:** file_cluster_2: 4.702, file_cluster_17: 5.902, file_cluster_15: 6.673
- **Magnitude:** 1153.21 | **LOC:** 180 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.662; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (75.6%), Complexity Load (formerly Cognitive Load) (70.0%), Connectivity (formerly Api Exposure) (2.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` dos.h, extern.h, fdisk.h, fdiskmsg.h, memory.h, stdio.h, string.h, subtype.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `v4.0/src/CMD/FDISK/PARTINFO.C` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.243)
- **Top Global Matches:** file_cluster_2: 3.243, file_cluster_17: 4.617, file_cluster_15: 5.36
- **Magnitude:** 1139.66 | **LOC:** 262 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.662; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.7%), Complexity Load (formerly Cognitive Load) (65.9%), Connectivity (formerly Api Exposure) (8.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 74
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 28`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` dos.h, extern.h, fdisk.h, subtype.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `v4.0/src/CMD/FDISK/CONVERT.C` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.797)
- **Top Global Matches:** file_cluster_2: 4.797, file_cluster_17: 5.117, file_cluster_15: 6.326
- **Magnitude:** 1129.65 | **LOC:** 479 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.662; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (78.8%), Complexity Load (formerly Cognitive Load) (63.8%), Connectivity (formerly Api Exposure) (7.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 130
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 62`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` ctype.h, dos.h, extern.h, fdisk.h, string.h, subtype.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `v4.0/src/INC/PCINPUT.INC` (ASSEMBLY | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.133)
- **Top Global Matches:** file_cluster_15: 5.133, file_cluster_11: 6.726, file_cluster_16: 7.867
- **Magnitude:** 1087.04 | **LOC:** 3795 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (76.8%), Guard Balance (formerly Safety Score) (54.4%), Debt Markers (formerly Tech Debt) (18.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LF160` **(Compute Cores)** (Impact: 12.2)
    * *Intent:* ; buffer ; ; Completed updating LVB, adjust pointers
  * `LS160` **(Compute Cores)** (Impact: 12.2)
    * *Intent:* ; buffer ;=W ; ;=W ; Completed updating LVB, adjust pointers ;=W
  * `LF130` **(Compute Cores)** (Impact: 11.1)
    * *Intent:* ; ; Byte is a single byte character
  * `LS130` **(Compute Cores)** (Impact: 11.1)
    * *Intent:* ; ;=W ; Byte is a single byte character ;=W
  * `LF80` **(Compute Cores)** (Impact: 11.0)
    * *Intent:* ; ; Double byte character fits on current row
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 163
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 210`, Structural Keywords (return/def/void/export) `structural_boundaries: 1327`, Calls & Signatures With Arguments `args: 1529`, Function Declarations `func_start: 217`
* *Risk/State:* State Mutation `state_mutation: 79`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 5`
* *Defense:* Locks & Synchronization `sync_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `v4.0/src/INC/SHELLRD.INC` (ASSEMBLY | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.27)
- **Top Global Matches:** file_cluster_15: 5.27, file_cluster_11: 6.773, file_cluster_16: 7.994
- **Magnitude:** 1062.52 | **LOC:** 5112 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.1%), Mutation Surface (formerly State Flux) (32.3%), Debt Markers (formerly Tech Debt) (29.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BEXIT` **(Many-Argument Workhorses)** (Impact: 38.0)
    * *Intent:* ;
  * `GIEXIT` **(Many-Argument Workhorses)** (Impact: 15.6)
    * *Intent:* ;if in text mode deactivate box ; option ;
  * `PH10` **(Compute Cores)** (Impact: 13.5)
    * *Intent:* ; ; display mouse pointer ;
  * `CR_EXIT` **(Many-Argument Workhorses)** (Impact: 10.2)
    * *Intent:* ;
  * `EP370` **(Compute Cores)** (Impact: 9.8)
    * *Intent:* ;
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 229`, Structural Keywords (return/def/void/export) `structural_boundaries: 1869`, Calls & Signatures With Arguments `args: 1331`, Function Declarations `func_start: 254`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 52`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 43`
* *Architecture:* File & Network I/O `io: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `v4.0/src/CMD/FORMAT/FORMAT.ASM` (ASSEMBLY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.248)
- **Top Global Matches:** file_cluster_15: 7.248, file_cluster_11: 8.314, file_cluster_16: 9.176
- **Magnitude:** 928.14 | **LOC:** 4509 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **15**; blast radius 5.282; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.3%), Debt Markers (formerly Tech Debt) (25.6%), Mutation Surface (formerly State Flux) (18.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Scan_Disk_Table_Exit` **(Many-Argument Workhorses)** (Impact: 108.8)
  * `Ctrl_Break_Write` **(Many-Argument Workhorses)** (Impact: 36.3)
    * *Intent:* ;========================================================================= ; Ctrl_Break_Write : This...
  * `Write_Exit` **(Many-Argument Workhorses)** (Impact: 27.4)
  * `Keep_Going` **(Many-Argument Workhorses)** (Impact: 19.2)
  * `BAD100` **(Many-Argument Workhorses)** (Impact: 16.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 1560`, Calls & Signatures With Arguments `args: 1217`, Function Declarations `func_start: 136`
* *Risk/State:* State Mutation `state_mutation: 34`, Commented-Out Code `dead_code: 6`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 174`, Imports & Includes `import: 15`
* *Defense:* Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.282
  * `Betweenness (structural):` 0.000379 | `Closeness (structural):` 0.009406
  * `Imports (Out-Degree: 15):` BPB.INC, CPMFCB.INC, CURDIR.INC, DIRENT.INC, DOSMAC.INC, DPB.INC, ERROR.INC, FOREQU.INC...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `v4.0/src/CMD/APPEND/APPEND.ASM` (ASSEMBLY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.429)
- **Top Global Matches:** file_cluster_15: 6.429, file_cluster_11: 7.532, file_cluster_16: 8.662
- **Magnitude:** 887.8 | **LOC:** 3462 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.732; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (60.5%), Guard Balance (formerly Safety Score) (52.6%), Dead Code Surface (formerly Dead Code) (38.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `no_dbcs2` **(Compute Cores)** (Impact: 12.2)
    * *Intent:* ; we go back through ;AN006;
  * `found_it_remote` **(Many-Argument Workhorses)** (Impact: 11.9)
  * `abort_exit` **(Type Conversions)** (Impact: 11.1)
  * `got_the_end` **(Type Conversions)** (Impact: 10.6)
  * `ccn_20` **(State Mutators)** (Impact: 10.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 98
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 160`, Structural Keywords (return/def/void/export) `structural_boundaries: 1089`, Calls & Signatures With Arguments `args: 811`, Function Declarations `func_start: 238`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 38`, Commented-Out Code `dead_code: 83`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 36`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 7`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 76`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.732
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000962
  * `Imports (Out-Degree: 0):` appendp.inc, msgdcl.inc, parse.asm, pdb.inc, sysmac.lib, sysmsg.inc, versiona.inc
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `v4.0/src/MEMM/MEMM/RRTRAP.ASM` (ASSEMBLY) | Magnitude: 19.78 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 119), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Calls & Signatures With Arguments (args: 41), Pointers & Addressing (pointers: 33)
- `v4.0/src/SELECT/ROUTINE2.ASM` (ASSEMBLY) | Magnitude: 121.06 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 381), Space Indentation (indent_spaces: 329), Calls & Signatures With Arguments (args: 280), Pointers & Addressing (pointers: 34)
- `v4.0/src/BIOS/MSSTACK.INC` (ASSEMBLY) | Magnitude: 35.02 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 122), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Calls & Signatures With Arguments (args: 35), Branches & Conditionals (branch: 11)
- `v4.0/src/SELECT/PRN_DEF.ASM` (ASSEMBLY) | Magnitude: 139.72 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 463), Space Indentation (indent_spaces: 425), Calls & Signatures With Arguments (args: 325), Global State (globals: 46)
- `v4.0/src/MEMM/MEMM/ROM_SRCH.ASM` (ASSEMBLY) | Magnitude: 46.04 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 107), Structural Keywords (return/def/void/export) (structural_boundaries: 74), Calls & Signatures With Arguments (args: 64), Bitwise Operations (bitwise_ops: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `v4.0/src/CMD/GRAPHICS/GRPARMS.ASM` (ASSEMBLY) | Magnitude: 36.52 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 192), Structural Keywords (return/def/void/export) (structural_boundaries: 128), Calls & Signatures With Arguments (args: 114), Space Indentation (indent_spaces: 39)
- `v4.0/src/MEMM/MEMM/SHIPHI.ASM` (ASSEMBLY) | Magnitude: 28.1 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Calls & Signatures With Arguments (args: 53), Function Declarations (func_start: 7)
- `v4.0/src/MAPPER/KBDSSTAT.ASM` (ASSEMBLY) | Magnitude: 29.38 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Calls & Signatures With Arguments (args: 23), Bitwise Operations (bitwise_ops: 12)
- `v4.0/src/MEMM/MEMM/VMTRAP.ASM` (ASSEMBLY) | Magnitude: 99.5 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 252), Structural Keywords (return/def/void/export) (structural_boundaries: 154), Calls & Signatures With Arguments (args: 41), Public / Exported Surface (api: 36)
- `v4.0/src/CMD/GRAPHICS/GRLOAD2.ASM` (ASSEMBLY) | Magnitude: 38.16 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 231), Calls & Signatures With Arguments (args: 216), Space Indentation (indent_spaces: 194), Bitwise Operations (bitwise_ops: 61)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `v4.0/src/DEV/PRINTER/PARSER.ASM` (ASSEMBLY) | Magnitude: 35.22 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 162), Calls & Signatures With Arguments (args: 117), Tab Indentation (indent_tabs: 46), State Mutation (state_mutation: 13)
- `v4.0/src/INC/DIRENT.INC` (ASSEMBLY) | Magnitude: 15.48 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Global State (globals: 11), Immutability (const/readonly/final) (immutability_locks: 10), Class / Struct Declarations (class_start: 1)
- `v2.0/source/COMSW.ASM` (ASSEMBLY) | Magnitude: 14.68 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 8), Bitwise Operations (bitwise_ops: 1)
- `v4.0/src/DEV/COUNTRY/MKCNTRY.INC` (ASSEMBLY) | Magnitude: 17.28 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 64), Space Indentation (indent_spaces: 34), Global State (globals: 6), Class / Struct Declarations (class_start: 4)
- `v4.0/src/DEV/RAMDRIVE/EMM.INC` (ASSEMBLY) | Magnitude: 15.5 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 10), Global State (globals: 9), Class / Struct Declarations (class_start: 2), Tab Indentation (indent_tabs: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `v4.0/src/INC/CURDIR.INC` (ASSEMBLY) | Magnitude: 15.44 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Global State (globals: 9), Immutability (const/readonly/final) (immutability_locks: 9), Class / Struct Declarations (class_start: 1), Explicit Casts & Conversions (explicit_casts: 1)
- `v4.0/src/INC/VECTOR.INC` (ASSEMBLY) | Magnitude: 15.88 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 37), Tab Indentation (indent_tabs: 5), Bitwise Operations (bitwise_ops: 1)
- `v4.0/src/INC/SMIFSSYM.INC` (ASSEMBLY) | Magnitude: 15.66 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 14), Global State (globals: 10), Space Indentation (indent_spaces: 7), Class / Struct Declarations (class_start: 2)
- `v4.0/src/SELECT/ASM2C.ASM` (ASSEMBLY) | Magnitude: 20.9 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Global State (globals: 23), Calls & Signatures With Arguments (args: 20)
- `v4.0/src/CMD/EXE2BIN/E2BPARSE.INC` (ASSEMBLY) | Magnitude: 16.94 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 43), Global State (globals: 20), Space Indentation (indent_spaces: 20), Class / Struct Declarations (class_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `v4.0/src/CMD/BACKUP/BACKUP.C` (C) | Magnitude: 2183.78 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 968), State Mutation (state_mutation: 525), Branches & Conditionals (branch: 408), Variable Declarations (core_var_decl: 340)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `v4.0/src/CMD/EDLIN/EDLCMD2.ASM` -> **Severity: 0.016** (Bridge: 0.0002 * Flux: 84.8122%)
- `v4.0/src/BIOS/SYSINIT2.ASM` -> **Severity: 0.01** (Bridge: 0.0002 * Flux: 54.0207%)
- `v4.0/src/CMD/FORMAT/FORMAT.ASM` -> **Severity: 0.007** (Bridge: 0.0004 * Flux: 18.596%)
- `v4.0/src/BIOS/SYSINIT1.ASM` -> **Severity: 0.006** (Bridge: 0.0002 * Flux: 41.877%)
- `v2.0/source/RECOVER.ASM` -> **Severity: 0.004** (Bridge: 0.0 * Flux: 88.1507%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `v4.0/src/INC/STRUC.INC` -> **Severity: 2.397** (Embedded: 0.0478 * Error Risk: 50.1484%)
- `v4.0/src/INC/MSGSERV.ASM` -> **Severity: 1.254** (Embedded: 0.0228 * Error Risk: 54.9086%)
- `v1.25/source/ASM.ASM` -> **Severity: 0.871** (Embedded: 0.0157 * Error Risk: 55.4672%)
- `v4.0/src/CMD/RESTORE/RTT3.C` -> **Severity: 0.861** (Embedded: 0.0115 * Error Risk: 74.6607%)
- `v4.0/src/DEV/SMARTDRV/FLUSH13.C` -> **Severity: 0.51** (Embedded: 0.0068 * Error Risk: 74.5618%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `v1.25/source/ASM.ASM` -> **Severity: 859.1** (Blast Radius: 8.591 * Doc Risk: 100.0%)
- `v4.0/src/CMD/RESTORE/RTT3.C` -> **Severity: 674.8** (Blast Radius: 6.748 * Doc Risk: 100.0%)
- `v4.0/src/CMD/FORMAT/FORMAT.ASM` -> **Severity: 528.2** (Blast Radius: 5.282 * Doc Risk: 100.0%)
- `v4.0/src/CMD/EDLIN/EDLCMD2.ASM` -> **Severity: 354.1** (Blast Radius: 3.541 * Doc Risk: 100.0%)
- `v4.0/src/SELECT/MACROS8.INC` -> **Severity: 340.8** (Blast Radius: 3.408 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 6677 call pairs -- scoped 32.2%, unique 6.3%, ambiguous 2.7%, external 58.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| assembly | 5595 | 31.8% | 5.5% | 3.1% | 59.6% |
| c | 1055 | 35.4% | 10.8% | 0.9% | 52.9% |
| livecode | 27 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 480 source files by call graph, 0 headers by include count, 523 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `v4.0/src/CMD/RESTORE/RTT3.C` | 12 | 25 | 36 |
| `v4.0/src/CMD/EDLIN/EDLCMD2.ASM` | 8 | 50 | 4 |
| `v4.0/src/CMD/FORMAT/FORMAT.ASM` | 8 | 30 | 3 |
| `v1.25/source/MSDOS.ASM` | 7 (+4 possible) | 17 | 42 |
| `v2.0/source/RECOVER.ASM` | 6 (+1 possible) | 17 | 9 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| fdiskc.msg | 1 | 1 | 0 |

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
