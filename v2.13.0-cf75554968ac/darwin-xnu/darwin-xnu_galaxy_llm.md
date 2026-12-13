# ARCHITECTURAL_BRIEF: darwin-xnu
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/apple/darwin-xnu.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 4058 analyzed artifact(s), 1220344 LOC.
- **Load-bearing artifact:** `libsyscall/wrappers/_libc_funcptr.c` -- 588 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `iokit/Tests/Tests.cpp` -- pulls in 144 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `osfmk/vm/vm_map.c` at magnitude 17374.62 (structural weight, not risk).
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
| Total Artifacts | 4535 |
| Analyzed Artifacts (Scanned) | 4058 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 477 |
| Total LOC | 1220344 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 89.5% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4688 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0928 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 33.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 149 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 2768 | 1011950 | 68.2% |
| CPP | 335 | 106684 | 8.3% |
| PLAINTEXT | 262 | 0 | 6.5% |
| HTML | 254 | 19230 | 6.3% |
| MAKEFILE | 153 | 6981 | 3.8% |
| ASSEMBLY | 101 | 15038 | 2.5% |
| PYTHON | 65 | 24262 | 1.6% |
| XML | 45 | 0 | 1.1% |
| OBJECTIVE-C | 25 | 30249 | 0.6% |
| SHELL | 21 | 2615 | 0.5% |
| MARKDOWN | 14 | 0 | 0.3% |
| LUA | 7 | 950 | 0.2% |
| PERL | 3 | 559 | 0.1% |
| YACC | 2 | 340 | 0.0% |
| SWIFT | 1 | 1092 | 0.0% |
| BMS | 1 | 16 | 0.0% |
| REXX | 1 | 378 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 1 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 4057 |
| cp1252 | cp1252-fallback | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 36%, Data / Markup / Trivial 21%, Large Core Modules (3) 15%, Many-Argument Workhorses Files 7%, Encapsulated Accessors Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 3782 | 93.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 276 | 6.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 477*

**Composition by Extension & Reason:**
- `.defs`: 84x Excluded (Unsupported Extension: '.defs')
- `.2`: 73x Excluded: Neighborhood Micro-Mass Limit Exceeded, 1x Excluded (Machine-Generated Source Code Signature: 254 LOC)
- `no_extension`: 35x Excluded (Binary Format Detected), 13x Excluded (Unsupported Extension: '.entitlements'), 9x Unsupported Format (.undeterminable)
- `.exports`: 41x Excluded (Unsupported Extension: '.exports')
- `.gz`: 34x Excluded (Explicitly Denied Extension: '.gz')
- `.h`: 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 7x Excluded: Neighborhood Micro-Mass Limit Exceeded, 1x Excluded (Machine-Generated Source Code Signature: 58 LOC)
- `.d`: 18x Unsupported Format (.d)
- `.arm64`: 17x Excluded (Unsupported Extension: '.arm64')
- `.x86_64`: 17x Excluded (Unsupported Extension: '.x86_64')
- `.iig`: 14x Excluded (Unsupported Extension: '.iig')
- `.c`: 11x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 547 LOC)
- `.png`: 12x Excluded (Explicitly Denied Extension: '.png')
- `.template`: 9x Excluded (Unsupported Extension: '.template')
- `.pbxproj`: 5x Excluded (Unsupported Extension: '.pbxproj'), 2x Unsupported Format (.pbxproj)
- `.sub`: 7x Excluded (Unsupported Extension: '.sub')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.6 | 18.6 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 98.7 | 31.1 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 16.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 17.1 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 19.8 | 5.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 28.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 64.6 | 0.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 43.7 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 31326 | 1330 | 13 | `EXTERNAL_HEADERS/AvailabilityInternal.h` |
| cleanup | 1370 | 393 | 0 | `libkern/c++/OSKext.cpp` |
| guards | 41185 | 1905 | 27 | `osfmk/arm/pmap.c` |
| danger | 10989 | 1027 | 6 | `tests/kqueue_file_tests.c` |
| concurrency | 1995 | 259 | 0 | `osfmk/tests/kernel_tests.c` |
| connectivity | 44238 | 2607 | 28 | `bsd/nfs/nfs.h` |
| io | 3512 | 480 | 1 | `osfmk/man/index.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 2476 | 348 | 0 | `bsd/kern/uipc_socket.c` |
| time | 96 | 39 | 0 | `tools/tests/MPMMTest/KQMPMMtest.c` |
| serialization | 22 | 8 | 0 | `tools/lldbmacros/kcdata.py` |
| regex | 259 | 62 | 0 | `libsyscall/xcodescripts/create-syscalls.pl` |
| events | 818 | 199 | 0 | `iokit/Kernel/IOService.cpp` |
| tests | 910 | 84 | 0 | `libkdd/tests/Tests.swift` |
| docs | 6929 | 287 | 0 | `bsd/net/kpi_interface.h` |
| debt | 7077 | 942 | 3 | `bsd/net/net_stubs.c` |
| mutation | 305120 | 2322 | 169 | `EXTERNAL_HEADERS/AvailabilityInternal.h` |
| dead_code | 12680 | 1323 | 8 | `bsd/vfs/kpi_vfs.c` |
| credential | 2 | 2 | 0 | `tests/poll_select_kevent_paired_fds.c` |
| threat | 22 | 4 | 0 | `EXTERNAL_HEADERS/corecrypto/ccdigest.h` |
| ml_ai | 1196 | 174 | 0 | `bsd/netinet/in_pcb.c` |
| ui | 4795 | 254 | 0 | `osfmk/man/mach_msg_header.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `osfmk/man/index.html` (Hits: 424)
- `tools/trace/parse_ipc_trace.py` (Hits: 72)
- `tests/Makefile` (Hits: 69)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **_libc_funcptr.c** (`libsyscall/wrappers/_libc_funcptr.c`) — 588 inbound connections
2. **debug.c** (`osfmk/kern/debug.c`) — 483 inbound connections
3. **param.h** (`bsd/sys/param.h`) — 404 inbound connections
4. **cdefs.h** (`bsd/sys/cdefs.h`) — 360 inbound connections
5. **loader.h** (`EXTERNAL_HEADERS/mach-o/loader.h`) — 359 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **Tests.cpp** (`iokit/Tests/Tests.cpp`) — 144 outbound dependencies
2. **bsd_init.c** (`bsd/kern/bsd_init.c`) — 91 outbound dependencies
3. **kern_exec.c** (`bsd/kern/kern_exec.c`) — 89 outbound dependencies
4. **dlil.c** (`bsd/net/dlil.c`) — 83 outbound dependencies
5. **startup.c** (`osfmk/kern/startup.c`) — 70 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `tcp_input` **(Many-Argument Workhorses)** (@ `bsd/netinet/tcp_input.c`) -> Impact: **1442.2** | LOC: 3591
- `pf_test_rule` **(Many-Argument Workhorses)** (@ `bsd/net/pf.c`) -> Impact: **1382.8** | LOC: 1191
- `m_clalloc` **(Many-Argument Workhorses)** (@ `bsd/kern/uipc_mbuf.c`) -> Impact: **1248.7** | LOC: 2853
  * *Intent:* /* * Allocate some number of mbuf clusters and place on cluster freelist. */
