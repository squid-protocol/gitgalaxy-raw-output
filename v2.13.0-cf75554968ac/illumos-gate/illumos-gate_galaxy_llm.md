# ARCHITECTURAL_BRIEF: illumos-gate
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/illumos/illumos-gate.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 37220 analyzed artifact(s), 9285908 LOC.
- **Load-bearing artifact:** `usr/src/grub/grub-0.97/stage2/char_io.c` -- 8555 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `usr/src/boot/efi/libefi/env.c` -- pulls in 145 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `usr/src/uts/common/io/fibre-channel/fca/qlc/ql_api.c` at magnitude 19072.26 (structural weight, not risk).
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
| Total Artifacts | 48723 |
| Analyzed Artifacts (Scanned) | 37220 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 11503 |
| Total LOC | 9285908 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 76.4% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5889 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0445 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 16.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1690 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 23727 | 8583717 | 63.7% |
| MAKEFILE | 5929 | 139475 | 15.9% |
| SHELL | 2709 | 158051 | 7.3% |
| PLAINTEXT | 2172 | 2 | 5.8% |
| ASSEMBLY | 983 | 180900 | 2.6% |
| CPP | 417 | 92491 | 1.1% |
| XML | 246 | 0 | 0.7% |
| HTML | 231 | 3198 | 0.6% |
| MARKDOWN | 201 | 0 | 0.5% |
| JAVA | 197 | 31748 | 0.5% |
| M4 | 113 | 8647 | 0.3% |
| PERL | 107 | 27902 | 0.3% |
| YACC | 74 | 35495 | 0.2% |
| PYTHON | 53 | 5681 | 0.1% |
| JSON | 38 | 15647 | 0.1% |
| TCL | 6 | 1025 | 0.0% |
| BMS | 4 | 218 | 0.0% |
| OBJECTIVE-C | 4 | 842 | 0.0% |
| REXX | 4 | 522 | 0.0% |
| PHP | 2 | 147 | 0.0% |
| PROTO | 1 | 70 | 0.0% |
| CSV | 1 | 108 | 0.0% |
| RUST | 1 | 22 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 6 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 37211 |
| cp1252 | cp1252-fallback | 6 |
| unknown | unknown | 2 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 25%, Data / Markup / Trivial 18%, Many-Argument Workhorses Files 13%, Large Core Modules (3) 11%, Large Core Modules 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 34843 | 93.6% |
| Unknown | 2 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2371 | 6.4% |
| Static: Minified & Vendor Opaque Mass | 4 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 11503*

**Composition by Extension & Reason:**
- `no_extension`: 1552x Unsupported Format (.undeterminable), 282x Excluded (Binary Format Detected), 125x Unresolved Ambiguity (No Retainable Structure)
- `.d`: 1207x Unsupported Format (.d), 1x Excluded (ignored directory: out)
- `.3c`: 569x Unsupported Format (.3c)
- `.9f`: 556x Unsupported Format (.9f)
- `.p5m`: 555x Unsupported Format (.p5m)
- `.conf`: 377x Unsupported Format (.conf)
- `.src`: 321x Unsupported Format (.src), 3x Excluded (Embedded Hex Payload: 644 hex tokens in 587 LOC), 2x Excluded (Embedded Hex Payload: 616 hex tokens in 530 LOC)
- `.tbl`: 250x Unsupported Format (.tbl)
- `.awk`: 199x Unsupported Format (.awk), 37x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.ok`: 135x Excluded: Neighborhood Micro-Mass Limit Exceeded, 94x Unsupported Format (.ok), 1x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.descrip`: 227x Unsupported Format (.descrip), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.4d`: 212x Unsupported Format (.4d), 1x Excluded (Saturation: Line 3 exceeds 500 chars)
- `.info`: 202x Unsupported Format (.info)
- `.3proc`: 152x Unsupported Format (.3proc)
- `.cfg`: 139x Unsupported Format (.cfg)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 29.5 | 5.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 100.0 | 42.3 | 52.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 17.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 22.1 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 20.9 | 4.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 45.6 | 16.8 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 29.7 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 66.5 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 253884 | 12999 | 17 | `usr/src/uts/common/io/fibre-channel/fca/qlc/ql_api.c` |
| cleanup | 38840 | 6327 | 2 | `usr/src/lib/libscf/common/scf_tmpl.c` |
| guards | 320202 | 19237 | 23 | `usr/src/contrib/mDNSResponder/mDNSCore/mDNS.c` |
| danger | 172275 | 12714 | 12 | `usr/src/contrib/ast/src/cmd/INIT/package.sh` |
| concurrency | 12310 | 1820 | 0 | `usr/src/cmd/svc/configd/rc_node.c` |
| connectivity | 284344 | 28136 | 18 | `usr/src/uts/common/nfs/nfs4_kprot.h` |
| io | 23764 | 4692 | 1 | `usr/src/tools/scripts/nightly` |
| crypto | 0 | 0 | 0 | - |
| ipc | 4937 | 1593 | 0 | `usr/src/uts/common/io/pcic.c` |
| time | 2390 | 785 | 0 | `usr/src/cmd/syslogd/syslogd.c` |
| serialization | 176 | 102 | 0 | `usr/src/cmd/ipf/tools/Makefile` |
| regex | 4066 | 796 | 0 | `usr/src/cmd/ypcmd/yp2lscripts/ypmap2src.sh` |
| events | 9192 | 1879 | 0 | `usr/src/lib/libstmf/common/store.c` |
| tests | 583 | 106 | 0 | `usr/src/cmd/perl/contrib/Sun/Solaris/Lgrp/t/Lgrp.t` |
| docs | 27989 | 2290 | 0 | `usr/src/boot/efi/include/Uefi/UefiPxe.h` |
| debt | 66395 | 7331 | 3 | `usr/src/cmd/cxgbetool/cudbg_view.c` |
| mutation | 2173288 | 24146 | 152 | `usr/src/uts/common/io/fibre-channel/fca/qlc/ql_api.c` |
| dead_code | 71290 | 15068 | 5 | `usr/src/uts/common/os/sunddi.c` |
| credential | 7753 | 47 | 0 | `usr/src/test/util-tests/tests/demangle/llvm-stdcxxabi.c` |
| threat | 82 | 38 | 0 | `usr/src/uts/common/gssapi/mechs/krb5/include/gssapiP_krb5.h` |
| ml_ai | 8613 | 1412 | 0 | `usr/src/uts/common/inet/ip/ip_if.c` |
| ui | 133 | 40 | 0 | `usr/src/cmd/tsol/misc/txzonemgr.sh` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.1857**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `usr/src/tools/scripts/nightly` (Hits: 265)
- `usr/src/cmd/ypcmd/yp2lscripts/inityp2l.sh` (Hits: 255)
- `usr/src/grub/grub-0.97/netboot/tulip.c` (Hits: 181)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **char_io.c** (`usr/src/grub/grub-0.97/stage2/char_io.c`) — 8555 inbound connections
2. **misc.c** (`usr/src/grub/grub-0.97/netboot/misc.c`) — 4325 inbound connections
3. **bootrd.c** (`usr/src/uts/common/krtld/bootrd.c`) — 3687 inbound connections
4. **synch.c** (`usr/src/lib/libc/port/threads/synch.c`) — 2421 inbound connections
5. **mutex.c** (`usr/src/lib/libfakekernel/common/mutex.c`) — 2292 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **env.c** (`usr/src/boot/efi/libefi/env.c`) — 145 outbound dependencies
2. **startup.c** (`usr/src/uts/i86pc/os/startup.c`) — 96 outbound dependencies
3. **machdep.c** (`usr/src/uts/i86pc/os/machdep.c`) — 91 outbound dependencies
4. **ip.c** (`usr/src/uts/common/inet/ip/ip.c`) — 89 outbound dependencies
5. **ip_input.c** (`usr/src/uts/common/inet/ip/ip_input.c`) — 85 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `soft_build_public_key_object` **(Many-Argument Workhorses)** (@ `usr/src/lib/pkcs11/pkcs11_softtoken/common/softAttributeUtil.c`) -> Impact: **1935.7** | LOC: 2706
  * *Intent:* * - Parse the object's template, and when an error is detected such as * invalid attribute type, invalid attribute value, etc., return * with appropri...
- `soft_build_private_key_object` **(Many-Argument Workhorses)** (@ `usr/src/lib/pkcs11/pkcs11_softtoken/common/softAttributeUtil.c`) -> Impact: **1861.9** | LOC: 2652
  * *Intent:* * - Parse the object's template, and when an error is detected such as * invalid attribute type, invalid attribute value, etc., return * with appropri...
- `sdioctl` **(Many-Argument Workhorses)** (@ `usr/src/uts/common/io/scsi/targets/sd.c`) -> Impact: **1783.5** | LOC: 2862
  * *Intent:* * cred_p - user credential pointer * rval_p - calling process return value (OPT) * * Return Code: EINVAL * ENOTTY * ENXIO * EIO * EFAULT * ENOTSUP * E...
- `strioctl` **(Many-Argument Workhorses)** (@ `usr/src/uts/common/os/streamio.c`) -> Impact: **1654.1** | LOC: 2534
  * *Intent:* /* * ioctl for streams */
- `iscsi_ioctl` **(Many-Argument Workhorses)** (@ `usr/src/uts/common/io/scsi/adapters/iscsi/iscsi.c`) -> Impact: **1473.8** | LOC: 3124
  * *Intent:* /* * iscsi_ioctl - */ /* ARGSUSED */
- `dtrace_disx86` **(Many-Argument Workhorses)** (@ `usr/src/common/dis/i386/dis_tables.c`) -> Impact: **1472.6** | LOC: 3056
  * *Intent:* /* * Dissassemble a single x86 or amd64 instruction. * * Mode determines the default operating mode (SIZE16, SIZE32 or SIZE64) * for interpreting inst...
- `tmxdate` **(Many-Argument Workhorses)** (@ `usr/src/contrib/ast/src/lib/libast/tm/tmxdate.c`) -> Impact: **1433.5** | LOC: 1590
  * *Intent:* /* * parse date expression in s and return Time_t value * * if non-null, e points to the first invalid sequence in s * now provides default values */
- `sqliteVdbeExec` **(Many-Argument Workhorses)** (@ `usr/src/lib/libsqlite/src/vdbe.c`) -> Impact: **1425.1** | LOC: 4433
  * *Intent:* ** The error code is stored in p->rc and this routine returns SQLITE_ERROR. ** ** If the callback ever returns non-zero, then the program exits ** imm...
- `sadb_common_add` **(Many-Argument Workhorses)** (@ `usr/src/uts/common/inet/ip/sadb.c`) -> Impact: **1422.7** | LOC: 2278
  * *Intent:* * SAs can be "inbound", "outbound", or "both". The "primary" and "secondary" * hash bucket parameters are set in order of what the SA will be most of ...
- `lex` **(Many-Argument Workhorses)** (@ `usr/src/contrib/ast/src/lib/libpp/ppproto.c`) -> Impact: **1422.4** | LOC: 1567
  * *Intent:* /* * the tokenizer * top level calls loop until EOB * recursive calls just return the next token */

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `usr/src/uts/common/os` | 177 | 162374.66 | 67.14% | 47.46% |
| `usr/src/uts/common/fs/nfs` | 58 | 106772.22 | 71.72% | 39.72% |
| `usr/src/uts/common/io` | 121 | 105187.92 | 63.24% | 33.72% |
| `usr/src/uts/common/inet/ip` | 60 | 101062.88 | 59.47% | 37.44% |
| `usr/src/uts/common/fs/zfs` | 120 | 96527.36 | 60.32% | 37.47% |
| `usr/src/uts/common/io/fibre-channel/fca/emlxs` | 23 | 72893.96 | 74.57% | 20.59% |
| `usr/src/cmd/sendmail/src` | 50 | 69639.38 | 62.89% | 24.31% |
| `usr/src/lib/libdwarf/common` | 168 | 52242.88 | 26.47% | 22.82% |
| `usr/src/uts/common/io/fibre-channel/fca/qlc` | 20 | 49777.28 | 38.1% | 13.4% |
| `usr/src/uts/sun4v/io` | 45 | 45354.92 | 69.86% | 19.37% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `usr/src/contrib/ast/src/lib/libpp/pp.def` -> **100.0%** Exposure
- `usr/src/cmd/ipf/lib/genmask.c` -> **100.0%** Exposure
- `usr/src/cmd/mdb/common/libstandctf/ctf_subr.c` -> **100.0%** Exposure
- `usr/src/common/atomic/atomic.c` -> **100.0%** Exposure
- `usr/src/common/tsol/blabel.c` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `usr/src/boot/forth/Makefile` -> **100.0%** Exposure
- `usr/src/cmd/fm/modules/common/eversholt/Makefile` -> **100.0%** Exposure
- `usr/src/cmd/fm/modules/common/fabric-xlate/Makefile` -> **100.0%** Exposure
- `usr/src/cmd/fm/modules/common/sw-diag-response/software-diagnosis/Makefile` -> **100.0%** Exposure
- `usr/src/cmd/fs.d/smbclnt/fksmbcl/Makefile` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `usr/src/uts/common/os/sunddi.c` -> **209** Orphaned Functions | **0** Duplicates
- `usr/src/contrib/ast/src/lib/libpp/pp.def` -> **186** Orphaned Functions | **0** Duplicates
- `usr/src/lib/libzonecfg/common/libzonecfg.c` -> **138** Orphaned Functions | **0** Duplicates
- `usr/src/uts/common/io/i40e/core/i40e_common.c` -> **136** Orphaned Functions | **0** Duplicates
- `usr/src/uts/common/io/cxgbe/common/t4_hw.c` -> **133** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `408` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `161479` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `usr/src/uts/common/io/fibre-channel/fca/qlc/ql_api.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.831)
- **Top Global Matches:** file_cluster_8: 9.831, file_cluster_6: 13.239, file_cluster_4: 21.104
- **Magnitude:** 19072.26 | **LOC:** 22988 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **11**; blast radius 0.015; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ql_83xx_ascii_fw_dump` **(Many-Argument Workhorses)** (Impact: 492.8)
    * *Intent:* /* * ql_83xx_ascii_fw_dump * Converts ISP83xx firmware binary dump to ascii. * * Input: * ha = adapt...
  * `ql_attach` **(Many-Argument Workhorses)** (Impact: 329.5)
    * *Intent:* * ql_attach * Configure and attach an instance of the driver * for a port. * * Input: * dip = pointe...
  * `ql_port_manage` **(Many-Argument Workhorses)** (Impact: 292.1)
    * *Intent:* * Perform port management or diagnostics. * * Input: * fca_handle = handle setup by ql_bind_port(). ...
  * `ql_25xx_ascii_fw_dump` **(Many-Argument Workhorses)** (Impact: 181.4)
    * *Intent:* /* * ql_25xx_ascii_fw_dump * Converts ISP25xx firmware binary dump to ascii. * * Input: * ha = adapt...
  * `ql_81xx_ascii_fw_dump` **(Many-Argument Workhorses)** (Impact: 181.4)
    * *Intent:* /* * ql_81xx_ascii_fw_dump * Converts ISP81xx firmware binary dump to ascii. * * Input: * ha = adapt...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3646 instances
* *State Mutation (weighted view):* 11862
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2752`, Structural Keywords (return/def/void/export) `structural_boundaries: 1955`, Calls & Signatures With Arguments `args: 510`, Function Declarations `func_start: 215`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 612`, State Mutation `state_mutation: 4570`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 81`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 162`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 47):` ql_api.h, ql_apps.h, ql_debug.h, ql_fm.h, ql_init.h, ql_iocb.h, ql_ioctl.h, ql_isr.h...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `usr/src/uts/common/io/scsi/targets/sd.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.067)
- **Top Global Matches:** file_cluster_8: 10.067, file_cluster_6: 12.053, file_cluster_4: 19.62
- **Magnitude:** 17831.8 | **LOC:** 31270 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **29**; blast radius 0.011; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.8%), Guard Balance (formerly Safety Score) (71.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sdioctl` **(Many-Argument Workhorses)** (Impact: 1783.5)
    * *Intent:* * cred_p - user credential pointer * rval_p - calling process return value (OPT) * * Return Code: EI...
  * `sd_start_cmds` **(Many-Argument Workhorses)** (Impact: 682.7)
    * *Intent:* * Description: Remove and transport cmds from the driver queues. * * Arguments: un - pointer to the ...
  * `sd_unit_attach` **(Many-Argument Workhorses)** (Impact: 276.1)
    * *Intent:* * * Description: Performs DDI_ATTACH processing for sdattach(). Allocates * the soft state structure...
  * `sddump` **(Many-Argument Workhorses)** (Impact: 168.0)
    * *Intent:* /* * System Crash Dump routine */
  * `sd_retry_command` **(Many-Argument Workhorses)** (Impact: 152.6)
    * *Intent:* * failure_code - errno return code to set in the bp if the * command is going to be failed. * * retr...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2352 instances