- `dtrace_disx86` **(Many-Argument Workhorses)** (@ `bsd/dev/i386/dis_tables.c`) -> Impact: **1202.0** | LOC: 2458
  * *Intent:* /* * Dissassemble a single x86 or amd64 instruction. * * Mode determines the default operating mode (SIZE16, SIZE32 or SIZE64) * for interpreting inst...
- `vm_fault_internal` **(Many-Argument Workhorses)** (@ `osfmk/vm/vm_fault.c`) -> Impact: **1171.7** | LOC: 2121
- `vm_map_enter` **(Many-Argument Workhorses)** (@ `osfmk/vm/vm_map.c`) -> Impact: **1084.1** | LOC: 1178
- `necp_application_find_policy_match_internal` **(Many-Argument Workhorses)** (@ `bsd/net/necp.c`) -> Impact: **1013.9** | LOC: 837
- `sys_fcntl_nocancel` **(Many-Argument Workhorses)** (@ `bsd/kern/kern_descrip.c`) -> Impact: **988.9** | LOC: 2218
  * *Intent:* * VNOP_ALLOCATE:??? * [F_SETSIZE,F_RDADVISE] * EBADF * EINVAL * copyin:EFAULT * vnode_getwithref:??? * [F_RDAHEAD,F_NOCACHE] * EBADF * vnode_getwithre...
- `dtrace_dif_subr` **(Many-Argument Workhorses)** (@ `bsd/dev/dtrace/dtrace.c`) -> Impact: **948.8** | LOC: 1553
  * *Intent:* /* * Emulate the execution of DTrace ID subroutines invoked by the call opcode. * Notice that we don't bother validating the proper number of argument...
- `ip_output_list` **(Many-Argument Workhorses)** (@ `bsd/netinet/ip_output.c`) -> Impact: **930.6** | LOC: 1528
  * *Intent:* /* * IP output. The packet in mbuf chain m contains a skeletal IP * header (with len, off, ttl, proto, tos, src, dst). * The mbuf chain containing the...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `bsd/kern` | 113 | 123287.94 | 63.77% | 38.35% |
| `bsd/net` | 153 | 109103.32 | 27.87% | 17.88% |
| `osfmk/kern` | 203 | 68880.36 | 26.12% | 27.44% |
| `osfmk/vm` | 59 | 66120.82 | 32.49% | 18.04% |
| `bsd/netinet` | 96 | 64327.92 | 33.74% | 16.74% |
| `iokit/Kernel` | 73 | 62352.9 | 54.71% | 67.76% |
| `bsd/nfs` | 31 | 55478.1 | 42.66% | 11.1% |
| `bsd/vfs` | 28 | 54467.42 | 57.51% | 36.68% |
| `bsd/netinet6` | 66 | 46410.18 | 42.26% | 30.91% |
| `tests` | 268 | 27481.68 | 14.24% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `bsd/kern/subr_xxx.c` -> **100.0%** Exposure
- `bsd/net/net_stubs.c` -> **100.0%** Exposure
- `bsd/net/skywalk_stubs.c` -> **100.0%** Exposure
- `bsd/vfs/vfs_support.c` -> **100.0%** Exposure
- `libkern/os/object.c` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `libkdd/kcdata_core.m` -> **100.0%** Exposure
- `SETUP/config/main.c` -> **100.0%** Exposure
- `SETUP/config/mkheaders.c` -> **100.0%** Exposure
- `SETUP/config/mkioconf.c` -> **100.0%** Exposure
- `SETUP/config/mkmakefile.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `bsd/vfs/kpi_vfs.c` -> **195** Orphaned Functions | **0** Duplicates
- `iokit/Kernel/IOPMrootDomain.cpp` -> **185** Orphaned Functions | **2** Duplicates
- `iokit/Kernel/IOServicePM.cpp` -> **184** Orphaned Functions | **0** Duplicates
- `iokit/Kernel/IOService.cpp` -> **166** Orphaned Functions | **2** Duplicates
- `iokit/Kernel/IOUserClient.cpp` -> **151** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `3` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `25790` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `osfmk/vm/vm_map.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.963)
- **Top Global Matches:** file_cluster_6: 7.963, file_cluster_8: 9.641, file_cluster_4: 15.755
- **Magnitude:** 17374.62 | **LOC:** 21972 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **72** in-repo importer(s); it depends on **43**; blast radius 0.448; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `vm_map_enter` **(Many-Argument Workhorses)** (Impact: 1084.1)
  * `vm_map_lookup_locked` **(Many-Argument Workhorses)** (Impact: 553.4)
    * *Intent:* * If contended != NULL, *contended will be set to * true iff the thread had to spin or block to acqu...
  * `vm_map_enter_mem_object_helper` **(Many-Argument Workhorses)** (Impact: 542.6)
  * `vm_map_remap_extract` **(Many-Argument Workhorses)** (Impact: 428.1)
    * *Intent:* /* * Routine: vm_map_remap_extract * * Description: This routine returns a vm_entry list from a map....
  * `vm_map_enter_fourk` **(Many-Argument Workhorses)** (Impact: 413.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2298 instances
* *State Mutation (weighted view):* 7529
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2118`, Structural Keywords (return/def/void/export) `structural_boundaries: 827`, Calls & Signatures With Arguments `args: 455`, Function Declarations `func_start: 196`, Class / Struct Declarations `class_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 2933`, Commented-Out Code `dead_code: 26`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 31`, Unreferenced Definitions `unreferenced_by_name: 78`
* *Architecture:* Public / Exported Surface `api: 183`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 365`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.448
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 90):` ipc_port.h, assert.h, backtrace.h, counter.h, exc_guard.h, kalloc.h, misc_protos.h, sched_prim.h...
  * `Imported By (In-Degree: 72):` (Excluded from Brief to save tokens)

### `bsd/dev/dtrace/dtrace.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.398)
- **Top Global Matches:** file_cluster_6: 6.398, file_cluster_4: 9.557, file_cluster_8: 16.419
- **Magnitude:** 16228.3 | **LOC:** 19416 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **33**; blast radius 0.152; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.7%)
- **Documentation Coverage:** 99.4962% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dtrace_dif_subr` **(Many-Argument Workhorses)** (Impact: 948.8)
    * *Intent:* /* * Emulate the execution of DTrace ID subroutines invoked by the call opcode. * Notice that we don...
  * `dtrace_difo_validate` **(Many-Argument Workhorses)** (Impact: 527.9)
    * *Intent:* /* * Validate a DTrace DIF object by checking the IR instructions. The following * rules are current...
  * `dtrace_ioctl` **(Many-Argument Workhorses)** (Impact: 491.8)
    * *Intent:* /*ARGSUSED*/
  * `dtrace_dif_emulate` **(Many-Argument Workhorses)** (Impact: 418.7)
    * *Intent:* /* * Emulate the execution of DTrace IR instructions specified by the given * DIF object. This funct...
  * `dtrace_probe` **(Many-Argument Workhorses)** (Impact: 396.3)
    * *Intent:* /* * If you're looking for the epicenter of DTrace, you just found it. This * is the function called...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2585 instances
* *State Mutation (weighted view):* 8139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2606`, Structural Keywords (return/def/void/export) `structural_boundaries: 1658`, Calls & Signatures With Arguments `args: 521`, Function Declarations `func_start: 264`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 104`, State Mutation `state_mutation: 2969`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 14`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 54`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 79`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.152
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 71):` IOPlatformExpert.h, dtrace_xoroshiro128_plus.h, ast.h, cpu_data.h, monotonic.h, sched_prim.h, task.h, zalloc.h...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `bsd/net/pf.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.005)
- **Top Global Matches:** file_cluster_8: 8.005, file_cluster_6: 10.645, file_cluster_4: 18.827
- **Magnitude:** 12561.84 | **LOC:** 10804 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **49**; blast radius 0.122; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pf_test_rule` **(Many-Argument Workhorses)** (Impact: 1382.8)
  * `pf_test_state_tcp` **(Many-Argument Workhorses)** (Impact: 486.2)
  * `pf_test_state_icmp` **(Many-Argument Workhorses)** (Impact: 469.9)
  * `pf_test6` **(Many-Argument Workhorses)** (Impact: 412.7)
  * `pf_test` **(Many-Argument Workhorses)** (Impact: 365.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1634 instances
* *State Mutation (weighted view):* 5125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1957`, Structural Keywords (return/def/void/export) `structural_boundaries: 1640`, Calls & Signatures With Arguments `args: 256`, Function Declarations `func_start: 120`, Class / Struct Declarations `class_start: 380`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 1857`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 11`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 88`, Imports & Includes `import: 49`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 88):` randomdev.h, md5.h, libkern.h, thread_act.h, endian.h, bpf.h, dlil.h, ethernet.h...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `bsd/net/necp.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.086)
- **Top Global Matches:** file_cluster_6: 6.086, file_cluster_4: 12.506, file_cluster_8: 12.843
- **Magnitude:** 11813.98 | **LOC:** 10831 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **45**; blast radius 0.124; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `necp_application_find_policy_match_internal` **(Many-Argument Workhorses)** (Impact: 1013.9)
  * `necp_socket_check_policy` **(Many-Argument Workhorses)** (Impact: 836.4)
  * `necp_socket_is_allowed_to_send_recv_internal` **(Many-Argument Workhorses)** (Impact: 367.6)
  * `necp_policy_apply` **(Many-Argument Workhorses)** (Impact: 345.8)
  * `necp_socket_find_policy_match_with_info_locked` **(Many-Argument Workhorses)** (Impact: 311.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1218 instances
* *State Mutation (weighted view):* 3853
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2124`, Structural Keywords (return/def/void/export) `structural_boundaries: 1892`, Calls & Signatures With Arguments `args: 438`, Function Declarations `func_start: 187`, Class / Struct Declarations `class_start: 234`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 1417`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Public / Exported Surface `api: 56`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Immutability (const/readonly/final) `immutability_locks: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.124
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 91):` IOBSD.h, cchmac.h, ccsha2.h, cs_blobs.h, rand.h, loader.h, flowhash.h, if.h...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `bsd/vfs/vfs_syscalls.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.538)
- **Top Global Matches:** file_cluster_6: 6.538, file_cluster_4: 8.268, file_cluster_16: 16.329
- **Magnitude:** 10373.8 | **LOC:** 13443 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **59** in-repo importer(s); it depends on **57**; blast radius 0.615; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mount_common` **(Many-Argument Workhorses)** (Impact: 574.1)
    * *Intent:* /* * common mount implementation (final stage of mounting) * * Arguments: * fstypename file system t...
  * `renameat_internal` **(Many-Argument Workhorses)** (Impact: 427.5)
    * *Intent:* /* * Rename files. Source and destination must either both be directories, * or both not be director...
  * `fsctl_internal` **(Many-Argument Workhorses)** (Impact: 231.4)
    * *Intent:* /* * Make a filesystem-specific control call: */ /* ARGSUSED */
  * `unlinkat_internal` **(Many-Argument Workhorses)** (Impact: 150.7)
    * *Intent:* /* * Delete a name from the filesystem. */ /* ARGSUSED */
  * `open1` **(Many-Argument Workhorses)** (Impact: 143.8)
    * *Intent:* * * Returns: 0 Success * EINVAL * EINTR * falloc:ENFILE * falloc:EMFILE * falloc:ENOMEM * vn_open_au...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1496 instances