* *State Mutation (weighted view):* 7748
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2860`, Structural Keywords (return/def/void/export) `structural_boundaries: 2815`, Calls & Signatures With Arguments `args: 2054`, Function Declarations `func_start: 272`, Class / Struct Declarations `class_start: 503`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 127`, State Mutation `state_mutation: 3044`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 19`, FIXME / HACK Markers `fragile_debt: 11`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Immutability (const/readonly/final) `immutability_locks: 15`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 74):` sd_xbuf.h, aio_req.h, byteorder.h, cdio.h, cmlb.h, dkbad.h, dkio.h, dkioc_free_util.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `usr/src/uts/common/dtrace/dtrace.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.364)
- **Top Global Matches:** file_cluster_6: 6.364, file_cluster_4: 11.804, file_cluster_8: 14.176
- **Magnitude:** 15387.52 | **LOC:** 17435 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **29**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.7%), Guard Balance (formerly Safety Score) (81.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dtrace_dif_subr` **(Many-Argument Workhorses)** (Impact: 985.8)
    * *Intent:* /* * Emulate the execution of DTrace ID subroutines invoked by the call opcode. * Notice that we don...
  * `dtrace_difo_validate` **(Many-Argument Workhorses)** (Impact: 512.3)
    * *Intent:* /* * Validate a DTrace DIF object by checking the IR instructions. The following * rules are current...
  * `dtrace_dif_emulate` **(Many-Argument Workhorses)** (Impact: 418.7)
    * *Intent:* /* * Emulate the execution of DTrace IR instructions specified by the given * DIF object. This funct...
  * `dtrace_ioctl` **(Many-Argument Workhorses)** (Impact: 339.5)
    * *Intent:* /*ARGSUSED*/
  * `dtrace_probe` **(Many-Argument Workhorses)** (Impact: 329.3)
    * *Intent:* /* * If you're looking for the epicenter of DTrace, you just found it. This * is the function called...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2493 instances
* *State Mutation (weighted view):* 7815
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2417`, Structural Keywords (return/def/void/export) `structural_boundaries: 1538`, Calls & Signatures With Arguments `args: 503`, Function Declarations `func_start: 227`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 122`, State Mutation `state_mutation: 2829`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Immutability (const/readonly/final) `immutability_locks: 66`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 49):` in.h, strtolctype.h, atomic.h, cmn_err.h, conf.h, cpuvar.h, cred_impl.h, ctf_api.h...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `usr/src/cmd/svc/svccfg/svccfg_libscf.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.836)
- **Top Global Matches:** file_cluster_8: 11.836, file_cluster_3: 13.889, file_cluster_6: 23.91
- **Magnitude:** 14717.54 | **LOC:** 17650 | **CtrlFlow:** 33.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **31**; blast radius 0.013; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `upgrade_dependent` **(Many-Argument Workhorses)** (Impact: 928.6)
    * *Intent:* * - dependency pg in target is corrupt (error printed) * - running snapshot in dependent is missing ...
  * `lscf_service_import` **(Many-Argument Workhorses)** (Impact: 463.4)
    * *Intent:* * - instance added unexpectedly (error printed) * - instance deleted unexpectedly (error printed) * ...
  * `process_old_pg` **(Many-Argument Workhorses)** (Impact: 419.5)
    * *Intent:* * - couldn't upgrade dependents (backend access denied) * - couldn't import pg (backend access denie...
  * `upgrade_dependents` **(Many-Argument Workhorses)** (Impact: 397.7)
    * *Intent:* * - couldn't create dependent (repository read-only) * EACCES - could not modify dependents pg (back...
  * `lscf_instance_import` **(Many-Argument Workhorses)** (Impact: 320.3)
    * *Intent:* * EINVAL - invalid instance name (error printed) * - invalid pgroup_t's (error printed) * - invalid ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Mitigated Memory Allocs:* 11 instances
* *Amplified Cascading Flux:* 1654 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 7
* *Manual Memory Allocation (weighted view):* 16
* *State Mutation (weighted view):* 5122
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3901`, Structural Keywords (return/def/void/export) `structural_boundaries: 1286`, Calls & Signatures With Arguments `args: 312`, Function Declarations `func_start: 184`, Class / Struct Declarations `class_start: 37`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 55`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 1814`, TODO / Stub Markers `planned_debt: 25`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 50`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Immutability (const/readonly/final) `immutability_locks: 263`, Resource Cleanup (close/free/dispose) `cleanup: 156`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.013
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 92):` alloca.h, assert.h, ctype.h, door.h, errno.h, fcntl.h, fnmatch.h, inttypes.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `usr/src/uts/common/io/scsi/targets/st.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.142)
- **Top Global Matches:** file_cluster_8: 6.142, file_cluster_6: 13.387, file_cluster_4: 22.093
- **Magnitude:** 14307.96 | **LOC:** 18596 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.011; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.6%), Guard Balance (formerly Safety Score) (77.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `st_decode_sense` **(Many-Argument Workhorses)** (Impact: 440.7)
  * `st_ioctl` **(Many-Argument Workhorses)** (Impact: 343.9)
    * *Intent:* /* * This routine implements the ioctl calls. It is called * from the device switch at normal priori...
  * `st_set_state` **(Many-Argument Workhorses)** (Impact: 238.5)
  * `st_interpret_read_pos` **(Many-Argument Workhorses)** (Impact: 230.5)
    * *Intent:* /* * st_interpret_read_pos() * * Returns: * 0 If secsessful. * EIO If read postion responce data was...
  * `st_do_mtioctop` **(Many-Argument Workhorses)** (Impact: 228.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2413 instances
* *State Mutation (weighted view):* 7665
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2323`, Structural Keywords (return/def/void/export) `structural_boundaries: 1598`, Calls & Signatures With Arguments `args: 1417`, Function Declarations `func_start: 191`, Class / Struct Declarations `class_start: 169`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 96`, State Mutation `state_mutation: 2839`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 27`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Immutability (const/readonly/final) `immutability_locks: 42`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 47):` byteorder.h, ddi.h, ddidmareq.h, file.h, kstat.h, modctl.h, mtio.h, scsi.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `usr/src/uts/common/io/sata/impl/sata.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.958)
- **Top Global Matches:** file_cluster_8: 5.958, file_cluster_6: 12.909, file_cluster_4: 21.677
- **Magnitude:** 14218.3 | **LOC:** 21963 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **27**; blast radius 0.012; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.7%), Complexity Load (formerly Cognitive Load) (75.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sata_hba_ioctl` **(Many-Argument Workhorses)** (Impact: 157.1)
    * *Intent:* * DEVCTL_BUS_GETSTATE * * All other cmds are passed to HBA if it provide ioctl handler, or failed * ...
  * `sata_hba_event_notify` **(Many-Argument Workhorses)** (Impact: 148.4)
  * `sata_build_lsense_page_10` **(Many-Argument Workhorses)** (Impact: 123.8)
    * *Intent:* * * Note: Self test and SMART data is accessible in device log pages. * The log pages can be accesse...
  * `sata_dma_buf_setup` **(Many-Argument Workhorses)** (Impact: 122.7)
    * *Intent:* /* * Allocate DMA resources for the buffer * This function handles initial DMA resource allocation a...
  * `sata_txlt_start_stop_unit` **(Compute Cores)** (Impact: 120.4)
    * *Intent:* * SPC-4/SBC-3 SATL ATA power condition SATL SPC/SBC * ----------------------------------------------...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2384 instances
* *State Mutation (weighted view):* 7980
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2257`, Structural Keywords (return/def/void/export) `structural_boundaries: 1496`, Calls & Signatures With Arguments `args: 765`, Function Declarations `func_start: 208`, Class / Struct Declarations `class_start: 138`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 151`, State Mutation `state_mutation: 3212`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 25`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 57):` cmn_err.h, conf.h, ddi.h, ddifm.h, disp.h, errno.h, file.h, ddi.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `usr/src/uts/common/inet/ip/ip_if.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.402)
- **Top Global Matches:** file_cluster_6: 6.402, file_cluster_4: 8.901, file_cluster_12: 16.807
- **Magnitude:** 13855.7 | **LOC:** 19148 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **31** in-repo importer(s); it depends on **72**; blast radius 0.019; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.0%), Complexity Load (formerly Cognitive Load) (76.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ip_rt_add` **(Many-Argument Workhorses)** (Impact: 319.0)
    * *Intent:* /* * ip_rt_add is called to add an IPv4 route to the forwarding table. * ill is passed in to associa...
  * `ip_sioctl_flags` **(Many-Argument Workhorses)** (Impact: 208.0)
    * *Intent:* /* * Set interface flags. Many flags require special handling (e.g., * bringing the interface down);...
  * `ip_sioctl_ilb_cmd` **(Many-Argument Workhorses)** (Impact: 165.9)
    * *Intent:* /* * ILB ioctl uses cv_wait (such as deleting a rule or adding a server) and * this assumes the cont...
  * `ipif_select_source_v4` **(Many-Argument Workhorses)** (Impact: 145.0)
    * *Intent:* /* * Pick the optimal ipif on `ill' for sending to destination `dst' from zone * `zoneid'. We rate u...
  * `ip_sioctl_arp` **(Many-Argument Workhorses)** (Impact: 144.0)
    * *Intent:* /* ARP IOCTLs. */ /* ARGSUSED */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2089 instances