* *State Mutation (weighted view):* 4764
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1532`, Structural Keywords (return/def/void/export) `structural_boundaries: 1179`, Calls & Signatures With Arguments `args: 406`, Function Declarations `func_start: 217`, Class / Struct Declarations `class_start: 255`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, State Mutation `state_mutation: 1772`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 47`, Unreferenced Definitions `unreferenced_by_name: 92`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 163`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 59`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Immutability (const/readonly/final) `immutability_locks: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.615
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 114):` IOBSD.h, audit_kevents.h, host.h, ipc_misc.h, kalloc.h, kern_types.h, task.h, OSAtomic.h...
  * `Imported By (In-Degree: 59):` (Excluded from Brief to save tokens)

### `libkern/c++/OSKext.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.139)
- **Top Global Matches:** file_cluster_6: 7.139, file_cluster_4: 9.812, file_cluster_8: 16.869
- **Magnitude:** 10250.06 | **LOC:** 15434 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **44**; blast radius 0.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `OSKext::load` **(Many-Argument Workhorses)** (Impact: 678.9)
    * *Intent:* /********************************************************************* *****************************...
  * `OSKext::jettisonLinkeditSegment` **(I/O & Config Routines)** (Impact: 424.4)
    * *Intent:* /********************************************************************* * The linkedit segment is use...
  * `OSKext::handleRequest` **(Many-Argument Workhorses)** (Impact: 396.4)
    * *Intent:* /********************************************************************* * XXX - this function is a bi...
  * `OSKext::copyInfo` **(Many-Argument Workhorses)** (Impact: 284.5)
  * `OSKext::mapKCFileSet` **(Many-Argument Workhorses)** (Impact: 180.0)
    * *Intent:* /********************************************************************* * Assumes sKextLock is held. ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1380 instances
* *State Mutation (weighted view):* 4374
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1695`, Structural Keywords (return/def/void/export) `structural_boundaries: 1172`, Calls & Signatures With Arguments `args: 752`, Function Declarations `func_start: 255`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 127`, State Mutation `state_mutation: 1614`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 46`, Unreferenced Definitions `unreferenced_by_name: 131`
* *Architecture:* Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Immutability (const/readonly/final) `immutability_locks: 157`, Resource Cleanup (close/free/dispose) `cleanup: 50`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.209
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 110):` IOBSD.h, IOCatalogue.h, IOLib.h, IOPlatformExpert.h, IORegistryEntry.h, IOService.h, IOStatisticsPrivate.h, IOUserServer.h...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `osfmk/arm/pmap.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.094)
- **Top Global Matches:** file_cluster_4: 7.094, file_cluster_12: 10.735, file_cluster_16: 11.62
- **Magnitude:** 9345.1 | **LOC:** 15781 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **78** in-repo importer(s); it depends on **53**; blast radius 0.537; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.3%)
- **Documentation Coverage:** 97.454% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pmap_enter_options_internal` **(Many-Argument Workhorses)** (Impact: 341.5)
  * `pmap_page_protect_options_with_flush_range` **(Many-Argument Workhorses)** (Impact: 254.1)
    * *Intent:* /* * Routine: pmap_page_protect_options * * Function: * Lower the permission for all mappings to a g...
  * `pmap_protect_options_internal` **(Many-Argument Workhorses)** (Impact: 155.1)
  * `arm_force_fast_fault_with_flush_range` **(Many-Argument Workhorses)** (Impact: 141.4)
  * `pmap_nest_internal` **(Many-Argument Workhorses)** (Impact: 122.0)
    * *Intent:* /* * kern_return_t pmap_nest(grand, subord, vstart, size) * * grand = the pmap that we will nest sub...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1270 instances
* *State Mutation (weighted view):* 4135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1378`, Structural Keywords (return/def/void/export) `structural_boundaries: 1334`, Calls & Signatures With Arguments `args: 775`, Function Declarations `func_start: 408`, Class / Struct Declarations `class_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 211`, State Mutation `state_mutation: 1595`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 82`
* *Architecture:* Public / Exported Surface `api: 326`, Imports & Includes `import: 53`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 144`, Documentation Blocks `doc: 23`, Test Assertions `test: 14`, Immutability (const/readonly/final) `immutability_locks: 287`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.537
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 87):` IOHibernatePrivate.h, caches_internal.h, cpu_capabilities.h, cpu_data.h, cpu_data_internal.h, cpu_number.h, machine_cpu.h, misc_protos.h...
  * `Imported By (In-Degree: 78):` (Excluded from Brief to save tokens)

### `bsd/nfs/nfs4_vnops.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.838)
- **Top Global Matches:** file_cluster_8: 5.838, file_cluster_6: 15.935, file_cluster_3: 21.044
- **Magnitude:** 9273.98 | **LOC:** 9101 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **43**; blast radius 0.105; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.1%), Guard Balance (formerly Safety Score) (75.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nfs4_named_attr_get` **(Many-Argument Workhorses)** (Impact: 581.8)
  * `nfs_advlock_setlock` **(Many-Argument Workhorses)** (Impact: 462.9)
    * *Intent:* /* * Acquire a file lock for the given range. * * Add the lock (request) to the lock queue. * Scan t...
  * `nfs4_open_rpc_internal` **(Many-Argument Workhorses)** (Impact: 358.5)
    * *Intent:* /* * common OPEN RPC code * * If create is set, ctx must be passed in. * Returns a node on success i...
  * `nfs_advlock_unlock` **(Many-Argument Workhorses)** (Impact: 205.5)
    * *Intent:* /* * Release all (same style) locks within the given range. */
  * `nfs4_readdir_rpc` **(Many-Argument Workhorses)** (Impact: 173.6)
    * *Intent:* /* * NFS V4 readdir RPC. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1320 instances
* *State Mutation (weighted view):* 4189
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1467`, Structural Keywords (return/def/void/export) `structural_boundaries: 714`, Calls & Signatures With Arguments `args: 173`, Function Declarations `func_start: 97`, Class / Struct Declarations `class_start: 294`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 1549`, Commented-Out Code `dead_code: 9`, FIXME / HACK Markers `fragile_debt: 22`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* Public / Exported Surface `api: 97`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Immutability (const/readonly/final) `immutability_locks: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.105
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 78):` clock.h, sched_prim.h, task.h, OSAtomic.h, fifo.h, specdev.h, if.h, in.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `osfmk/vm/vm_pageout.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.421)
- **Top Global Matches:** file_cluster_6: 5.421, file_cluster_4: 11.765, file_cluster_8: 13.034
- **Magnitude:** 8666.24 | **LOC:** 10937 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **31** in-repo importer(s); it depends on **43**; blast radius 0.187; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `upl_commit_range` **(Many-Argument Workhorses)** (Impact: 545.1)
  * `vm_object_iopl_request` **(Many-Argument Workhorses)** (Impact: 506.7)
  * `vm_object_upl_request` **(Many-Argument Workhorses)** (Impact: 494.2)
    * *Intent:* * the original object. If a page list structure * is not specified, this call is a no-op. * * Note: ...
  * `vm_map_create_upl` **(Many-Argument Workhorses)** (Impact: 250.9)
  * `upl_abort_range` **(Many-Argument Workhorses)** (Impact: 232.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1329 instances
* *State Mutation (weighted view):* 4311
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1272`, Structural Keywords (return/def/void/export) `structural_boundaries: 450`, Calls & Signatures With Arguments `args: 229`, Function Declarations `func_start: 123`, Class / Struct Declarations `class_start: 47`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 1653`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 57`
* *Architecture:* Public / Exported Surface `api: 147`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 188`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.187
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 85):` debug.h, counter.h, host_statistics.h, kalloc.h, kern_types.h, machine.h, misc_protos.h, policy_internal.h...
  * `Imported By (In-Degree: 31):` (Excluded from Brief to save tokens)

### `iokit/Kernel/IOPMrootDomain.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.837)
- **Top Global Matches:** file_cluster_6: 6.837, file_cluster_4: 8.839, file_cluster_12: 16.43
- **Magnitude:** 8608.62 | **LOC:** 12586 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **47**; blast radius 0.134; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.6%)
- **Documentation Coverage:** 99.6441% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `IOPMrootDomain::evaluatePolicy` **(Many-Argument Workhorses)** (Impact: 198.0)
    * *Intent:* //****************************************************************************** // evaluatePolicy /...
  * `IOPMrootDomain::evaluateSystemSleepPolicy` **(Many-Argument Workhorses)** (Impact: 175.8)
  * `IOPMrootDomain::powerChangeDone` **(Many-Argument Workhorses)** (Impact: 141.6)
    * *Intent:* //****************************************************************************** // powerChangeDone ...
  * `IOPMrootDomain::handleOurPowerChangeStart` **(Many-Argument Workhorses)** (Impact: 138.4)
  * `IOPMrootDomain::dispatchPowerEvent` **(Many-Argument Workhorses)** (Impact: 137.3)
    * *Intent:* //****************************************************************************** // dispatchPowerEve...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1151 instances
* *State Mutation (weighted view):* 3746
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1701`, Structural Keywords (return/def/void/export) `structural_boundaries: 799`, Calls & Signatures With Arguments `args: 527`, Function Declarations `func_start: 275`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 124`, State Mutation `state_mutation: 1444`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 185`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 47`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 1`, Test Assertions `test: 26`, Locks & Synchronization `sync_locks: 15`, Immutability (const/readonly/final) `immutability_locks: 222`, Resource Cleanup (close/free/dispose) `cleanup: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.134
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 109):` AssertMacros.h, IOCPU.h, IOCatalogue.h, IOCommandGate.h, IODeviceTreeSupport.h, IOHibernatePrivate.h, IOKitDebug.h, IOKitKeys.h...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `bsd/vfs/vfs_subr.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.486)
- **Top Global Matches:** file_cluster_6: 5.486, file_cluster_4: 10.123, file_cluster_8: 14.87
- **Magnitude:** 8573.84 | **LOC:** 11424 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **92** in-repo importer(s); it depends on **53**; blast radius 0.401; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `vnode_authattr` **(Many-Argument Workhorses)** (Impact: 304.3)
    * *Intent:* /* * Check that the attribute information in vap can be legally written by the * context. * * Call t...
  * `vn_authorize_renamex_with_paths` **(Many-Argument Workhorses)** (Impact: 226.3)
  * `vnode_authorize_callback_int` **(Many-Argument Workhorses)** (Impact: 176.0)
  * `vnode_create_internal` **(Many-Argument Workhorses)** (Impact: 155.3)
  * `vnode_authattr_new_internal` **(Many-Argument Workhorses)** (Impact: 144.0)
    * *Intent:* /* * Check that the attribute information in vattr can be legally applied to * a new file by the con...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1135 instances
* *State Mutation (weighted view):* 3579
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1444`, Structural Keywords (return/def/void/export) `structural_boundaries: 923`, Calls & Signatures With Arguments `args: 328`, Function Declarations `func_start: 229`, Class / Struct Declarations `class_start: 131`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 1309`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 43`, Unreferenced Definitions `unreferenced_by_name: 88`
* *Architecture:* Public / Exported Surface `api: 183`, Imports & Includes `import: 56`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 32`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.401
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 104):` video_console.h, panic_hooks.h, assert.h, clock.h, kalloc.h, sched_prim.h, thread.h, OSAtomic.h...
  * `Imported By (In-Degree: 92):` (Excluded from Brief to save tokens)

### `bsd/kern/uipc_mbuf.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.239)
- **Top Global Matches:** file_cluster_6: 7.239, file_cluster_4: 12.682, file_cluster_8: 13.928
- **Magnitude:** 8322.06 | **LOC:** 8920 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **95** in-repo importer(s); it depends on **32**; blast radius 0.332; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `m_clalloc` **(Many-Argument Workhorses)** (Impact: 1248.7)
    * *Intent:* /* * Allocate some number of mbuf clusters and place on cluster freelist. */
  * `m_allocpacket_internal` **(Many-Argument Workhorses)** (Impact: 248.8)
    * *Intent:* /* * Return list of mbuf linked by m_nextpkt. Try for numlist, and if * wantall is not set, return w...
  * `slab_free` **(Many-Argument Workhorses)** (Impact: 130.8)
    * *Intent:* /* * Place a slab of object(s) back into a class's slab list. */
  * `m_copyback0` **(Many-Argument Workhorses)** (Impact: 126.8)
  * `m_copym_with_hdrs` **(Many-Argument Workhorses)** (Impact: 100.0)
    * *Intent:* /* * Equivalent to m_copym except that all necessary mbuf hdrs are allocated * within this routine a...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1211 instances
* *State Mutation (weighted view):* 3820
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1056`, Structural Keywords (return/def/void/export) `structural_boundaries: 819`, Calls & Signatures With Arguments `args: 725`, Function Declarations `func_start: 153`, Class / Struct Declarations `class_start: 141`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 44`, State Mutation `state_mutation: 1398`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 44`
* *Architecture:* Public / Exported Surface `api: 101`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.332
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 66):` IOMapper.h, randomdev.h, backtrace.h, kern_types.h, percpu.h, queue.h, sched_prim.h, simple_lock.h...
  * `Imported By (In-Degree: 95):` (Excluded from Brief to save tokens)

### `bsd/netkey/key.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.643)
- **Top Global Matches:** file_cluster_8: 5.643, file_cluster_6: 14.387, file_cluster_3: 22.599
- **Magnitude:** 8012.02 | **LOC:** 10513 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **43**; blast radius 0.127; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.2%), Guard Balance (formerly Safety Score) (73.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `key_spdadd` **(Many-Argument Workhorses)** (Impact: 224.2)
    * *Intent:* * add a entry to SP database, when received * <base, address(SD), (lifetime(H),) policy> * from the ...
  * `key_cmpspidx_withmask` **(Many-Argument Workhorses)** (Impact: 131.5)
    * *Intent:* /* * compare two secindex structure with mask. * IN: * spidx0: source, it is often in SPD. * spidx1:...
  * `key_setsaval` **(Many-Argument Workhorses)** (Impact: 128.6)
    * *Intent:* /* * copy SA values from PF_KEY message except *SPI, SEQ, PID, STATE and TYPE*. * You must update th...
  * `key_parse` **(Many-Argument Workhorses)** (Impact: 124.0)
    * *Intent:* /* * parse sadb_msg buffer to process PFKEYv2, * and create a data to response if needed. * I think ...
  * `key_timehandler` **(I/O & Config Routines)** (Impact: 122.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1223 instances
* *State Mutation (weighted view):* 3852
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1426`, Structural Keywords (return/def/void/export) `structural_boundaries: 1929`, Calls & Signatures With Arguments `args: 280`, Function Declarations `func_start: 128`, Class / Struct Declarations `class_start: 401`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 43`, State Mutation `state_mutation: 1406`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 71`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 44`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 106`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.127
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 70):` locks.h, rand.h, endian.h, if.h, net_osdep.h, pfkeyv2.h, raw_cb.h, route.h...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `bsd/nfs/nfs_vnops.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 11.88)
- **Top Global Matches:** file_cluster_3: 11.88, file_cluster_8: 15.156, file_cluster_6: 27.323
- **Magnitude:** 7670.86 | **LOC:** 8840 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **43**; blast radius 0.104; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.9%), Complexity Load (formerly Cognitive Load) (77.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nfs_vnop_write` **(Many-Argument Workhorses)** (Impact: 220.6)
    * *Intent:* /* * NFS write call */
  * `nfs_close` **(Many-Argument Workhorses)** (Impact: 184.1)
    * *Intent:* /* * nfs_close(): common function that does all the heavy lifting of file closure * * Takes an open ...
  * `nfs_vnop_setattr` **(Compute Cores)** (Impact: 152.4)
    * *Intent:* /* * NFS setattr call. */
  * `nfs_vnop_pageout` **(Many-Argument Workhorses)** (Impact: 152.3)
    * *Intent:* /* * vnode OP for pageout using UPL * * No buffer I/O, just RPCs straight from the mapped pages. * F...
  * `nfs_dir_buf_cache_lookup` **(Many-Argument Workhorses)** (Impact: 148.3)
    * *Intent:* /* * Look up a name in a directory's buffers. * Note: should only be called with RDIRPLUS directory ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1253 instances
* *State Mutation (weighted view):* 3907
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1306`, Structural Keywords (return/def/void/export) `structural_boundaries: 657`, Calls & Signatures With Arguments `args: 148`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 243`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 250`, State Mutation `state_mutation: 1401`, Commented-Out Code `dead_code: 10`, FIXME / HACK Markers `fragile_debt: 24`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 107`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.104
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 71):` clock.h, sched_prim.h, task.h, OSAtomic.h, fifo.h, specdev.h, if.h, in.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `bsd/nfs/nfs_socket.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.256)
- **Top Global Matches:** file_cluster_8: 7.256, file_cluster_3: 18.242, file_cluster_6: 18.705
- **Magnitude:** 7176.96 | **LOC:** 7122 | **CtrlFlow:** 28.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **37**; blast radius 0.118; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.4%), Guard Balance (formerly Safety Score) (76.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nfs_connect` **(Many-Argument Workhorses)** (Impact: 445.3)
    * *Intent:* * * Search for a location to connect a socket to and initialize the connection. * * An NFS mount may...
  * `nfs_request_finish` **(Many-Argument Workhorses)** (Impact: 224.4)
    * *Intent:* /* * Finish up an NFS request by dequeueing it and * doing the initial NFS request reply processing....
  * `nfs_aux_request` **(Many-Argument Workhorses)** (Impact: 189.0)
  * `nfs_send` **(Many-Argument Workhorses)** (Impact: 178.0)
    * *Intent:* * - send the request * * If sent successfully, R_MUSTRESEND and R_RESENDERR are cleared. * rexmit co...
  * `nfs4_cb_handler` **(Many-Argument Workhorses)** (Impact: 167.3)
    * *Intent:* /* * Handle an NFS callback channel request. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1094 instances
* *State Mutation (weighted view):* 3358
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1203`, Structural Keywords (return/def/void/export) `structural_boundaries: 725`, Calls & Signatures With Arguments `args: 157`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 154`
* *Risk/State:* State Mutation `state_mutation: 1170`, FIXME / HACK Markers `fragile_debt: 13`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 112`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.118
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 75):` clock.h, task.h, thread.h, thread_call.h, OSAtomic.h, in.h, tcp.h, krpc.h...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `bsd/net/dlil.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.0)
- **Top Global Matches:** file_cluster_4: 6.0, file_cluster_6: 8.945, file_cluster_16: 12.851
- **Magnitude:** 7120.48 | **LOC:** 10702 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **70** in-repo importer(s); it depends on **83**; blast radius 0.257; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.3%), Guard Balance (formerly Safety Score) (69.2%)
- **Documentation Coverage:** 97.3214% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dlil_output` **(Many-Argument Workhorses)** (Impact: 313.1)
    * *Intent:* * Caller should have a lock on the protocol domain if the protocol * doesn't support finer grained l...
  * `dlil_input_packet_list_common` **(Many-Argument Workhorses)** (Impact: 181.2)
  * `ifnet_attach` **(Many-Argument Workhorses)** (Impact: 117.7)
  * `ifnet_enqueue_ifclassq` **(Many-Argument Workhorses)** (Impact: 108.4)
  * `dlil_rxpoll_input_thread_cont` **(Many-Argument Workhorses)** (Impact: 102.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 989 instances
* *State Mutation (weighted view):* 3202
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1079`, Structural Keywords (return/def/void/export) `structural_boundaries: 1431`, Calls & Signatures With Arguments `args: 486`, Function Declarations `func_start: 232`, Class / Struct Declarations `class_start: 240`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 1224`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 82`
* *Architecture:* Public / Exported Surface `api: 155`, Imports & Includes `import: 83`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 111`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.257
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 154):` randomdev.h, assert.h, locks.h, sched_prim.h, task.h, thread.h, zalloc.h, OSAtomic.h...
  * `Imported By (In-Degree: 70):` (Excluded from Brief to save tokens)

### `osfmk/vm/vm_resident.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.603)
- **Top Global Matches:** file_cluster_6: 5.603, file_cluster_4: 12.255, file_cluster_8: 12.571
- **Magnitude:** 7010.2 | **LOC:** 9854 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **52** in-repo importer(s); it depends on **42**; blast radius 0.337; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.6%), Complexity Load (formerly Cognitive Load) (70.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `vm_page_find_contiguous` **(Many-Argument Workhorses)** (Impact: 315.4)
  * `hibernate_page_list_setall` **(Many-Argument Workhorses)** (Impact: 248.2)
    * *Intent:* /* * Bits zero in the bitmaps => page needs to be saved. All pages default to be saved, * pages know...
  * `vm_page_insert_internal` **(Many-Argument Workhorses)** (Impact: 180.0)
  * `vm_page_free_list` **(Many-Argument Workhorses)** (Impact: 114.6)
    * *Intent:* /* * Free a list of pages. The list can be up to several hundred pages, * as blocked up by vm_pageou...
  * `vm_page_do_delayed_work` **(Many-Argument Workhorses)** (Impact: 99.4)
    * *Intent:* * collections of pages that don't require any work brokered by the * vm_page_queue_lock... to mitiga...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1148 instances
* *State Mutation (weighted view):* 3704
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1039`, Structural Keywords (return/def/void/export) `structural_boundaries: 419`, Calls & Signatures With Arguments `args: 295`, Function Declarations `func_start: 139`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 1408`, Commented-Out Code `dead_code: 13`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 53`
* *Architecture:* Public / Exported Surface `api: 133`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 291`, Test Assertions `test: 8`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.337
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 86):` IOHibernatePrivate.h, cpu_internal.h, debug.h, misc_protos.h, counter.h, host_statistics.h, kalloc.h, ledger.h...
  * `Imported By (In-Degree: 52):` (Excluded from Brief to save tokens)

### `bsd/kern/uipc_socket.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.885)
- **Top Global Matches:** file_cluster_6: 5.885, file_cluster_4: 11.915, file_cluster_8: 13.246
- **Magnitude:** 6855.14 | **LOC:** 8016 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **57** in-repo importer(s); it depends on **57**; blast radius 0.221; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `soreceive` **(Many-Argument Workhorses)** (Impact: 524.5)
    * *Intent:* * sbwait:EBADF * sbwait:EINTR * sodelayed_copy:EFAULT * <pru_rcvoob>:EINVAL[TCP] * <pru_rcvoob>:EWOU...
  * `sosetoptlock` **(Many-Argument Workhorses)** (Impact: 458.6)
    * *Intent:* * sooptcopyin:EINVAL * sooptcopyin:EFAULT * sooptcopyin_timeval:EINVAL * sooptcopyin_timeval:EFAULT ...
  * `sosend` **(Many-Argument Workhorses)** (Impact: 300.0)
    * *Intent:* * <pru_send>:ENOBUFS[TCP] * <pru_send>:???[TCP] [ignorable: mostly IPSEC/firewall/DLIL] * <pru_send>...
  * `sogetoptlock` **(Many-Argument Workhorses)** (Impact: 240.8)
    * *Intent:* /* * Return: 0 Success * ENOPROTOOPT * <pr_ctloutput>:EOPNOTSUPP[AF_UNIX] * <pr_ctloutput>:??? * <sf...
  * `soreceive_list` **(Many-Argument Workhorses)** (Impact: 219.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 957 instances
* *State Mutation (weighted view):* 2969
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1167`, Structural Keywords (return/def/void/export) `structural_boundaries: 753`, Calls & Signatures With Arguments `args: 214`, Function Declarations `func_start: 112`, Class / Struct Declarations `class_start: 133`
* *Risk/State:* State Mutation `state_mutation: 1055`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* Public / Exported Surface `api: 87`, Imports & Includes `import: 58`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.221
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 98):` assert.h, locks.h, policy_internal.h, task.h, zalloc.h, OSAtomic.h, section_keywords.h, limits.h...
  * `Imported By (In-Degree: 57):` (Excluded from Brief to save tokens)

### `bsd/vfs/vfs_cluster.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.473)
- **Top Global Matches:** file_cluster_8: 5.473, file_cluster_6: 13.752, file_cluster_4: 22.49
- **Magnitude:** 6849.2 | **LOC:** 7508 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **31**; blast radius 0.112; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cluster_io` **(Many-Argument Workhorses)** (Impact: 528.6)
  * `cluster_read_copy` **(Many-Argument Workhorses)** (Impact: 363.5)
  * `cluster_read_direct` **(Many-Argument Workhorses)** (Impact: 295.9)
  * `cluster_write_copy` **(Many-Argument Workhorses)** (Impact: 290.0)
  * `cluster_write_direct` **(Many-Argument Workhorses)** (Impact: 209.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1047 instances
* *State Mutation (weighted view):* 3232
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 883`, Structural Keywords (return/def/void/export) `structural_boundaries: 455`, Calls & Signatures With Arguments `args: 237`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 37`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 1138`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 53):` kalloc.h, policy_internal.h, task.h, OSAtomic.h, libkern.h, mach_types.h, memory_object_types.h, upl.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `bsd/nfs/nfs_vfsops.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 10.882)
- **Top Global Matches:** file_cluster_3: 10.882, file_cluster_8: 13.549, file_cluster_6: 26.239
- **Magnitude:** 6647.16 | **LOC:** 6775 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **40**; blast radius 0.1; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.3%), Guard Balance (formerly Safety Score) (75.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mountnfs` **(Many-Argument Workhorses)** (Impact: 559.3)
    * *Intent:* /* * Common code to mount an NFS file system. */
  * `nfs_convert_old_nfs_args` **(Many-Argument Workhorses)** (Impact: 378.4)
    * *Intent:* /* * Convert old style NFS mount args to XDR. */
  * `nfs_vfs_sysctl` **(Many-Argument Workhorses)** (Impact: 356.5)
    * *Intent:* /* * Do that sysctl thang... */
  * `nfs_mirror_mount_domount` **(Many-Argument Workhorses)** (Impact: 236.1)
    * *Intent:* /* * We've detected a file system boundary on the server and * need to mount a new file system so th...
  * `nfs4_mount` **(Many-Argument Workhorses)** (Impact: 218.2)
    * *Intent:* /* Set up an NFSv4 mount */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 957 instances