* *State Mutation (weighted view):* 6577
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2048`, Structural Keywords (return/def/void/export) `structural_boundaries: 1528`, Calls & Signatures With Arguments `args: 620`, Function Declarations `func_start: 340`, Class / Struct Declarations `class_start: 98`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 197`, State Mutation `state_mutation: 2399`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 109`
* *Architecture:* Public / Exported Surface `api: 204`, Imports & Includes `import: 72`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 29`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 137):` arp.h, common.h, ilb_ip.h, ip.h, ip6.h, ip6_asp.h, ip_arp.h, ip_ftable.h...
  * `Imported By (In-Degree: 31):` (Excluded from Brief to save tokens)

### `usr/src/uts/common/fs/nfs/nfs4_vnops.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.655)
- **Top Global Matches:** file_cluster_8: 5.655, file_cluster_6: 15.726, file_cluster_3: 21.106
- **Magnitude:** 13374.56 | **LOC:** 16007 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **58**; blast radius 0.013; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nfs4open_otw` **(Many-Argument Workhorses)** (Impact: 462.3)
    * *Intent:* /* * The OPEN operation creates and/or opens a regular file * * ARGSUSED */
  * `nfs4close_one` **(Many-Argument Workhorses)** (Impact: 340.5)
    * *Intent:* * * CLOSE_RESEND and CLOSE_AFTER_RESEND will not attempt to retry after client * recovery. Instead, ...
  * `nfs4_reopen` **(Many-Argument Workhorses)** (Impact: 241.4)
    * *Intent:* * filehandles) may be handled silently by this routine. * - if it is EINTR, ETIMEDOUT, or NFS4_FRC_U...
  * `nfs4frlock` **(Many-Argument Workhorses)** (Impact: 233.1)
    * *Intent:* * * NFS4_LCK_CTYPE_RESEND: same as NFS4_LCK_CTYPE_RECLAIM, with the addition * that we will use the ...
  * `nfs4setattr` **(Many-Argument Workhorses)** (Impact: 205.9)
    * *Intent:* * To replace the "guarded" version 3 setattr, we use two types of compound * setattr requests: * 1. ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1880 instances
* *State Mutation (weighted view):* 6001
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1815`, Structural Keywords (return/def/void/export) `structural_boundaries: 800`, Calls & Signatures With Arguments `args: 376`, Function Declarations `func_start: 147`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, State Mutation `state_mutation: 2241`, TODO / Stub Markers `planned_debt: 13`, FIXME / HACK Markers `fragile_debt: 43`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 58`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.013
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 100):` fs_subr.h, lm.h, nfs.h, nfs4.h, nfs4_clnt.h, nfs4_kprot.h, nfs_acl.h, nfs_clnt.h...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `usr/src/uts/common/io/fibre-channel/impl/fp.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.873)
- **Top Global Matches:** file_cluster_8: 9.873, file_cluster_6: 10.609, file_cluster_4: 18.314
- **Magnitude:** 11249.02 | **LOC:** 15410 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **28**; blast radius 0.011; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.6%), Complexity Load (formerly Cognitive Load) (71.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fp_fciocmd` **(Many-Argument Workhorses)** (Impact: 1109.1)
    * *Intent:* /* * One heck of a function to serve userland. */
  * `fp_job_handler` **(Many-Argument Workhorses)** (Impact: 163.5)
    * *Intent:* /* * Dedicated thread to perform various activities. One thread for * each fc_local_port_t (driver s...
  * `fp_ns_reg` **(Many-Argument Workhorses)** (Impact: 155.0)
    * *Intent:* /* * NS Registration function. * * It should be seriously noted that FC-GS-2 currently doesn't suppo...
  * `fp_validate_area_domain` **(Many-Argument Workhorses)** (Impact: 143.6)
    * *Intent:* /* * Handle Domain, Area changes in the Fabric. */
  * `fp_validate_rscn_page` **(Many-Argument Workhorses)** (Impact: 134.0)
    * *Intent:* /* * Work hard to make sense out of an RSCN page. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1883 instances
* *State Mutation (weighted view):* 6239
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1702`, Structural Keywords (return/def/void/export) `structural_boundaries: 909`, Calls & Signatures With Arguments `args: 390`, Function Declarations `func_start: 134`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 216`, State Mutation `state_mutation: 2473`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 53):` buf.h, byteorder.h, cmn_err.h, conf.h, ddi.h, errno.h, fc.h, fc_fcaif.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `usr/src/uts/common/io/scsi/adapters/mpt_sas/mptsas.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.309)
- **Top Global Matches:** file_cluster_6: 7.309, file_cluster_4: 8.65, file_cluster_12: 16.061
- **Magnitude:** 11248.54 | **LOC:** 17103 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **32**; blast radius 0.013; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.9%), Guard Balance (formerly Safety Score) (74.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mptsas_do_passthru` **(Many-Argument Workhorses)** (Impact: 241.5)
  * `mptsas_handle_event` **(Many-Argument Workhorses)** (Impact: 197.5)
    * *Intent:* /* * handle events from ioc */
  * `mptsas_scsi_init_pkt` **(Many-Argument Workhorses)** (Impact: 186.0)
    * *Intent:* /* * tran_init_pkt(9E) - allocate scsi_pkt(9S) for command * * One of three possibilities: * - alloc...
  * `mptsas_handle_event_sync` **(Many-Argument Workhorses)** (Impact: 183.0)
    * *Intent:* /* * handle sync events from ioc in interrupt * return value: * DDI_SUCCESS: The event is handled by...
  * `mptsas_attach` **(Many-Argument Workhorses)** (Impact: 169.0)
    * *Intent:* /* * Notes: * Set up all device state and allocate data structures, * mutexes, condition variables, ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1781 instances
* *State Mutation (weighted view):* 5744
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1814`, Structural Keywords (return/def/void/export) `structural_boundaries: 1440`, Calls & Signatures With Arguments `args: 627`, Function Declarations `func_start: 253`, Class / Struct Declarations `class_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 225`, State Mutation `state_mutation: 2182`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Immutability (const/readonly/final) `immutability_locks: 19`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.013
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 90):` ddifm.h, file.h, ddi.h, protocol.h, util.h, dv_node.h, model.h, note.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `usr/src/uts/sfmmu/vm/hat_sfmmu.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.817)
- **Top Global Matches:** file_cluster_6: 5.817, file_cluster_4: 8.391, file_cluster_16: 16.5
- **Magnitude:** 11182.14 | **LOC:** 15642 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); it depends on **47**; blast radius 0.024; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.3%), Guard Balance (formerly Safety Score) (77.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sfmmu_tteload_addentry` **(Many-Argument Workhorses)** (Impact: 259.6)
    * *Intent:* /* * Function adds a tte entry into the hmeblk. It returns 0 if successful and 1 * otherwise. */
  * `sfmmu_hblk_alloc` **(Many-Argument Workhorses)** (Impact: 177.1)
    * *Intent:* * (b) if the reserve pool is empty, acquire hblk_reserve_lock * and return hblk_reserve. * * (3) cal...
  * `hat_join_region` **(Many-Argument Workhorses)** (Impact: 175.1)
    * *Intent:* /* * This routine implements the shared context functionality required when * attaching a segment to...
  * `hat_unload_callback` **(Many-Argument Workhorses)** (Impact: 163.7)
  * `sfmmu_hblk_unload` **(Many-Argument Workhorses)** (Impact: 127.3)
    * *Intent:* /* * This function unloads a range of addresses for an hmeblk. * It returns the next address to be u...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 1836 instances
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 5846
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1455`, Structural Keywords (return/def/void/export) `structural_boundaries: 1201`, Calls & Signatures With Arguments `args: 561`, Function Declarations `func_start: 231`, Class / Struct Declarations `class_start: 186`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 60`, State Mutation `state_mutation: 2174`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 56`
* *Architecture:* Public / Exported Surface `api: 132`, Imports & Includes `import: 47`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 36`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 61):` archsystm.h, atomic.h, bitmap.h, callb.h, cmn_err.h, cpu.h, cpu_module.h, cpuvar.h...
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

### `usr/src/uts/common/inet/ip/ip.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.837)
- **Top Global Matches:** file_cluster_6: 6.837, file_cluster_8: 12.376, file_cluster_4: 13.591
- **Magnitude:** 10714.24 | **LOC:** 15375 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **40** in-repo importer(s); it depends on **89**; blast radius 0.021; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.7%), Complexity Load (formerly Cognitive Load) (74.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ip_rput_dlpi_writer` **(Many-Argument Workhorses)** (Impact: 367.0)
    * *Intent:* /* * Handling of DLPI messages that require exclusive access to the ipsq. * * Need to do ipsq_pendin...
  * `ip_reassemble` **(Many-Argument Workhorses)** (Impact: 188.6)
    * *Intent:* /* * Handles both IPv4 and IPv6 reassembly - doing the out-of-order cases, * When an ipf is passed h...
  * `ip_xmit` **(Many-Argument Workhorses)** (Impact: 166.5)
    * *Intent:* * * We return an error on failure. In particular we return EWOULDBLOCK * when the driver flow contro...
  * `ip_set_destination_v4` **(Many-Argument Workhorses)** (Impact: 157.2)
    * *Intent:* * Note that we allow connect to broadcast and multicast addresses when * IPDF_ALLOW_MCBC is set. * f...
  * `ip_input_fragment` **(Many-Argument Workhorses)** (Impact: 144.4)
    * *Intent:* /* * Fragmentation reassembly. Each ILL has a hash table for * queuing packets undergoing reassembly...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1697 instances
* *State Mutation (weighted view):* 5490
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1658`, Structural Keywords (return/def/void/export) `structural_boundaries: 1116`, Calls & Signatures With Arguments `args: 315`, Function Declarations `func_start: 185`, Class / Struct Declarations `class_start: 44`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 154`, State Mutation `state_mutation: 2096`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 11`, Unreferenced Definitions `unreferenced_by_name: 63`
* *Architecture:* Public / Exported Surface `api: 135`, Imports & Includes `import: 89`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 28`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.021
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 172):` arp.h, cc.h, common.h, ilb_ip.h, ip.h, ip6.h, ip6_asp.h, ip_arp.h...
  * `Imported By (In-Degree: 40):` (Excluded from Brief to save tokens)

### `usr/src/uts/common/io/fibre-channel/ulp/fcp.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.198)
- **Top Global Matches:** file_cluster_6: 7.198, file_cluster_8: 10.588, file_cluster_4: 14.851
- **Magnitude:** 10042.7 | **LOC:** 16357 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 0.011; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.3%), Complexity Load (formerly Cognitive Load) (72.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fcp_port_ioctl` **(Many-Argument Workhorses)** (Impact: 331.7)
    * *Intent:* /* * called for ioctls on the transport's devctl interface, and the transport * has passed it to us ...
  * `fcp_complete_pkt` **(Many-Argument Workhorses)** (Impact: 139.1)
  * `fcp_send_scsi_ioctl` **(Many-Argument Workhorses)** (Impact: 138.9)
    * *Intent:* * * Returns: * 0 = OK * EAGAIN = See errno.h * EBUSY = See errno.h * EINTR = See errno.h * EINVAL = ...
  * `fcp_handle_devices` **(Many-Argument Workhorses)** (Impact: 138.9)
    * *Intent:* * * Argument: *pptr Fcp port structure. * *devlist Pointer to the first entry of a table * containin...
  * `fcp_setup_device_data_ioctl` **(Many-Argument Workhorses)** (Impact: 131.3)
    * *Intent:* * data = ioctl data * mode = See ioctl(9E) * * Output: * data = ioctl data * rval = return value - s...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1552 instances
* *State Mutation (weighted view):* 5054
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1612`, Structural Keywords (return/def/void/export) `structural_boundaries: 1769`, Calls & Signatures With Arguments `args: 589`, Function Declarations `func_start: 175`, Class / Struct Declarations `class_start: 341`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 93`, State Mutation `state_mutation: 1950`, FIXME / HACK Markers `fragile_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Immutability (const/readonly/final) `immutability_locks: 14`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 56):` byteorder.h, console.h, ctype.h, devctl.h, fc.h, fc_ulpif.h, fcpvar.h, file.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `usr/src/uts/common/io/bnxe/577xx/common/bnxe_clc.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.987)
- **Top Global Matches:** file_cluster_4: 6.987, file_cluster_6: 7.444, file_cluster_16: 13.943
- **Magnitude:** 9929.8 | **LOC:** 15674 | **CtrlFlow:** 15.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **27**; blast radius 0.019; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.2%), Guard Balance (formerly Safety Score) (67.7%)
- **Documentation Coverage:** 99.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `elink_set_led` **(Many-Argument Workhorses)** (Impact: 101.5)
  * `elink_link_update` **(Many-Argument Workhorses)** (Impact: 90.6)
    * *Intent:* /* The elink_link_update function should be called upon link * interrupt. * Link is considered up as...
  * `elink_populate_ext_phy` **(Many-Argument Workhorses)** (Impact: 89.1)
  * `elink_848x3_config_init` **(Many-Argument Workhorses)** (Impact: 83.2)
  * `elink_get_link_speed_duplex` **(Many-Argument Workhorses)** (Impact: 81.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1416 instances
* *State Mutation (weighted view):* 4547
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1720`, Structural Keywords (return/def/void/export) `structural_boundaries: 1635`, Calls & Signatures With Arguments `args: 436`, Function Declarations `func_start: 300`, Class / Struct Declarations `class_start: 451`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 1715`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Public / Exported Surface `api: 41`, Imports & Includes `import: 28`
* *Defense:* Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 90`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 15):` 57712_reg.h, aeu_inputs.h, inet.h, byteorder.h, bcmtype.h, bigmac_addresses.h, clc.h, clc_reg.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `usr/src/uts/common/io/comstar/port/qlt/qlt.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.119)
- **Top Global Matches:** file_cluster_6: 7.119, file_cluster_8: 12.856, file_cluster_4: 13.589
- **Magnitude:** 9736.68 | **LOC:** 10798 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 0.011; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `qlt_attach` **(Many-Argument Workhorses)** (Impact: 281.0)
  * `qlt_firmware_dump` **(Many-Argument Workhorses)** (Impact: 225.2)
    * *Intent:* /* * All QLT_FIRMWARE_* will mainly be handled in this function * It can not be called in interrupt ...
  * `qlt_ioctl` **(Many-Argument Workhorses)** (Impact: 191.2)
    * *Intent:* /* * All of these ioctls are unstable interfaces which are meant to be used * in a controlled lab en...
  * `qlt_isr` **(Many-Argument Workhorses)** (Impact: 158.6)
    * *Intent:* /* * **SHOULD ONLY BE CALLED FROM INTERRUPT CONTEXT. DO NOT CALL ELSEWHERE** */ /* ARGSUSED */
  * `qlt_msix_default_handler` **(Many-Argument Workhorses)** (Impact: 149.0)
    * *Intent:* /* * **SHOULD ONLY BE CALLED FROM INTERRUPT CONTEXT. DO NOT CALL ELSEWHERE** */ /* ARGSUSED */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1655 instances