* *State Mutation (weighted view):* 3036
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1137`, Structural Keywords (return/def/void/export) `structural_boundaries: 465`, Calls & Signatures With Arguments `args: 136`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 107`
* *Risk/State:* State Mutation `state_mutation: 1122`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 70`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.1
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 85):` OSAtomic.h, if.h, route.h, in.h, krpc.h, nfs.h, nfs_conf.h, nfs_gss.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `bsd/kern/kern_memorystatus.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.595)
- **Top Global Matches:** file_cluster_6: 6.595, file_cluster_4: 11.52, file_cluster_8: 14.588
- **Magnitude:** 6380.96 | **LOC:** 8574 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **42**; blast radius 0.22; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.8%), Guard Balance (formerly Safety Score) (72.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `memorystatus_cmd_get_jetsam_snapshot` **(Many-Argument Workhorses)** (Impact: 650.8)
  * `memorystatus_update` **(Many-Argument Workhorses)** (Impact: 185.5)
    * *Intent:* * memlimit_active_is_fatal When a process is active and exceeds its memory footprint, * this describ...
  * `memorystatus_update_priority_locked` **(Many-Argument Workhorses)** (Impact: 154.8)
    * *Intent:* * - if the 'jetsam aging policy' is NOT 'legacy': * When this flag is TRUE, it means we are going * ...
  * `memorystatus_dirty_set` **(Many-Argument Workhorses)** (Impact: 128.8)
  * `memorystatus_kill_top_process` **(Many-Argument Workhorses)** (Impact: 106.4)
    * *Intent:* /* * Jetsam the first process in the queue. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 851 instances
* *State Mutation (weighted view):* 2725
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1023`, Structural Keywords (return/def/void/export) `structural_boundaries: 497`, Calls & Signatures With Arguments `args: 276`, Function Declarations `func_start: 136`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1023`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 33`
* *Architecture:* Public / Exported Surface `api: 85`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.22
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 79):` IOBSD.h, task_corpse.h, assert.h, debug.h, host.h, kalloc.h, locks.h, policy_internal.h...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `iokit/Kernel/IOService.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.776)
- **Top Global Matches:** file_cluster_4: 6.776, file_cluster_6: 11.07, file_cluster_12: 11.56
- **Magnitude:** 5956.82 | **LOC:** 8388 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **36** in-repo importer(s); it depends on **38**; blast radius 0.311; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.8%), Debt Markers (formerly Tech Debt) (81.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `IOService::matchInternal` **(Many-Argument Workhorses)** (Impact: 169.4)
  * `IOService::probeCandidates` **(Many-Argument Workhorses)** (Impact: 161.4)
    * *Intent:* /* * Alloc and probe matching classes, * called on the provider instance */
  * `IOService::updateConsoleUsers` **(Many-Argument Workhorses)** (Impact: 95.3)
  * `IOService::copyExistingServices` **(Many-Argument Workhorses)** (Impact: 95.0)
    * *Intent:* // internal - call with gNotificationLock
  * `IOService::errnoFromReturn` **(Compute Cores)** (Impact: 79.6)
    * *Intent:* /* * Convert an IOReturn to an errno. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 880 instances
* *State Mutation (weighted view):* 2813
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1120`, Structural Keywords (return/def/void/export) `structural_boundaries: 571`, Calls & Signatures With Arguments `args: 415`, Function Declarations `func_start: 251`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 123`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 1053`, Commented-Out Code `dead_code: 8`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 166`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Locks & Synchronization `sync_locks: 12`, Immutability (const/readonly/final) `immutability_locks: 192`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.311
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 93):` AppleKeyStoreInterface.h, IOBSD.h, IOCPU.h, IOCatalogue.h, IOCommand.h, IODeviceMemory.h, IODeviceTreeSupport.h, IOHibernatePrivate.h...
  * `Imported By (In-Degree: 36):` (Excluded from Brief to save tokens)

### `osfmk/vm/vm_fault.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.646)
- **Top Global Matches:** file_cluster_8: 5.646, file_cluster_6: 13.132, file_cluster_4: 21.819
- **Magnitude:** 5796.34 | **LOC:** 8030 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **41**; blast radius 0.154; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.1%)
- **Documentation Coverage:** 96.1039% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `vm_fault_internal` **(Many-Argument Workhorses)** (Impact: 1171.7)
  * `vm_fault_page` **(Many-Argument Workhorses)** (Impact: 730.4)
  * `vm_fault_cs_handle_violation` **(Many-Argument Workhorses)** (Impact: 184.9)
    * *Intent:* /* * Handles a code signing violation by either rejecting the page or forcing a disconnect. * @param...
  * `vm_fault_copy` **(Many-Argument Workhorses)** (Impact: 175.5)
    * *Intent:* * destination map. * * Results: * Returns KERN_SUCCESS if no errors were encountered in * reading or...
  * `vm_fault_enqueue_page` **(Many-Argument Workhorses)** (Impact: 114.0)
    * *Intent:* /* * Enqueue the page on the appropriate paging queue. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 625 instances
* *State Mutation (weighted view):* 1996
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 820`, Structural Keywords (return/def/void/export) `structural_boundaries: 328`, Calls & Signatures With Arguments `args: 157`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 746`, Commented-Out Code `dead_code: 11`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 43`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 130`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.154
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 83):` backtrace.h, counter.h, host.h, host_statistics.h, kern_types.h, mach_param.h, macro_help.h, misc_protos.h...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `bsd/kern/kern_event.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.407)
- **Top Global Matches:** file_cluster_4: 5.407, file_cluster_16: 8.722, file_cluster_15: 10.287
- **Magnitude:** 5570.46 | **LOC:** 9153 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **46** in-repo importer(s); it depends on **59**; blast radius 0.238; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.7%), Complexity Load (formerly Cognitive Load) (67.0%)
- **Documentation Coverage:** 91.1051% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `filt_wlupdate` **(Many-Argument Workhorses)** (Impact: 155.4)
  * `kevent_internal` **(Many-Argument Workhorses)** (Impact: 131.3)
    * *Intent:* * @brief * Common kevent code. * * @discussion * Needs to be inlined to specialize for legacy or mod...
  * `kevent_register` **(Many-Argument Workhorses)** (Impact: 130.4)
    * *Intent:* /* * kevent_register - add a new event to a kqueue * * Creates a mapping between the event source an...
  * `kqworkloop_update_threads_qos` **(Many-Argument Workhorses)** (Impact: 110.4)
  * `kqueue_process` **(Many-Argument Workhorses)** (Impact: 70.3)
    * *Intent:* * * caller holds a reference on the kqueue. * kqueue locked on entry and exit - but may be dropped *...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 761 instances
* *State Mutation (weighted view):* 2398
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 987`, Structural Keywords (return/def/void/export) `structural_boundaries: 1254`, Calls & Signatures With Arguments `args: 352`, Function Declarations `func_start: 232`, Class / Struct Declarations `class_start: 215`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 876`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Public / Exported Surface `api: 106`, Imports & Includes `import: 63`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 119`, Documentation Blocks `doc: 48`, Immutability (const/readonly/final) `immutability_locks: 35`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.238
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 105):` assert.h, ast.h, clock.h, cpu_data.h, kalloc.h, kcdata.h, locks.h, policy_internal.h...
  * `Imported By (In-Degree: 46):` (Excluded from Brief to save tokens)

### `iokit/Kernel/IOMemoryDescriptor.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.226)
- **Top Global Matches:** file_cluster_6: 5.226, file_cluster_4: 9.702, file_cluster_8: 15.052
- **Magnitude:** 5557.34 | **LOC:** 5964 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **33**; blast radius 0.282; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.7%), Guard Balance (formerly Safety Score) (75.2%), Debt Markers (formerly Tech Debt) (67.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `IOGeneralMemoryDescriptor::initWithOptions` **(Many-Argument Workhorses)** (Impact: 317.6)
    * *Intent:* /* * initWithOptions: * * IOMemoryDescriptor. The buffer is made up of several virtual address range...
  * `IOGeneralMemoryDescriptor::dmaCommandOperation` **(Many-Argument Workhorses)** (Impact: 227.1)
  * `IOGeneralMemoryDescriptor::memoryReferenceMap` **(Many-Argument Workhorses)** (Impact: 166.3)
  * `IOGeneralMemoryDescriptor::memoryReferenceMapNew` **(Many-Argument Workhorses)** (Impact: 156.4)
  * `IOGeneralMemoryDescriptor::wireVirtual` **(Many-Argument Workhorses)** (Impact: 142.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 887 instances
* *State Mutation (weighted view):* 2709
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 944`, Structural Keywords (return/def/void/export) `structural_boundaries: 330`, Calls & Signatures With Arguments `args: 235`, Function Declarations `func_start: 132`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 935`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 99`
* *Architecture:* Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 52`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 22`, Immutability (const/readonly/final) `immutability_locks: 25`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.282
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 69):` IODMACommand.h, IOKitDebug.h, IOKitKeysPrivate.h, IOLib.h, IOMapper.h, IOMemoryDescriptor.h, IOMultiMemoryDescriptor.h, IOSubMemoryDescriptor.h...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `libkdd/tests/Tests.swift` (SWIFT) | Magnitude: 974.64 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1078), State Mutation (state_mutation: 497), Structural Keywords (return/def/void/export) (structural_boundaries: 241), Variable Declarations (core_var_decl: 192)
- `tests/safe_allocation_src/compare.equal.nullptr.cpp` (CPP) | Magnitude: 5.44 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 16), Test Assertions (test: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 3)
- `tests/safe_allocation_src/data.cpp` (CPP) | Magnitude: 5.52 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4)
- `tests/safe_allocation_src/usage.two_dimensions.cpp` (CPP) | Magnitude: 27.42 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 14), State Mutation (state_mutation: 7), Branches & Conditionals (branch: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `tests/bounded_ptr_src/compare.order.cpp` (CPP) | Magnitude: 18.72 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 97), Immutability (const/readonly/final) (immutability_locks: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Function Declarations (func_start: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `tests/safe_allocation_src/ctor.nullptr.cpp` (CPP) | Magnitude: 6.22 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 25), Test Assertions (test: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/bounded_array_ref_src/test_policy.h` (CPP) | Magnitude: 13.58 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 7), Imports & Includes (import: 7)
- `osfmk/arm64/caches_asm.s` (ASSEMBLY) | Magnitude: 74.32 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 220), Calls & Signatures With Arguments (args: 128), Structural Keywords (return/def/void/export) (structural_boundaries: 72), Async & Concurrency (concurrency: 23)
- `osfmk/arm/machdep_call.c` (C) | Magnitude: 16.94 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 15), Preprocessor Directives & Macros (macros: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Pointers & Addressing (pointers: 7)
- `osfmk/i386/vmx/vmx_shims.c` (C) | Magnitude: 12.58 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 7), Pointers & Addressing (pointers: 4)
- `EXTERNAL_HEADERS/corecrypto/cc_runtime_config.h` (C) | Magnitude: 3.88 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Preprocessor Directives & Macros (macros: 46), Bitwise Operations (bitwise_ops: 17), Imports & Includes (import: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `osfmk/arm/trustcache.c` (C) | Magnitude: 106.32 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 87), Pointers & Addressing (pointers: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Branches & Conditionals (branch: 23)
- `libkern/libkern/c++/safe_allocation.h` (CPP) | Magnitude: 134.28 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 168), Structural Keywords (return/def/void/export) (structural_boundaries: 108), Variable Declarations (core_var_decl: 32), Function Declarations (func_start: 28)
- `tests/ipsec.m` (OBJECTIVE-C) | Magnitude: 382.64 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 412), Pointers & Addressing (pointers: 143), State Mutation (state_mutation: 126), Branches & Conditionals (branch: 72)
- `libsyscall/wrappers/string/strings.h` (C) | Magnitude: 39.6 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 31), Calls & Signatures With Arguments (args: 24), Public / Exported Surface (api: 24), Immutability (const/readonly/final) (immutability_locks: 22)
- `osfmk/i386/mp_desc.h` (C) | Magnitude: 24.9 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Preprocessor Directives & Macros (macros: 12), Pointers & Addressing (pointers: 10), Public / Exported Surface (api: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/intrusive_shared_ptr_src/cast.reinterpret.cpp` (CPP) | Magnitude: 7.54 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 43), Test Assertions (test: 16), Immutability (const/readonly/final) (immutability_locks: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 8)
- `tests/intrusive_shared_ptr_src/cast.const.cpp` (CPP) | Magnitude: 7.24 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 40), Test Assertions (test: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Explicit Casts & Conversions (explicit_casts: 6)
- `tests/intrusive_shared_ptr_src/cast.static.cpp` (CPP) | Magnitude: 9.12 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 44), Test Assertions (test: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Immutability (const/readonly/final) (immutability_locks: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `iokit/IOKit/PassthruInterruptController.h` (CPP) | Magnitude: 16.62 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 22), Tab Indentation (indent_tabs: 16), Pointers & Addressing (pointers: 15), Calls & Signatures With Arguments (args: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `libsyscall/mach/exc_catcher_state_identity.c` (C) | Magnitude: 21.08 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 21), Imports & Includes (import: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 4)
- `bsd/net/if_low_power_mode.c` (C) | Magnitude: 37.14 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Pointers & Addressing (pointers: 12), Class / Struct Declarations (class_start: 11)
- `libsyscall/mach/mach_init.c` (C) | Magnitude: 68.72 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 35), Variable Declarations (core_var_decl: 24), snake_case Names (design_snake_case: 24), Calls & Signatures With Arguments (args: 20)
- `osfmk/arm64/lowmem_vectors.c` (C) | Magnitude: 43.54 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Public / Exported Surface (api: 18), State Mutation (state_mutation: 13)
- `tests/bounded_array_ref_src/begin_end.cpp` (CPP) | Magnitude: 6.04 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Variable Declarations (core_var_decl: 5), Test Assertions (test: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `osfmk/kern/clock_oldops.c` (C) | Magnitude: 487.5 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 427), Pointers & Addressing (pointers: 185), State Mutation (state_mutation: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 85)
- `bsd/net/devtimer.c` (C) | Magnitude: 134.78 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 115), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Pointers & Addressing (pointers: 50), State Mutation (state_mutation: 23)
- `bsd/netinet6/in6_proto.c` (C) | Magnitude: 113.84 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 269), Bitwise Operations (bitwise_ops: 95), Pointers & Addressing (pointers: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 88)
- `tests/bounded_ptr_src/test_utils.h` (C) | Magnitude: 5.02 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 2), Imports & Includes (import: 2)
- `tests/host_notifications.c` (C) | Magnitude: 4.86 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 8), Pointers & Addressing (pointers: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `libsyscall/mach/exc_catcher_state.c` (C) | Magnitude: 19.64 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Imports & Includes (import: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 4)
- `bsd/miscfs/devfs/devfsdefs.h` (C) | Magnitude: 45.0 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Public / Exported Surface (api: 26), Pointers & Addressing (pointers: 26)
- `tests/invalid_setaudit_57414044.c` (C) | Magnitude: 20.74 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Imports & Includes (import: 9), Pointers & Addressing (pointers: 5), Calls & Signatures With Arguments (args: 4)
- `EXTERNAL_HEADERS/architecture/i386/table.h` (C) | Magnitude: 22.7 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Public / Exported Surface (api: 7), Class / Struct Declarations (class_start: 4)
- `tests/net_tun_pr_35136664.c` (C) | Magnitude: 27.98 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 30), State Mutation (state_mutation: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/intrusive_shared_ptr_src/deref.cpp` (CPP) | Magnitude: 5.44 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 15), Pointers & Addressing (pointers: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Test Assertions (test: 4)
- `tests/proc_info_44873309.c` (C) | Magnitude: 17.64 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 14), Imports & Includes (import: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Variable Declarations (core_var_decl: 7)
- `tests/perf_spawn_fork.c` (C) | Magnitude: 8.08 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 34), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6), Imports & Includes (import: 4)
- `bsd/net/contiki-net.h` (C) | Magnitude: 15.46 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Imports & Includes (import: 18), Preprocessor Directives & Macros (macros: 4), Authorship Tags (ownership: 1)
- `tools/tests/perf_index/perfindex-ram_file_create.c` (C) | Magnitude: 0.02 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 10), Imports & Includes (import: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 3), State Mutation (state_mutation: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `osfmk/kperf/action.c` (C) | Magnitude: 567.46 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 424), Branches & Conditionals (branch: 113), Bitwise Operations (bitwise_ops: 95), Pointers & Addressing (pointers: 94)
- `bsd/kern/kern_proc.c` (C) | Magnitude: 2843.62 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 2261), Pointers & Addressing (pointers: 786), Structural Keywords (return/def/void/export) (structural_boundaries: 522), Branches & Conditionals (branch: 501)
- `bsd/kern/sys_socket.c` (C) | Magnitude: 350.46 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 245), Pointers & Addressing (pointers: 126), Branches & Conditionals (branch: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 70)
- `osfmk/ipc/ipc_voucher.c` (C) | Magnitude: 1652.02 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1531), Pointers & Addressing (pointers: 556), State Mutation (state_mutation: 315), Branches & Conditionals (branch: 235)
- `osfmk/vm/vm_shared_region_pager.c` (C) | Magnitude: 586.5 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 600), Pointers & Addressing (pointers: 251), State Mutation (state_mutation: 121), Variable Declarations (core_var_decl: 88)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `osfmk/kern/thread_policy.c` (C) | Magnitude: 2136.32 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1500), Pointers & Addressing (pointers: 418), Branches & Conditionals (branch: 352), State Mutation (state_mutation: 340)
- `osfmk/kern/ipc_tt.c` (C) | Magnitude: 2902.06 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 2310), Branches & Conditionals (branch: 504), State Mutation (state_mutation: 446), Pointers & Addressing (pointers: 444)
- `bsd/nfs/nfs_syscalls.c` (C) | Magnitude: 1313.96 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1084), Pointers & Addressing (pointers: 552), State Mutation (state_mutation: 263), Branches & Conditionals (branch: 238)
- `bsd/vfs/vfs_utfconv.c` (C) | Magnitude: 1290.72 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 673), State Mutation (state_mutation: 249), Branches & Conditionals (branch: 168), Variable Declarations (core_var_decl: 147)
- `osfmk/kdp/kdp_udp.c` (C) | Magnitude: 1571.24 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1243), Pointers & Addressing (pointers: 377), Structural Keywords (return/def/void/export) (structural_boundaries: 360), State Mutation (state_mutation: 336)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `iokit/IOKit/IOKernelReporters.h` (C) | Magnitude: 14.46 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Documentation Blocks (doc: 142), Tab Indentation (indent_tabs: 115), Calls & Signatures With Arguments (args: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 74)
- `EXTERNAL_HEADERS/stddef.h` (C) | Magnitude: 15.76 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 27), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Explicit Casts & Conversions (explicit_casts: 3)
- `iokit/IOKit/IORegistryEntry.h` (CPP) | Magnitude: 27.9 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 186), Immutability (const/readonly/final) (immutability_locks: 177), Calls & Signatures With Arguments (args: 153), Documentation Blocks (doc: 149)
- `iokit/IOKit/IOMemoryCursor.h` (CPP) | Magnitude: 19.08 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Documentation Blocks (doc: 62), Tab Indentation (indent_tabs: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Calls & Signatures With Arguments (args: 19)
- `tools/tests/perf_index/PerfIndex_COPS_Module/PITest.h` (OBJECTIVE-C) | Magnitude: 0.01 | Delta: **0.14** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 12), Public / Exported Surface (api: 4), Function Declarations (func_start: 3), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `osfmk/ipc/ipc_init.c` (C) | Magnitude: 38.38 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Imports & Includes (import: 35), Tab Indentation (indent_tabs: 33), Preprocessor Directives & Macros (macros: 15), State Mutation (state_mutation: 12)
- `tests/text_corruption_helper.c` (C) | Magnitude: 34.4 | Delta: **0.155** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 28), Branches & Conditionals (branch: 9), Imports & Includes (import: 7), Pointers & Addressing (pointers: 6)
- `osfmk/arm64/alternate_debugger.c` (C) | Magnitude: 36.98 | Delta: **0.172** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 50), Pointers & Addressing (pointers: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `bsd/sys/types.h` -> **Severity: 1009.3** (Blast Radius: 10.093 * Doc Risk: 100.0%)
- `libsyscall/wrappers/_libc_funcptr.c` -> **Severity: 522.7** (Blast Radius: 5.227 * Doc Risk: 100.0%)
- `osfmk/mach/message.h` -> **Severity: 429.7** (Blast Radius: 4.297 * Doc Risk: 100.0%)
- `osfmk/mach/port.h` -> **Severity: 398.4** (Blast Radius: 3.984 * Doc Risk: 100.0%)
- `libkern/libkern/c++/intrusive_shared_ptr.h` -> **Severity: 338.6** (Blast Radius: 3.386 * Doc Risk: 100.0%)

- **Mainframe skeleton completeness:** n/a (no channel has facts) (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: none.

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 3589 literal sites + 63 sites through wrappers = 3652
- **`memory_alloc`:** 470 literal sites + 245 sites through wrappers = 715
- **`panics_and_aborts`:** 726 literal sites + 21 sites through wrappers = 747

- `kalloc` (macro, memory_alloc, primitive): 120 call sites in 65 files -- `osfmk/kern/bits.h`
- `GET_TOKEN_AREA` (macro, memory_alloc, primitive): 46 call sites in 1 files -- `bsd/security/audit/audit_bsm_token.c`
- `PROC_INFO_CALL` (macro, memory_alloc, primitive): 17 call sites in 1 files -- `tests/proc_info.c`
- `path` (function, memory_alloc, primitive): 11 call sites in 3 files -- `SETUP/config/main.c`
- `print_rw_hdr` (function, debug_prints, primitive): 9 call sites in 1 files -- `tools/lockstat/lockstat.c`
- `print_spin_hdr` (function, debug_prints, primitive): 8 call sites in 1 files -- `tools/lockstat/lockstat.c`
- `usage` (function, debug_prints, primitive): 8 call sites in 1 files -- `tools/lockstat/lockstat.c`
- `usage` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `tools/lockstat/lockstat.c`
- `print_help` (function, debug_prints, primitive): 7 call sites in 1 files -- `tests/vm/perf_madvise.c`
- `R_Malloc` (macro, memory_alloc, primitive): 6 call sites in 3 files -- `bsd/net/radix.h`
- `my_malloc` (macro, memory_alloc, primitive): 5 call sites in 2 files -- `bsd/dev/vn/shadow.c`
- `print_help` (function, debug_prints, primitive): 5 call sites in 1 files -- `tests/vm/fault_throughput.c`
*(+46 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 176258 call pairs -- scoped 34.9%, unique 18.9%, ambiguous 8.6%, external 37.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 149901 | 33.1% | 21.5% | 7.1% | 38.4% |
| cpp | 18270 | 52.8% | 5.4% | 14.3% | 27.5% |
| python | 5970 | 32.5% | 0.0% | 29.9% | 37.6% |
| objective-c | 1310 | 17.3% | 12.3% | 15.2% | 55.2% |
| swift | 345 | 29.9% | 0.0% | 0.0% | 70.1% |
| lua | 261 | 13.0% | 0.0% | 0.0% | 87.0% |
| shell | 125 | 28.0% | 0.0% | 0.0% | 72.0% |
| perl | 42 | 0.0% | 0.0% | 0.0% | 100.0% |
| yacc | 20 | 0.0% | 5.0% | 35.0% | 60.0% |
| rexx | 11 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1594 source files by call graph, 1592 headers by include count, 872 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `libsyscall/wrappers/_libc_funcptr.c` | 575 (+93 possible) | 2181 | 3306 |
| `osfmk/kern/printf.c` | 352 | 1229 | 2585 |
| `libsyscall/wrappers/string/memcpy.c` | 219 | 744 | 1067 |
| `osfmk/kern/zalloc.c` | 193 | 439 | 1625 |
| `libkern/gen/OSAtomicOperations.c` | 173 | 672 | 1763 |

| Header | Files that include it |
|---|---|
| `bsd/sys/param.h` | 403 |
| `bsd/sys/cdefs.h` | 360 |
| `bsd/sys/systm.h` | 323 |
| `osfmk/mach/mach_types.h` | 294 |
| `bsd/sys/sysctl.h` | 281 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| lldb | 8 | 9 | 0 |
| Foundation | 6 | 6 | 0 |
| zlib | 5 | 18 | 10 |
| coretext | 4 | 5 | 3 |
| assym.s | 3 | 3 | 0 |
| lz4 | 3 | 4 | 0 |
| err_iokit.sub | 1 | 1 | 0 |
| err_ipc.sub | 1 | 1 | 0 |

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