* *State Mutation (weighted view):* 5965
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1317`, Structural Keywords (return/def/void/export) `structural_boundaries: 772`, Calls & Signatures With Arguments `args: 425`, Function Declarations `func_start: 137`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 200`, State Mutation `state_mutation: 2655`, Commented-Out Code `dead_code: 6`, FIXME / HACK Markers `fragile_debt: 15`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 68`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 132`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 45):` qlt.h, qlt_dma.h, qlt_ioctl.h, qlt_open.h, atomic.h, byteorder.h, conf.h, cred.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `usr/src/uts/common/io/fibre-channel/fca/qlc/ql_xioctl.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.371)
- **Top Global Matches:** file_cluster_8: 6.371, file_cluster_6: 12.71, file_cluster_4: 21.424
- **Magnitude:** 9661.4 | **LOC:** 10723 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **9**; blast radius 0.013; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ql_scsi_passthru` **(Many-Argument Workhorses)** (Impact: 308.0)
    * *Intent:* * ql_scsi_passthru * IOCTL SCSI passthrough. * * Input: * ha: adapter state pointer. * cmd: User spa...
  * `ql_setup_flash` **(Compute Cores)** (Impact: 176.0)
    * *Intent:* /* * ql_setup_flash * Gets the manufacturer and id number of the flash chip, and * sets up the size ...
  * `ql_sdm_ioctl` **(Many-Argument Workhorses)** (Impact: 145.5)
    * *Intent:* * arg: Pointer to EXT_IOCTL cmd data in application land. * mode: flags * * Returns: * 0: success * ...
  * `ql_process_flt` **(Many-Argument Workhorses)** (Impact: 122.4)
    * *Intent:* /* * ql_process_flt * Obtains flash addresses from flash layout table * * Input: * ha: adapter state...
  * `ql_xioctl` **(Many-Argument Workhorses)** (Impact: 119.7)
    * *Intent:* * arg: data type varies with request * mode: flags * cred_p: credentials pointer * rval_p: pointer t...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1834 instances
* *State Mutation (weighted view):* 5881
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1405`, Structural Keywords (return/def/void/export) `structural_boundaries: 906`, Calls & Signatures With Arguments `args: 286`, Function Declarations `func_start: 106`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 85`, State Mutation `state_mutation: 2213`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.013
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 31):` ql_api.h, ql_apps.h, ql_debug.h, ql_init.h, ql_iocb.h, ql_ioctl.h, ql_mbx.h, ql_nx.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `usr/src/lib/pkcs11/pkcs11_softtoken/common/softAttributeUtil.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 12.934)
- **Top Global Matches:** file_cluster_3: 12.934, file_cluster_8: 13.484, file_cluster_6: 25.588
- **Magnitude:** 9333.08 | **LOC:** 7094 | **CtrlFlow:** 31.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **16**; blast radius 0.017; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `soft_build_public_key_object` **(Many-Argument Workhorses)** (Impact: 1935.7)
    * *Intent:* * - Parse the object's template, and when an error is detected such as * invalid attribute type, inv...
  * `soft_build_private_key_object` **(Many-Argument Workhorses)** (Impact: 1861.9)
    * *Intent:* * - Parse the object's template, and when an error is detected such as * invalid attribute type, inv...
  * `soft_find_match_attrs` **(Many-Argument Workhorses)** (Impact: 583.8)
  * `soft_build_secret_key_object` **(Many-Argument Workhorses)** (Impact: 510.9)
    * *Intent:* * invalid attribute type, invalid attribute value, etc., return * with appropriate return value. * -...
  * `soft_get_private_key_attribute` **(Many-Argument Workhorses)** (Impact: 144.6)
    * *Intent:* /* * Get the value of a requested attribute of a Private Key Object. * * Rule: All the attributes in...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 11 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 771 instances
* *Async & Concurrency (weighted view):* 12
* *Manual Memory Allocation (weighted view):* 13
* *State Mutation (weighted view):* 2325
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1411`, Structural Keywords (return/def/void/export) `structural_boundaries: 858`, Calls & Signatures With Arguments `args: 275`, Function Declarations `func_start: 60`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 142`, State Mutation `state_mutation: 783`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 51`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 21):` aes_impl.h, arcfour.h, bignum.h, blowfish_impl.h, des_impl.h, rsa_impl.h, cryptoki.h, softCrypt.h...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `usr/src/uts/common/vm/seg_vn.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.536)
- **Top Global Matches:** file_cluster_3: 6.536, file_cluster_8: 19.625, file_cluster_6: 32.505
- **Magnitude:** 9119.16 | **LOC:** 10343 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **33**; blast radius 0.011; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `segvn_fault_vnodepages` **(Many-Argument Workhorses)** (Impact: 609.5)
  * `segvn_fault` **(Many-Argument Workhorses)** (Impact: 412.7)
    * *Intent:* * Call segvn_softunlock * Return * endif * Checking and set up work * If we will need some non-anony...
  * `segvn_faultpage` **(Many-Argument Workhorses)** (Impact: 330.1)
    * *Intent:* * Return * endif * If this is an anon page * Use anon_getpage to get the page * else * Find page in ...
  * `segvn_pagelock` **(Many-Argument Workhorses)** (Impact: 327.1)
    * *Intent:* * segment case reference count in pcache entry counts active locks from many * different segments so...
  * `segvn_lockop` **(Many-Argument Workhorses)** (Impact: 286.6)
    * *Intent:* * increment p_lckcnt by calling page_subclaim() which takes care of * availrmem accounting and p_lck...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1276 instances
* *State Mutation (weighted view):* 3933
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1346`, Structural Keywords (return/def/void/export) `structural_boundaries: 827`, Calls & Signatures With Arguments `args: 216`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 216`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 1381`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 32`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 33`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 60):` bitmap.h, callb.h, cmn_err.h, cred.h, debug.h, dumphdr.h, errno.h, kmem.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `usr/src/uts/common/fs/nfs/nfs4_srv.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.313)
- **Top Global Matches:** file_cluster_6: 7.313, file_cluster_8: 9.491, file_cluster_4: 15.376
- **Magnitude:** 8771.92 | **LOC:** 10505 | **CtrlFlow:** 21.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **46**; blast radius 0.015; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rfs4_op_rename` **(Many-Argument Workhorses)** (Impact: 222.9)
    * *Intent:* /* * rename: args: SAVED_FH: from directory, CURRENT_FH: target directory, * oldname and newname. * ...
  * `rfs4_createfile` **(Many-Argument Workhorses)** (Impact: 205.2)
  * `rfs4_op_lock` **(Many-Argument Workhorses)** (Impact: 177.5)
    * *Intent:* /*ARGSUSED*/
  * `rfs4_op_create` **(Many-Argument Workhorses)** (Impact: 173.2)
    * *Intent:* /* * nfsv4 create is used to create non-regular files. For regular files, * use nfsv4 open. */ /* AR...
  * `rfs4_op_open` **(Many-Argument Workhorses)** (Impact: 161.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1507 instances
* *State Mutation (weighted view):* 4653
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1244`, Structural Keywords (return/def/void/export) `structural_boundaries: 920`, Calls & Signatures With Arguments `args: 201`, Function Declarations `func_start: 124`, Class / Struct Declarations `class_start: 184`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 1639`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 15`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 66`, Imports & Includes `import: 46`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 94):` fs_reparse.h, common.h, ip.h, ip6.h, export.h, lm.h, nfs.h, nfs4.h...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `usr/src/uts/common/io/fibre-channel/fca/emlxs/emlxs_dfc.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.78)
- **Top Global Matches:** file_cluster_8: 9.78, file_cluster_6: 10.998, file_cluster_4: 18.837
- **Magnitude:** 8728.68 | **LOC:** 11112 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 0.012; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emlxs_dfc_send_mbox` **(Many-Argument Workhorses)** (Impact: 241.3)
    * *Intent:* } /* emlxs_dfc_set_diag() */ /*ARGSUSED*/
  * `emlxs_fcio_get_port_attrs` **(Many-Argument Workhorses)** (Impact: 147.7)
    * *Intent:* } /* emlxs_fcio_get_disc_port_attrs() */ /*ARGSUSED*/
  * `emlxs_fcio_get_disc_port_attrs` **(Many-Argument Workhorses)** (Impact: 143.0)
    * *Intent:* } /* emlxs_fcio_get_other_adapter_ports() */ /*ARGSUSED*/
  * `emlxs_fcio_get_adapter_port_attrs` **(Many-Argument Workhorses)** (Impact: 140.3)
  * `emlxs_send_menlo_cmd` **(Many-Argument Workhorses)** (Impact: 132.9)
    * *Intent:* } /* emlxs_dfc_send_menlo() */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1418 instances
* *State Mutation (weighted view):* 4858
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1268`, Structural Keywords (return/def/void/export) `structural_boundaries: 732`, Calls & Signatures With Arguments `args: 631`, Function Declarations `func_start: 109`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 271`, State Mutation `state_mutation: 2022`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 29):` emlxs.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `usr/src/uts/common/io/fibre-channel/fca/emlxs/emlxs_solaris.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.358)
- **Top Global Matches:** file_cluster_6: 7.358, file_cluster_8: 13.251, file_cluster_4: 13.509
- **Magnitude:** 8525.32 | **LOC:** 12434 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **3**; blast radius 0.024; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.0%), Complexity Load (formerly Cognitive Load) (72.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emlxs_fca_port_manage` **(Many-Argument Workhorses)** (Impact: 427.5)
    * *Intent:* } /* emlxs_fca_reset() */
  * `emlxs_fca_bind_port` **(Many-Argument Workhorses)** (Impact: 182.6)
    * *Intent:* /* * emlxs_fca_bind_port * * Arguments: * * dip: the dev_info pointer for the ddiinst * port_info: p...
  * `emlxs_fca_pkt_abort` **(Many-Argument Workhorses)** (Impact: 150.5)
    * *Intent:* } /* emlxs_ub_destroy() */ /*ARGSUSED*/
  * `emlxs_check_parm` **(Many-Argument Workhorses)** (Impact: 146.4)
    * *Intent:* } /* emlxs_get_props() */
  * `emlxs_send_els_rsp` **(Many-Argument Workhorses)** (Impact: 140.8)
    * *Intent:* } /* emlxs_send_els() */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1539 instances
* *State Mutation (weighted view):* 4928
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1335`, Structural Keywords (return/def/void/export) `structural_boundaries: 942`, Calls & Signatures With Arguments `args: 570`, Function Declarations `func_start: 123`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 207`, State Mutation `state_mutation: 1850`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 73`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 71`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 50):` emlxs.h, emlxs_version.h, modctl.h
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `usr/src/uts/common/os/streamio.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.185)
- **Top Global Matches:** file_cluster_3: 7.185, file_cluster_8: 19.362, file_cluster_6: 32.145
- **Magnitude:** 8420.88 | **LOC:** 8752 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **53**; blast radius 0.035; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `strioctl` **(Many-Argument Workhorses)** (Impact: 1654.1)
    * *Intent:* /* * ioctl for streams */
  * `kstrgetmsg` **(Many-Argument Workhorses)** (Impact: 437.0)
    * *Intent:* * Note that a NULL uiop implies that FNDELAY and FNONBLOCK are assumed * not enabled. * The timeout ...
  * `strgetmsg` **(Many-Argument Workhorses)** (Impact: 335.4)
    * *Intent:* /* * Get the next message from the read queue. If the message is * priority, STRPRI will have been s...
  * `strrput_nondata` **(Many-Argument Workhorses)** (Impact: 252.9)
  * `strdoioctl` **(Many-Argument Workhorses)** (Impact: 209.0)
    * *Intent:* * Send an ioctl message downstream and wait for acknowledgement. * flags may be set to either U_TO_K...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1219 instances
* *State Mutation (weighted view):* 3739
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1387`, Structural Keywords (return/def/void/export) `structural_boundaries: 690`, Calls & Signatures With Arguments `args: 222`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 89`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 50`, State Mutation `state_mutation: 1301`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 53`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 69):` audit.h, autoconf.h, cmn_err.h, cred.h, debug.h, dld.h, errno.h, file.h...
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `usr/src/uts/common/inet/ip/sadb.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.825)
- **Top Global Matches:** file_cluster_6: 7.825, file_cluster_4: 11.928, file_cluster_8: 15.852
- **Magnitude:** 8416.56 | **LOC:** 8129 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **42**; blast radius 0.012; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.8%), Guard Balance (formerly Safety Score) (83.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sadb_common_add` **(Many-Argument Workhorses)** (Impact: 1422.7)
    * *Intent:* * SAs can be "inbound", "outbound", or "both". The "primary" and "secondary" * hash bucket parameter...
  * `sadb_update_sa` **(Many-Argument Workhorses)** (Impact: 153.4)
    * *Intent:* /* * Common code to update an SA. */
  * `sadb_acquire` **(Many-Argument Workhorses)** (Impact: 136.2)
    * *Intent:* /* * For this mblk, insert a new acquire record. Assume bucket contains addrs * of all of the same l...
  * `sadb_sa2msg` **(Many-Argument Workhorses)** (Impact: 135.5)
    * *Intent:* /* * Given an original message header with sufficient space following it, and an * SA, construct a f...
  * `sadb_form_query` **(Many-Argument Workhorses)** (Impact: 130.9)
    * *Intent:* /* * Common function which extracts several PF_KEY extensions for ease of * SADB matching. * * XXX T...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1241 instances
* *State Mutation (weighted view):* 3989
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 967`, Structural Keywords (return/def/void/export) `structural_boundaries: 475`, Calls & Signatures With Arguments `args: 173`, Function Declarations `func_start: 118`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 152`, State Mutation `state_mutation: 1507`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 31`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Public / Exported Surface `api: 65`, Imports & Includes `import: 44`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 78):` common.h, ip.h, ip6.h, ip_if.h, ip_ire.h, ipclassifier.h, ipdrop.h, ipsec_impl.h...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `usr/src/cmd/cpio/cpio.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.376)
- **Top Global Matches:** file_cluster_8: 6.376, file_cluster_6: 15.506, file_cluster_3: 21.842
- **Magnitude:** 8095.48 | **LOC:** 9761 | **CtrlFlow:** 29.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **37**; blast radius 0.02; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.8%), Complexity Load (formerly Cognitive Load) (76.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setup` **(Many-Argument Workhorses)** (Impact: 186.2)
    * *Intent:* /* * setup: Perform setup and initialization functions. Parse the options * using getopt(3C), call c...
  * `gethdr` **(I/O & Config Routines)** (Impact: 183.9)
    * *Intent:* /* * gethdr: Get a header from the archive, validate it and check for the trailer. * Any user specif...
  * `openout` **(Compute Cores)** (Impact: 162.4)
    * *Intent:* /* * openout: Open files for output and set all necessary information. * If the u option is set (unc...
  * `rstfiles` **(Many-Argument Workhorses)** (Impact: 159.6)
    * *Intent:* /* * rstfiles: Perform final changes to the file. If the -u option is set, * and overwrite == U_OVER...
  * `verbose` **(Compute Cores)** (Impact: 138.1)
    * *Intent:* /* * verbose: For each file, print either the filename (-v) or a dot (-V). * If the -t option (table...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 1435 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 10
* *State Mutation (weighted view):* 4365
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1746`, Structural Keywords (return/def/void/export) `structural_boundaries: 1000`, Calls & Signatures With Arguments `args: 944`, Function Declarations `func_start: 111`, Class / Struct Declarations `class_start: 60`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 72`, Process Exit, Eval & Shell Execution `high_risk_execution: 12`, State Mutation `state_mutation: 1495`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 87`, Public / Exported Surface `api: 30`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 85`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 107):` aclutils.h, attr.h, cpio.h, ctype.h, dirent.h, errno.h, fcntl.h, fnmatch.h...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `usr/src/cmd/boot/bootadm/bootadm.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.14)
- **Top Global Matches:** file_cluster_6: 9.14, file_cluster_8: 10.721, file_cluster_4: 16.404
- **Magnitude:** 8068.86 | **LOC:** 10263 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **44**; blast radius 0.013; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_partition` **(Many-Argument Workhorses)** (Impact: 561.9)
  * `get_set_kernel` **(Many-Argument Workhorses)** (Impact: 159.9)
    * *Intent:* /* * If path is NULL, return the kernel (optnum == KERNEL_CMD) or arguments * (optnum == ARGS_CMD) i...
  * `line_parser` **(Many-Argument Workhorses)** (Impact: 140.8)
    * *Intent:* /* * A line in menu.lst looks like * [ ]*<cmd>[ \t=]*<arg>* */
  * `bam_menu` **(Many-Argument Workhorses)** (Impact: 124.6)
  * `find_boot_entry` **(Many-Argument Workhorses)** (Impact: 124.3)
    * *Intent:* /* * look for matching bootadm entry with specified parameters * Here are the rules (based on existi...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 1194 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 3652
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1348`, Structural Keywords (return/def/void/export) `structural_boundaries: 1121`, Calls & Signatures With Arguments `args: 373`, Function Declarations `func_start: 166`, Class / Struct Declarations `class_start: 75`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 1264`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 107`, Public / Exported Surface `api: 44`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 232`, Immutability (const/readonly/final) `immutability_locks: 98`, Resource Cleanup (close/free/dispose) `cleanup: 205`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.013
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 114):` alloca.h, bootadm.h, ctype.h, deflt.h, device_info.h, dirent.h, errno.h, fcntl.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `usr/src/lib/libm/i386/src/expl.S` (ASSEMBLY) | Magnitude: 24.74 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 76), Pointers & Addressing (pointers: 22), Calls & Signatures With Arguments (args: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 12)
- `usr/src/lib/libc/port/gen/getpwnam.c` (C) | Magnitude: 24.5 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 20), Tab Indentation (indent_tabs: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Calls & Signatures With Arguments (args: 6)
- `usr/src/uts/sparc/v9/ml/lock_prim.S` (ASSEMBLY) | Magnitude: 75.84 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 346), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Pointers & Addressing (pointers: 45), Async & Concurrency (concurrency: 25)
- `usr/src/tools/smatch/src/smatch_start_states.c` (C) | Magnitude: 0.02 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Pointers & Addressing (pointers: 14), Tab Indentation (indent_tabs: 12), Private Scope (private/static/_name) (encapsulation: 7)
- `usr/src/lib/libnsl/nss/gethostent6.c` (C) | Magnitude: 23.42 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 20), Tab Indentation (indent_tabs: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 10), State Mutation (state_mutation: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `usr/src/cmd/sendmail/db/xa/xa_db.c` (C) | Magnitude: 140.8 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 142), Pointers & Addressing (pointers: 129), State Mutation (state_mutation: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 26)
- `usr/src/lib/krb5/kadm5/srv/server_kdb.c` (C) | Magnitude: 224.92 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 93), Space Indentation (indent_spaces: 91), Tab Indentation (indent_tabs: 57), State Mutation (state_mutation: 41)
- `usr/src/uts/sun4u/cpu/spitfire_kdi.c` (C) | Magnitude: 62.46 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Pointers & Addressing (pointers: 16), State Mutation (state_mutation: 15)
- `usr/src/uts/common/fs/sockfs/sodirect.h` (C) | Magnitude: 26.74 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 23), Public / Exported Surface (api: 11), Calls & Signatures With Arguments (args: 9), Pointers & Addressing (pointers: 9)
- `usr/src/common/smbios/mktables.sh` (SHELL) | Magnitude: 33.08 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 25), Tab Indentation (indent_tabs: 14), State Mutation (state_mutation: 6), Variable Declarations (core_var_decl: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `usr/src/cmd/perl/contrib/Sun/Solaris/Task/pod/Task.pod` (PERL) | Magnitude: 0.16 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Decorators, Annotations & Attributes (decorators: 7), Bitwise Operations (bitwise_ops: 7), Branches & Conditionals (branch: 5), File & Network I/O (io: 4)
- `usr/src/lib/libslp/javalib/com/sun/slp/ServiceLocationAttributeDescriptor.java` (JAVA) | Magnitude: 22.28 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Public / Exported Surface (api: 11), Documentation Blocks (doc: 11), Calls & Signatures With Arguments (args: 10), Function Declarations (func_start: 10)
- `usr/src/lib/libdtrace_jni/java/src/org/opensolaris/os/dtrace/AggregationValue.java` (JAVA) | Magnitude: 3.18 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 2), Documentation Blocks (doc: 2), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `usr/src/cmd/dtrace/test/tst/common/usdt/tst.include.ksh` (SHELL) | Magnitude: 11.5 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4), Tab Indentation (indent_tabs: 4), File & Network I/O (io: 3)
- `usr/src/test/zfs-tests/tests/functional/refreserv/refreserv_raidz.ksh` (SHELL) | Magnitude: 57.66 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 37), Variable Declarations (core_var_decl: 21), snake_case Names (design_snake_case: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 16)
- `usr/src/cmd/dtrace/test/tst/common/pid/tst.provregex1.ksh` (SHELL) | Magnitude: 18.82 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Tab Indentation (indent_tabs: 10), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 7), File & Network I/O (io: 7)
- `usr/src/head/iso/stdlib_iso.h` (CPP) | Magnitude: 5.44 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 45), Preprocessor Directives & Macros (macros: 39), Pointers & Addressing (pointers: 35), Calls & Signatures With Arguments (args: 33)
- `usr/src/contrib/ast/src/cmd/ksh93/tests/arrays.sh` (SHELL) | Magnitude: 4.48 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 406), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 99), Short-Circuit Boolean Operators (short_circuit: 98), State Mutation (state_mutation: 95)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `usr/src/lib/libproc/common/pr_door.c` (C) | Magnitude: 68.12 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 47), State Mutation (state_mutation: 37), Pointers & Addressing (pointers: 36), Imports & Includes (import: 5)
- `usr/src/lib/libxcurses/src/libc/xcurses/wmove.c` (C) | Magnitude: 18.2 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 6), Pointers & Addressing (pointers: 5), Preprocessor Directives & Macros (macros: 4), Short-Circuit Boolean Operators (short_circuit: 3)
- `usr/src/test/os-tests/tests/signalfd/multipoll.c` (C) | Magnitude: 8.54 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 28), Imports & Includes (import: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 4)
- `usr/src/cmd/fs.d/smbclnt/smbutil/view.c` (C) | Magnitude: 83.8 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 68), Branches & Conditionals (branch: 15), State Mutation (state_mutation: 14), Variable Declarations (core_var_decl: 13)
- `usr/src/cmd/oamuser/user/isbusy.c` (C) | Magnitude: 12.04 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 7), Pointers & Addressing (pointers: 5), Imports & Includes (import: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `usr/src/uts/sun4u/opl/io/oplpanel/oplpanel.c` (C) | Magnitude: 120.8 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 168), Pointers & Addressing (pointers: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Calls & Signatures With Arguments (args: 27)
- `usr/src/contrib/ast/src/lib/libast/comp/nftw.c` (C) | Magnitude: 0.42 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Pointers & Addressing (pointers: 14), State Mutation (state_mutation: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 8)
- `usr/src/cmd/mdb/common/kmdb/kmdb_promio.c` (C) | Magnitude: 82.64 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 93), Pointers & Addressing (pointers: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Branches & Conditionals (branch: 18)
- `usr/src/uts/intel/io/vmm/io/iommu.c` (C) | Magnitude: 121.12 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 114), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Pointers & Addressing (pointers: 37), Branches & Conditionals (branch: 20)
- `usr/src/uts/sun4/io/efcode/fcode.c` (C) | Magnitude: 462.48 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 418), Pointers & Addressing (pointers: 246), Structural Keywords (return/def/void/export) (structural_boundaries: 121), State Mutation (state_mutation: 83)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `usr/src/lib/libc/port/sys/chmod.c` (C) | Magnitude: 10.54 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 9), Preprocessor Directives & Macros (macros: 8), Imports & Includes (import: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `usr/src/lib/libm/common/R/coshf.c` (C) | Magnitude: 19.96 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 13), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 5), State Mutation (state_mutation: 4)
- `usr/src/tools/smatch/src/validation/vla-sizeof-ice.c` (C) | Magnitude: 0.0 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 3), Preprocessor Directives & Macros (macros: 3), Explicit Casts & Conversions (explicit_casts: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `usr/src/lib/libc/port/sys/mkdir.c` (C) | Magnitude: 6.78 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 6), Imports & Includes (import: 4), Preprocessor Directives & Macros (macros: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `usr/src/lib/libc/port/sys/rename.c` (C) | Magnitude: 7.1 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 6), Imports & Includes (import: 5), Preprocessor Directives & Macros (macros: 4), Pointers & Addressing (pointers: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `usr/src/cmd/sort/Makefile` (MAKEFILE) | Magnitude: 25.56 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 15), UPPER_CASE Names (design_upper_case: 15)
- `usr/src/tools/smatch/src/validation/builtin-args-checking.c` (C) | Magnitude: 0.02 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 16), State Mutation (state_mutation: 12), Bitwise Operations (bitwise_ops: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `usr/src/tools/smatch/src/ast-view.h` (C) | Magnitude: 0.01 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Imports & Includes (import: 2), Calls & Signatures With Arguments (args: 1), Public / Exported Surface (api: 1)
- `usr/src/test/libc-tests/tests/posix_memalign.c` (C) | Magnitude: 21.06 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Pointers & Addressing (pointers: 9), Variable Declarations (core_var_decl: 8)
- `usr/src/lib/libc/sparc/gen/strncmp.S` (ASSEMBLY) | Magnitude: 55.34 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 202), Structural Keywords (return/def/void/export) (structural_boundaries: 60), State Mutation (state_mutation: 20), Pointers & Addressing (pointers: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_3
- `usr/src/contrib/ast/src/lib/libast/misc/optget.c` (C) | Magnitude: 99.12 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 4914), Branches & Conditionals (branch: 1587), State Mutation (state_mutation: 1567), Pointers & Addressing (pointers: 883)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `usr/src/uts/common/io/pciex/hotplug/pcie_hp.c` (C) | Magnitude: 803.08 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 575), Pointers & Addressing (pointers: 236), Branches & Conditionals (branch: 154), Structural Keywords (return/def/void/export) (structural_boundaries: 130)
- `usr/src/cmd/backup/dump/dumpfstab.c` (C) | Magnitude: 220.68 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 166), Structural Keywords (return/def/void/export) (structural_boundaries: 82), Pointers & Addressing (pointers: 80), Branches & Conditionals (branch: 41)
- `usr/src/uts/common/inet/ip/spdsock.c` (C) | Magnitude: 2787.14 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 2115), Pointers & Addressing (pointers: 1375), State Mutation (state_mutation: 548), Branches & Conditionals (branch: 443)
- `usr/src/cmd/ndmpd/ndmp/ndmpd_tar.c` (C) | Magnitude: 1386.06 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1040), Pointers & Addressing (pointers: 575), State Mutation (state_mutation: 248), Branches & Conditionals (branch: 227)
- `usr/src/cmd/ctwatch/ctwatch.c` (C) | Magnitude: 253.48 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 174), Branches & Conditionals (branch: 48), State Mutation (state_mutation: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 43)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `usr/src/lib/libdtrace_jni/java/src/org/opensolaris/os/dtrace/LogLinearDistribution.java` (JAVA) | Magnitude: 130.52 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 134), Variable Declarations (core_var_decl: 38), State Mutation (state_mutation: 29), snake_case Names (design_snake_case: 26)
- `usr/src/lib/libdtrace_jni/java/src/org/opensolaris/os/dtrace/ProbeData.java` (JAVA) | Magnitude: 440.76 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 215), Space Indentation (indent_spaces: 159), Structural Keywords (return/def/void/export) (structural_boundaries: 121), Variable Declarations (core_var_decl: 121)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `usr/src/cmd/fs.d/fsck.c` (C) | Magnitude: 833.38 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 603), Branches & Conditionals (branch: 161), State Mutation (state_mutation: 145), Pointers & Addressing (pointers: 140)
- `usr/src/cmd/cmd-inet/lib/nwamd/ncu.c` (C) | Magnitude: 1255.08 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1099), Pointers & Addressing (pointers: 463), Branches & Conditionals (branch: 279), State Mutation (state_mutation: 196)
- `usr/src/tools/smatch/src/smatch_ranges.c` (C) | Magnitude: 2.45 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1478), Pointers & Addressing (pointers: 667), Structural Keywords (return/def/void/export) (structural_boundaries: 595), Branches & Conditionals (branch: 428)
- `usr/src/lib/libzutil/common/zutil_import.c` (C) | Magnitude: 1288.86 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 791), Pointers & Addressing (pointers: 350), State Mutation (state_mutation: 224), Branches & Conditionals (branch: 187)
- `usr/src/cmd/audio/utilities/filehdr.c` (C) | Magnitude: 1023.96 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 715), Pointers & Addressing (pointers: 275), Branches & Conditionals (branch: 183), State Mutation (state_mutation: 179)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `usr/src/cmd/sgs/link_audit/common/mach.h` (C) | Magnitude: 16.82 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 34), Pointers & Addressing (pointers: 26), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 24), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 8)
- `usr/src/lib/libpkg/common/pkgstr.c` (C) | Magnitude: 399.8 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 356), Pointers & Addressing (pointers: 118), Explicit Casts & Conversions (explicit_casts: 90), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 79)
- `usr/src/cmd/sgs/nm/sparcv9/Makefile` (MAKEFILE) | Magnitude: 10.44 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 8), UPPER_CASE Names (design_upper_case: 8), Tab Indentation (indent_tabs: 6)
- `usr/src/lib/libsip/common/sip_hdrs_ui.c` (C) | Magnitude: 1300.9 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 763), Pointers & Addressing (pointers: 438), Structural Keywords (return/def/void/export) (structural_boundaries: 208), State Mutation (state_mutation: 197)
- `usr/src/cmd/abi/appcert/etc/Makefile` (MAKEFILE) | Magnitude: 19.7 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Public / Exported Surface (api: 9), Tab Indentation (indent_tabs: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Function Declarations (func_start: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_8
- `usr/src/cmd/cmd-inet/lib/ipmgmtd/ipmgmt_persist.c` (C) | Magnitude: 1933.44 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1060), Pointers & Addressing (pointers: 567), Branches & Conditionals (branch: 332), State Mutation (state_mutation: 277)
- `usr/src/cmd/awk_xpg4/awk1.c` (C) | Magnitude: 1839.8 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1071), State Mutation (state_mutation: 387), Branches & Conditionals (branch: 351), Pointers & Addressing (pointers: 250)
- `usr/src/lib/libkmf/libkmf/common/certop.c` (C) | Magnitude: 2925.64 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_3`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1792), Pointers & Addressing (pointers: 637), Branches & Conditionals (branch: 464), State Mutation (state_mutation: 457)
- `usr/src/cmd/krb5/krb5kdc/kdc_preauth.c` (C) | Magnitude: 2410.98 | Delta: **0.152** (centroid distance) | Secondary Pull: `file_cluster_3`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 652), Space Indentation (indent_spaces: 609), Tab Indentation (indent_tabs: 557), State Mutation (state_mutation: 430)
- `usr/src/uts/common/io/fibre-channel/fca/emlxs/emlxs_dhchap.c` (C) | Magnitude: 7202.08 | Delta: **0.16** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 4808), Pointers & Addressing (pointers: 3241), State Mutation (state_mutation: 1343), Branches & Conditionals (branch: 1067)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `usr/src/uts/i86pc/io/acpi/acpidev/acpidev_device.c` (C) | Magnitude: 88.78 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 126), Pointers & Addressing (pointers: 34), Branches & Conditionals (branch: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 16)
- `usr/src/contrib/ast/src/lib/libast/dir/opendir.c` (C) | Magnitude: 0.54 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 26), Preprocessor Directives & Macros (macros: 11), Branches & Conditionals (branch: 9), State Mutation (state_mutation: 9)
- `usr/src/test/nvme-tests/tests/ioctl/basic-get-log.c` (C) | Magnitude: 55.08 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 44), Pointers & Addressing (pointers: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 16), State Mutation (state_mutation: 10)
- `usr/src/lib/libcurses/screen/delscreen.c` (C) | Magnitude: 18.86 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 23), Tab Indentation (indent_tabs: 23), Branches & Conditionals (branch: 10), Explicit Casts & Conversions (explicit_casts: 8)
- `usr/src/lib/libxcurses2/src/libc/xcurses/ptrmove.c` (C) | Magnitude: 36.08 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Pointers & Addressing (pointers: 7), Branches & Conditionals (branch: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `usr/src/cmd/nvmeadm/nvmeadm_field.c` -> Churn: **74.2%** | Cog Load: 67.3617% | Debt: 8.818%
- `usr/src/cmd/bhyve/common/pci_virtio_scsi.c` -> Churn: **59.96%** | Cog Load: 78.7918% | Debt: 7.9619%
- `usr/src/cmd/nvmeadm/nvmeadm.c` -> Churn: **58.83%** | Cog Load: 55.03% | Debt: 8.1329%
- `usr/src/cmd/mv/mv.c` -> Churn: **57.94%** | Cog Load: 82.5404% | Debt: 7.996%
- `usr/src/boot/efi/loader/arch/amd64/trap.c` -> Churn: **55.28%** | Cog Load: 93.7555% | Debt: 9.6551%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `usr/src/cmd/zfs/zfs_main.c` -> **Matthew Ahrens** (100.0% isolated ownership) | Magnitude: 6597.74
- `usr/src/uts/common/fs/sockfs/socktpi.c` -> **Dan McDonald** (100.0% isolated ownership) | Magnitude: 5169.96
- `usr/src/uts/intel/os/cpuid.c` -> **Andy Fiddaman** (100.0% isolated ownership) | Magnitude: 4983.28
- `usr/src/uts/common/fs/zfs/zfs_ioctl.c` -> **Matthew Ahrens** (100.0% isolated ownership) | Magnitude: 4711.74
- `usr/src/uts/common/io/ixgbe/ixgbe_main.c` -> **Robert Mustacchi** (100.0% isolated ownership) | Magnitude: 4329.92

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `usr/src/grub/grub-0.97/stage2/char_io.c` -> **Severity: 1508.2** (Blast Radius: 15.082 * Doc Risk: 100.0%)
- `usr/src/uts/common/krtld/bootrd.c` -> **Severity: 608.2** (Blast Radius: 6.082 * Doc Risk: 100.0%)
- `usr/src/grub/grub-0.97/netboot/misc.c` -> **Severity: 592.0** (Blast Radius: 5.92 * Doc Risk: 100.0%)
- `usr/src/contrib/ast/src/cmd/ksh93/tests/grep.sh` -> **Severity: 403.1** (Blast Radius: 4.031 * Doc Risk: 100.0%)
- `usr/src/uts/Makefile.uts` -> **Severity: 398.9** (Blast Radius: 3.989 * Doc Risk: 100.0%)

- **Mainframe skeleton completeness:** n/a (no channel has facts) (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: none.

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 56266 literal sites + 2227 sites through wrappers = 58493
- **`memory_alloc`:** 13209 literal sites + 12279 sites through wrappers = 25488
- **`panics_and_aborts`:** 14322 literal sites + 1656 sites through wrappers = 15978

- `malloc` (macro, memory_alloc, primitive): 6838 call sites in 2424 files -- `usr/src/boot/libsa/stand.h`
- `realloc` (macro, memory_alloc, primitive): 947 call sites in 598 files -- `usr/src/boot/libsa/stand.h`
- `MALLOC` (macro, memory_alloc, primitive): 295 call sites in 67 files -- `usr/src/cmd/audio/include/libaudio_impl.h`
- `newof` (macro, memory_alloc, primitive): 263 call sites in 115 files -- `usr/src/contrib/ast/src/cmd/INIT/mamake.c`
- `MGET` (macro, memory_alloc, via smb_mbuf_alloc): 155 call sites in 9 files -- `usr/src/cmd/audio/audioconvert/convert.h`
- `MKERROR` (macro, memory_alloc, primitive): 124 call sites in 9 files -- `usr/src/lib/libsldap/common/ns_internal.h`
- `ea_attach_item` (function, memory_alloc, via ea_alloc_item): 124 call sites in 3 files -- `usr/src/uts/common/os/exacct.c`
- `ndmp_malloc` (function, memory_alloc, primitive): 115 call sites in 21 files -- `usr/src/cmd/ndmpd/ndmp/ndmpd_comm.c`
- `test_fail_errno` (function, debug_prints, primitive): 109 call sites in 28 files -- `usr/src/test/bhyve-tests/tests/common/in_guest.c`
- `alloc_field` (macro, memory_alloc, primitive): 76 call sites in 2 files -- `usr/src/lib/gss_mechs/mech_krb5/krb5/asn.1/asn1_k_decode.c`
- `ALLOC` (macro, memory_alloc, primitive): 69 call sites in 15 files -- `usr/src/cmd/cmd-inet/usr.bin/rdist/defs.h`
- `unknown_error` (function, debug_prints, primitive): 68 call sites in 5 files -- `usr/src/cmd/hal/tools/hal-storage-shared.c`
*(+1412 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1385220 call pairs -- scoped 18.0%, unique 47.1%, ambiguous 7.6%, external 27.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 1335610 | 17.9% | 48.4% | 7.4% | 26.2% |
| shell | 25407 | 17.7% | 6.0% | 4.2% | 72.1% |
| cpp | 8872 | 22.5% | 21.2% | 26.1% | 30.2% |
| java | 7167 | 39.3% | 4.4% | 15.3% | 40.9% |
| yacc | 3029 | 0.4% | 48.4% | 29.1% | 22.1% |
| perl | 2688 | 22.7% | 0.0% | 0.7% | 76.7% |
| python | 1453 | 25.5% | 0.0% | 6.3% | 68.3% |
| m4 | 480 | 46.9% | 0.6% | 0.0% | 52.5% |
| assembly | 395 | 15.9% | 18.2% | 32.9% | 32.9% |
| tcl | 119 | 5.0% | 0.0% | 0.0% | 95.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 23274 source files by call graph, 7413 headers by include count, 6533 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `usr/src/grub/grub-0.97/stage2/char_io.c` | 8555 | 38936 | 57960 |
| `usr/src/grub/grub-0.97/netboot/misc.c` | 4325 (+7 possible) | 17504 | 31098 |
| `usr/src/uts/common/krtld/bootrd.c` | 3653 (+1187 possible) | 15234 | 17014 |
| `usr/src/lib/libc/port/threads/synch.c` | 2418 (+3 possible) | 17668 | 24741 |
| `usr/src/lib/libfakekernel/common/mutex.c` | 2292 | 19749 | 33417 |

| Header | Files that include it |
|---|---|
| `usr/src/ucbhead/sys/types.h` | 7388 |
| `usr/src/boot/sys/sys/types.h` | 7387 |
| `usr/src/uts/common/sys/types.h` | 7387 |
| `usr/src/compat/bhyve/sys/types.h` | 7386 |
| `usr/src/boot/include/stdlib.h` | 4788 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| FEATURE | 106 | 159 | 0 |
| glib | 91 | 722 | 144 |
| coretext | 85 | 238 | 56 |
| curses.ext | 36 | 36 | 0 |
| openssl | 33 | 717 | 259 |
| smbsrv | 23 | 24 | 0 |
| zlib | 21 | 21 | 0 |
| e.def | 8 | 8 | 0 |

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
