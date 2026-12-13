# ARCHITECTURAL_BRIEF: reactos
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/reactos/reactos.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 16083 analyzed artifact(s), 5386858 LOC.
- **Load-bearing artifact:** `boot/armllb/crtsupp.c` -- 3445 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `sdk/lib/drivers/wdf/shared/inc/private/common/fxmin.hpp` -- pulls in 151 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `base/setup/reactos/treelist.c` at magnitude 17414.08 (structural weight, not risk).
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
| Total Artifacts | 28403 |
| Analyzed Artifacts (Scanned) | 16083 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 12320 |
| Total LOC | 5386858 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 56.6% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5569 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0485 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 21.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 882 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 11227 | 4596983 | 69.8% |
| CPP | 2849 | 730427 | 17.7% |
| PLAINTEXT | 1467 | 0 | 9.1% |
| ASSEMBLY | 328 | 27750 | 2.0% |
| XML | 58 | 0 | 0.4% |
| MAKEFILE | 26 | 716 | 0.2% |
| MARKDOWN | 23 | 0 | 0.1% |
| BATCH | 20 | 1840 | 0.1% |
| YACC | 19 | 16599 | 0.1% |
| HTML | 14 | 983 | 0.1% |
| SHELL | 11 | 329 | 0.1% |
| JAVASCRIPT | 11 | 7222 | 0.1% |
| PYTHON | 10 | 2316 | 0.1% |
| YAML | 9 | 443 | 0.1% |
| CSHARP | 3 | 62 | 0.0% |
| PERL | 2 | 1078 | 0.0% |
| RUST | 2 | 48 | 0.0% |
| OBJECTIVE-C | 2 | 14 | 0.0% |
| M4 | 1 | 1 | 0.0% |
| CSS | 1 | 47 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 231 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 15843 |
| cp1252 | cp1252-fallback | 227 |
| utf-8 | bom | 9 |
| latin-1 | latin-1-fallback | 4 |

> 2 guessed file(s) read as double-byte text that decodes strictly as shift_jis: if that is the estate's code page, rescan with `--source-encoding shift_jis` (or the right one of those). E.g. `base/setup/usetup/lang/ja-JP.h`, `base/setup/usetup/lang/uk-UA.h`.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 25%, Data / Markup / Trivial 16%, Many-Argument Workhorses Files 15%, Large Core Modules (3) 11%, Parameter Forwarders Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 14593 | 90.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1490 | 9.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 12320*

**Composition by Extension & Reason:**
- `.rc`: 5033x Excluded (Unsupported Extension: '.rc'), 93x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (ignored directory: 3rdparty)
- `.bmp`: 1298x Excluded (Explicitly Denied Extension: '.bmp'), 1x Excluded (Explicitly Denied Extension: '.BMP')
- `.c`: 639x Excluded (ignored directory: 3rdparty), 333x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 59x Excluded (Machine-Generated Source Code Signature: 13 LOC)
- `.ico`: 833x Excluded (Explicitly Denied Extension: '.ico')
- `.h`: 457x Excluded (ignored directory: 3rdparty), 222x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 11x Excluded (ignored directory: debug)
- `.spec`: 557x Excluded (Unsupported Extension: '.spec'), 10x Excluded (ignored directory: 3rdparty), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 138x Unsupported Format (.undeterminable), 123x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 64x Excluded (ignored directory: 3rdparty)
- `.idl`: 330x Excluded (Unsupported Extension: '.idl')
- `.cpp`: 243x Excluded (ignored directory: 3rdparty), 31x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Embedded Hex Payload: 768 hex tokens in 746 LOC)
- `.txt`: 88x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 36x Excluded (ignored directory: 3rdparty), 22x Excluded (Embedded Hex Payload: 1218 hex tokens in 621 LOC)
- `.rgs`: 177x Excluded (Unsupported Extension: '.rgs')
- `.mak`: 171x Excluded (ignored directory: 3rdparty)
- `.nls`: 162x Excluded (Unsupported Extension: '.nls')
- `.inf`: 110x Excluded (Unsupported Extension: '.inf'), 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ttf`: 62x Excluded (Explicitly Denied Extension: '.ttf')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 28.3 | 11.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 97.9 | 39.3 | 54.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 27.6 | 11.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 28.4 | 2.4 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 15.3 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 50.7 | 53.3 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 1.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 20.9 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 89.8 | 1.2 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 64.3 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 61.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 27434 | 3412 | 3 | `base/applications/network/telnet/src/tcharmap.cpp` |
| cleanup | 5373 | 799 | 0 | `dll/win32/msi/action.c` |
| guards | 204075 | 7587 | 29 | `dll/win32/wbemprox/builtin.c` |
| danger | 28477 | 3160 | 3 | `sdk/include/reactos/msgdump.h` |
| concurrency | 10931 | 1156 | 0 | `modules/rostests/winetests/kernel32/sync.c` |
| connectivity | 147571 | 10338 | 21 | `sdk/include/wine/winternl.h` |
| io | 2332 | 352 | 0 | `modules/rostests/winetests/msvcrt/file.c` |
| crypto | 0 | 0 | 0 | - |
| ipc | 1515 | 120 | 0 | `dll/win32/winhttp/request.c` |
| time | 282 | 66 | 0 | `modules/rostests/winetests/jscript/api.js` |
| serialization | 12 | 4 | 0 | `modules/rostests/winetests/jscript/api.js` |
| regex | 242 | 19 | 0 | `modules/rostests/winetests/jscript/regexp.js` |
| events | 514 | 121 | 0 | `modules/rostests/winetests/mshtml/dom.c` |
| tests | 3944 | 209 | 0 | `modules/rostests/apitests/ntdll/RtlLocale.c` |
| docs | 19580 | 1483 | 0 | `sdk/include/reactos/x86x64/Intel/ArchitecturalMsr.h` |
| debt | 30764 | 4132 | 4 | `dll/win32/dbgeng/dbgeng.c` |
| mutation | 1223502 | 9513 | 195 | `modules/rostests/winetests/msxml3/domdoc.c` |
| dead_code | 53059 | 7675 | 8 | `modules/rosapps/applications/net/tsclient/porting-tools/rdesktop-core-tester/activex.cpp` |
| credential | 206 | 69 | 0 | `modules/rostests/winetests/msi/action.c` |
| threat | 439 | 48 | 0 | `modules/rostests/apitests/kernel32/MultiByteToWideChar.c` |
| ml_ai | 4100 | 419 | 0 | `sdk/include/vcruntime/xmmintrin.h` |
| ui | 321 | 96 | 0 | `modules/rostests/winetests/jscript/api.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `modules/rostests/winetests/msvcrt/file.c` (Hits: 288)
- `modules/rostests/winetests/ws2_32/sock.c` (Hits: 186)
- `modules/rostests/winetests/wininet/http.c` (Hits: 102)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **crtsupp.c** (`boot/armllb/crtsupp.c`) — 3445 inbound connections
2. **string.c** (`dll/win32/msvcrt/string.c`) — 2731 inbound connections
3. **trace.c** (`modules/rosapps/templates/dialog/trace.c`) — 2431 inbound connections
4. **wcs.c** (`dll/win32/msvcrt/wcs.c`) — 1929 inbound connections
5. **file.c** (`dll/win32/msvcrt/file.c`) — 1885 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **fxmin.hpp** (`sdk/lib/drivers/wdf/shared/inc/private/common/fxmin.hpp`) — 151 outbound dependencies
2. **muilanguages.h** (`base/setup/lib/muilanguages.h`) — 136 outbound dependencies
3. **fx.hpp** (`sdk/lib/drivers/wdf/kmdf/inc/private/fx.hpp`) — 117 outbound dependencies
4. **precomp.h** (`dll/win32/shell32/precomp.h`) — 87 outbound dependencies
5. **win32kp.h** (`win32ss/win32kp.h`) — 76 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `TreeListProc` **(Many-Argument Workhorses)** (@ `base/setup/reactos/treelist.c`) -> Impact: **1473.9** | LOC: 2645
  * *Intent:* //***************************************************************************** //* //* TreeListProc //* //*******************************************...
- `EDIT_EM_ReplaceSel` **(Many-Argument Workhorses)** (@ `dll/win32/comctl32/edit.c`) -> Impact: **1453.3** | LOC: 2344
  * *Intent:* /********************************************************************* * * EM_REPLACESEL * * FIXME: handle ES_NUMBER and ES_OEMCONVERT here * */
- `Ext2NtStatusToString` **(Compute Cores)** (@ `drivers/filesystems/ext2/src/debug.c`) -> Impact: **1396.3** | LOC: 1847
- `Ext2StatusToString` **(Compute Cores)** (@ `sdk/lib/fslib/ext2lib/Disk.c`) -> Impact: **1350.3** | LOC: 927
  * *Intent:* /* FUNCTIONS *************************************************************/
- `CreateProcessInternalW` **(Many-Argument Workhorses)** (@ `dll/win32/kernel32/client/proc.c`) -> Impact: **1239.0** | LOC: 2353
  * *Intent:* /* * @implemented */
- `main` **(Many-Argument Workhorses)** (@ `sdk/tools/mkisofs/schilytools/mkisofs/mkisofs.c`) -> Impact: **1031.0** | LOC: 1984
- `recv_udp` **(Many-Argument Workhorses)** (@ `drivers/network/tcpip/lwip/src/api/api_msg.c`) -> Impact: **952.9** | LOC: 1961
  * *Intent:* /** * Receive callback function for UDP netconns. * Posts the packet to conn->recvmbox or deletes it on memory error. * * @see udp.h (struct udp_pcb.r...
- `AtapiDmaInit` **(Many-Argument Workhorses)** (@ `drivers/storage/ide/uniata/id_dma.cpp`) -> Impact: **934.4** | LOC: 1384
- `shader_get_registers_used` **(Many-Argument Workhorses)** (@ `dll/directx/wine/wined3d/shader.c`) -> Impact: **912.3** | LOC: 836
  * *Intent:* /* Note that this does not count the loop register as an address register. */
- `insert_file_entry` **(Many-Argument Workhorses)** (@ `sdk/tools/mkisofs/schilytools/mkisofs/tree.c`) -> Impact: **844.4** | LOC: 1555
  * *Intent:* /* * Function: insert_file_entry * * Purpose: Insert one entry into our directory node. * * Note: * This function inserts a single entry into the dire...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `drivers/filesystems/btrfs` | 44 | 74079.88 | 56.4% | 18.79% |
| `dll/win32/comctl32` | 43 | 70796.06 | 62.43% | 30.25% |
| `dll/directx/wine/wined3d` | 32 | 61084.42 | 58.02% | 51.73% |
| `win32ss/user/ntuser` | 95 | 56051.3 | 38.88% | 35.13% |
| `dll/win32/msvcrt` | 50 | 52755.47 | 49.89% | 55.53% |
| `dll/opengl/mesa` | 115 | 51348.26 | 33.08% | 20.82% |
| `dll/win32/msi` | 47 | 48277.84 | 61.74% | 30.86% |
| `dll/win32/crypt32` | 28 | 38767.6 | 57.85% | 38.25% |
| `dll/win32/kernelbase/wine` | 19 | 38707.48 | 63.79% | 71.47% |
| `dll/win32/mshtml` | 83 | 38368.64 | 38.56% | 75.54% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `base/applications/mspaint/miniature.cpp` -> **100.0%** Exposure
- `base/ctf/msctf/context.cpp` -> **100.0%** Exposure
- `base/ctf/msctf/displayattributemgr.cpp` -> **100.0%** Exposure
- `base/ctf/msctf/langbarmgr.cpp` -> **100.0%** Exposure
- `base/ctf/msctf/range.cpp` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `sdk/lib/ucrt/string/amd64/strncat.s` -> **100.0%** Exposure
- `sdk/lib/ucrt/string/amd64/strncpy.s` -> **100.0%** Exposure
- `base/applications/atactl/atactl.cpp` -> **100.0%** Exposure
- `base/applications/charmap_new/GridView.cpp` -> **100.0%** Exposure
- `base/applications/drwtsn32/drwtsn32.cpp` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `modules/rosapps/applications/net/tsclient/porting-tools/rdesktop-core-tester/activex.cpp` -> **356** Orphaned Functions | **17** Duplicates
- `modules/rostests/winetests/gdi32/generated.c` -> **1** Orphaned Functions | **346** Duplicates
- `dll/opengl/mesa/api.c` -> **340** Orphaned Functions | **0** Duplicates
- `modules/rosapps/applications/net/tsclient/porting-tools/mstscax/mstscax.cpp` -> **283** Orphaned Functions | **12** Duplicates
- `dll/win32/browseui/shellbrowser.cpp` -> **267** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `modules/rostests/winetests/crypt32/base64.c` -> **60.9523%** Exposure
- `dll/win32/crypt32/base64.c` -> **31.1111%** Exposure
- `dll/win32/crypt32/rootstore.c` -> **26.5832%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `104` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `46673` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `base/setup/reactos/treelist.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 11.519)
- **Top Global Matches:** file_cluster_3: 11.519, file_cluster_8: 32.297, file_cluster_1: 38.246
- **Magnitude:** 17414.08 | **LOC:** 13734 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.021; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (54.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TreeListProc` **(Many-Argument Workhorses)** (Impact: 1473.9)
    * *Intent:* //***************************************************************************** //* //* TreeListProc...
  * `TreeListDraw` **(Many-Argument Workhorses)** (Impact: 538.6)
    * *Intent:* //***************************************************************************** //* //* TreeListDraw...
  * `TreeListMouseClick` **(Many-Argument Workhorses)** (Impact: 450.2)
    * *Intent:* //***************************************************************************** //* //* TreeListMous...
  * `TreeListKeyDown` **(Many-Argument Workhorses)** (Impact: 304.5)
    * *Intent:* //***************************************************************************** //* //* TreeListKeyD...
  * `TreeListInsertItem` **(Many-Argument Workhorses)** (Impact: 241.8)
    * *Intent:* //***************************************************************************** //* //* TreeListInse...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 3360 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 10461
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2670`, Structural Keywords (return/def/void/export) `structural_boundaries: 834`, Calls & Signatures With Arguments `args: 247`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 3741`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.021
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 40):` malloc.h, reactos.h, stdio.h, string.h, tchar.h, treelist.h, windows.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `dll/opengl/glu32/src/libutil/mipmap.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.678)
- **Top Global Matches:** file_cluster_8: 9.678, file_cluster_6: 11.217, file_cluster_4: 19.041
- **Magnitude:** 14718.62 | **LOC:** 8943 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 0.022; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gluBuild3DMipmapLevelsCore` **(Many-Argument Workhorses)** (Impact: 795.2)
    * *Intent:* } /* for dd */ } /* halveImagePackedPixel3D() */
  * `gluBuild2DMipmapLevelsCore` **(Many-Argument Workhorses)** (Impact: 711.7)
  * `empty_image` **(Many-Argument Workhorses)** (Impact: 313.8)
    * *Intent:* } /* else */ } /* fill_image() */ /* ** Insert array into user's data applying all pixel store modes...
  * `emptyImage3D` **(Many-Argument Workhorses)** (Impact: 290.3)
    * *Intent:* } /* for j */ } /* for i */ } /* for d */ } /* scaleInternal3D() */
  * `scale_internal_uint` **(Many-Argument Workhorses)** (Impact: 256.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 30 instances
* *Amplified Cascading Flux:* 2698 instances
* *Manual Memory Allocation (weighted view):* 59
* *State Mutation (weighted view):* 8326
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1541`, Structural Keywords (return/def/void/export) `structural_boundaries: 738`, Calls & Signatures With Arguments `args: 337`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 246`, State Mutation `state_mutation: 2930`, Commented-Out Code `dead_code: 17`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 187`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 533`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.022
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 5):` glu.h, assert.h, dlfcn.h, gluos.h, math.h, types.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `dll/win32/msvcrt/scanf.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 3.8)
- **Top Global Matches:** file_cluster_17: 3.8, file_cluster_2: 5.789, file_cluster_15: 6.715
- **Magnitude:** 13538.97 | **LOC:** 744 | **CtrlFlow:** 35.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.038; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.0%), Guard Balance (formerly Safety Score) (77.4%), Debt Markers (formerly Tech Debt) (12.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 125 instances
* *State Mutation (weighted view):* 400
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 178`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 150`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.038
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `dll/win32/oleaut32/typelib.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.209)
- **Top Global Matches:** file_cluster_4: 8.209, file_cluster_6: 8.563, file_cluster_16: 14.969
- **Magnitude:** 10474.58 | **LOC:** 11652 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); it depends on **20**; blast radius 0.079; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ITypeInfo_fnInvoke` **(Many-Argument Workhorses)** (Impact: 443.5)
  * `WMSFT_compile_typeinfo_aux` **(Many-Argument Workhorses)** (Impact: 172.5)
  * `DispCallFunc` **(Many-Argument Workhorses)** (Impact: 161.9)
  * `DispCallFunc` **(Many-Argument Workhorses)** (Impact: 123.2)
  * `DispCallFunc` **(Many-Argument Workhorses)** (Impact: 113.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1581 instances
* *State Mutation (weighted view):* 5072
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1688`, Structural Keywords (return/def/void/export) `structural_boundaries: 985`, Calls & Signatures With Arguments `args: 564`, Function Declarations `func_start: 301`, Class / Struct Declarations `class_start: 54`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 131`, State Mutation `state_mutation: 1910`, TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 84`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 51`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 20`
* *Defense:* Locks & Synchronization `sync_locks: 17`, Immutability (const/readonly/final) `immutability_locks: 182`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.079
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 45):` ctype.h, lzexpand.h, objbase.h, stdarg.h, stdio.h, stdlib.h, string.h, typelib.h...
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

### `dll/win32/comctl32/listview.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.412)
- **Top Global Matches:** file_cluster_6: 6.412, file_cluster_4: 10.977, file_cluster_8: 15.054
- **Magnitude:** 9955.02 | **LOC:** 12174 | **CtrlFlow:** 28.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 0.023; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.2%), Complexity Load (formerly Cognitive Load) (62.7%)
- **Documentation Coverage:** 39.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LISTVIEW_WindowProc` **(Many-Argument Workhorses)** (Impact: 393.9)
    * *Intent:* /*** * DESCRIPTION: * Window procedure of the listview control. * */
  * `LISTVIEW_GetItemMetrics` **(Many-Argument Workhorses)** (Impact: 192.5)
    * *Intent:* * [I] lpLVItem : item to compute the measures for * [O] lprcBox : ptr to Box rectangle * Same as LVM...
  * `LISTVIEW_GetItemT` **(Many-Argument Workhorses)** (Impact: 189.1)
    * *Intent:* * lpLVItem->pszText to point to the text string. Please note * that this is not always possible (e.g...
  * `set_main_item` **(Many-Argument Workhorses)** (Impact: 145.7)
    * *Intent:* * DESCRIPTION: * Helper for LISTVIEW_SetItemT and LISTVIEW_InsertItemT: sets item attributes. * * PA...
  * `LISTVIEW_DrawItemPart` **(Many-Argument Workhorses)** (Impact: 139.3)
    * *Intent:* /* Draw main item or subitem */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1451 instances
* *State Mutation (weighted view):* 4564
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1776`, Structural Keywords (return/def/void/export) `structural_boundaries: 820`, Calls & Signatures With Arguments `args: 350`, Function Declarations `func_start: 238`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 1662`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 17`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 156`, Immutability (const/readonly/final) `immutability_locks: 145`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.023
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 53):` assert.h, comctl32.h, commctrl.h, ctype.h, stdarg.h, stdio.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `dll/win32/kernelbase/wine/locale.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.431)
- **Top Global Matches:** file_cluster_6: 7.431, file_cluster_4: 10.998, file_cluster_8: 16.138
- **Magnitude:** 9687.7 | **LOC:** 8377 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **755** in-repo importer(s); it depends on **11**; blast radius 3.719; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (79.6%), Guard Balance (formerly Safety Score) (76.1%), Debt Markers (formerly Tech Debt) (61.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_locale_info` **(Many-Argument Workhorses)** (Impact: 590.9)
    * *Intent:* /* get locale information from the locale.nls file */
  * `get_calendar_info` **(Many-Argument Workhorses)** (Impact: 269.8)
    * *Intent:* /* get calendar information from the locale.nls file */
  * `GetFileMUIInfo` **(Many-Argument Workhorses)** (Impact: 119.7)
    * *Intent:* /****************************************************************************** * GetFileMUIInfo (ke...
  * `format_number` **(Many-Argument Workhorses)** (Impact: 116.1)
    * *Intent:* /* format a positive number with decimal part; helper for get_number_format */
  * `get_date_format` **(Many-Argument Workhorses)** (Impact: 114.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1204 instances
* *State Mutation (weighted view):* 3707
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1756`, Structural Keywords (return/def/void/export) `structural_boundaries: 1210`, Calls & Signatures With Arguments `args: 586`, Function Declarations `func_start: 237`, Class / Struct Declarations `class_start: 37`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 59`, State Mutation `state_mutation: 1299`, FIXME / HACK Markers `fragile_debt: 23`, Unreferenced Definitions `unreferenced_by_name: 98`
* *Architecture:* Public / Exported Surface `api: 130`, Imports & Includes `import: 11`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 403`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.719
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 41):` kernelbase.h, ntstatus.h, stdarg.h, stdlib.h, winbase.h, windef.h, debug.h, winnls.h...
  * `Imported By (In-Degree: 755):` (Excluded from Brief to save tokens)

### `dll/directx/wine/wined3d/glsl_shader.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.624)
- **Top Global Matches:** file_cluster_4: 7.624, file_cluster_6: 8.822, file_cluster_16: 13.976
- **Magnitude:** 9246.5 | **LOC:** 11981 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.023; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.5%)
- **Documentation Coverage:** 91.6399% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `shader_glsl_get_register_name` **(Many-Argument Workhorses)** (Impact: 338.6)
    * *Intent:* /** Writes the GLSL variable name that corresponds to the register that the * DX opcode parameter is...
  * `shader_glsl_generate_ffp_fragment_shader` **(Many-Argument Workhorses)** (Impact: 302.0)
    * *Intent:* /* Context activation is done by the caller. */
  * `set_glsl_shader_program` **(Many-Argument Workhorses)** (Impact: 252.0)
    * *Intent:* /* Context activation is done by the caller. */
  * `shader_generate_glsl_declarations` **(Many-Argument Workhorses)** (Impact: 246.7)
    * *Intent:* /** Generate the variable & register declarations for the GLSL output target */
  * `shader_glsl_generate_pshader` **(Many-Argument Workhorses)** (Impact: 207.4)
    * *Intent:* /* Context activation is done by the caller. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1088 instances
* *State Mutation (weighted view):* 3531
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1932`, Structural Keywords (return/def/void/export) `structural_boundaries: 2045`, Calls & Signatures With Arguments `args: 586`, Function Declarations `func_start: 304`, Class / Struct Declarations `class_start: 450`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 101`, State Mutation `state_mutation: 1355`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 84`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 27`, Immutability (const/readonly/final) `immutability_locks: 660`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.023
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 19):` config.h, float.h, limits.h, stdio.h, port.h, wined3d_private.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `drivers/storage/ide/uniata/id_ata.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.672)
- **Top Global Matches:** file_cluster_8: 6.672, file_cluster_6: 11.774, file_cluster_4: 20.318
- **Magnitude:** 8849.06 | **LOC:** 11726 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **1**; blast radius 0.036; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AtapiInterrupt__` **(Many-Argument Workhorses)** (Impact: 642.2)
  * `AtapiStartIo__` **(Many-Argument Workhorses)** (Impact: 586.2)
  * `IssueIdentify` **(Many-Argument Workhorses)** (Impact: 434.1)
    * *Intent:* --*/
  * `AtapiSendCommand` **(Many-Argument Workhorses)** (Impact: 409.6)
    * *Intent:* --*/
  * `IdeSendCommand` **(Many-Argument Workhorses)** (Impact: 399.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1148 instances
* *State Mutation (weighted view):* 3863
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1898`, Structural Keywords (return/def/void/export) `structural_boundaries: 372`, Calls & Signatures With Arguments `args: 484`, Function Declarations `func_start: 70`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 1567`, Commented-Out Code `dead_code: 182`, TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.036
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 18):` stdafx.h
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `dll/directx/wine/d3dx9_36/mesh.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.782)
- **Top Global Matches:** file_cluster_6: 5.782, file_cluster_4: 10.097, file_cluster_8: 15.412
- **Magnitude:** 8529.86 | **LOC:** 7688 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 0.023; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.1%), Guard Balance (formerly Safety Score) (82.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `D3DXLoadMeshFromXInMemory` **(Many-Argument Workhorses)** (Impact: 280.4)
  * `D3DXLoadSkinMeshFromXof` **(Many-Argument Workhorses)** (Impact: 214.5)
  * `D3DXCreateTextW` **(Many-Argument Workhorses)** (Impact: 208.9)
  * `D3DXComputeTangentFrameEx` **(Many-Argument Workhorses)** (Impact: 204.8)
    * *Intent:* /************************************************************************* * D3DXComputeTangentFrame...
  * `d3dx9_mesh_OptimizeInplace` **(Many-Argument Workhorses)** (Impact: 155.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 1408 instances
* *Async & Concurrency (weighted view):* 15
* *State Mutation (weighted view):* 4503
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1174`, Structural Keywords (return/def/void/export) `structural_boundaries: 905`, Calls & Signatures With Arguments `args: 307`, Function Declarations `func_start: 158`, Class / Struct Declarations `class_start: 159`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 87`, State Mutation `state_mutation: 1687`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 36`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Public / Exported Surface `api: 45`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 151`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.023
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 39):` assert.h, d3dx9_private.h, dxfile.h, float.h, precomp.h, rmxfguid.h, rmxftmpl.h, list.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `dll/win32/urlmon/uri.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.471)
- **Top Global Matches:** file_cluster_6: 6.471, file_cluster_4: 9.23, file_cluster_16: 16.338
- **Magnitude:** 8150.08 | **LOC:** 7329 | **CtrlFlow:** 32.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **6**; blast radius 0.042; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.9%)
- **Documentation Coverage:** 99.5192% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Uri_GetPropertyBSTR` **(Many-Argument Workhorses)** (Impact: 220.3)
  * `canonicalize_path_hierarchical` **(Many-Argument Workhorses)** (Impact: 195.8)
    * *Intent:* * start with a '/' then one is appended. * Ex: file://c:/test.mp3 -> file:///c:/test.mp3 * * 5). Dot...
  * `combine_uri` **(Many-Argument Workhorses)** (Impact: 177.2)
  * `Uri_GetPropertyLength` **(Many-Argument Workhorses)** (Impact: 143.2)
  * `compare_uris` **(Many-Argument Workhorses)** (Impact: 130.8)
    * *Intent:* /* Checks if the two Uri's are logically equivalent. It's a simple * comparison, since they are both...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1215 instances
* *State Mutation (weighted view):* 3734
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1257`, Structural Keywords (return/def/void/export) `structural_boundaries: 690`, Calls & Signatures With Arguments `args: 296`, Function Declarations `func_start: 200`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 1304`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 22`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 5`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 196`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 19):` limits.h, shlwapi.h, strsafe.h, urlmon_main.h, wchar.h, debug.h
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `dll/win32/gdiplus/graphics.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.347)
- **Top Global Matches:** file_cluster_4: 5.347, file_cluster_6: 9.979, file_cluster_16: 11.915
- **Magnitude:** 8123.84 | **LOC:** 7523 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **18**; blast radius 0.034; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (86.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GdipDrawImagePointsRect` **(Many-Argument Workhorses)** (Impact: 337.3)
  * `brush_fill_pixels` **(Many-Argument Workhorses)** (Impact: 226.6)
  * `gdip_format_string` **(Many-Argument Workhorses)** (Impact: 176.5)
  * `SOFTWARE_GdipDrawThinPath` **(Many-Argument Workhorses)** (Impact: 161.2)
  * `apply_image_attributes` **(Many-Argument Workhorses)** (Impact: 152.1)
    * *Intent:* /* returns preferred pixel format for the applied attributes */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1138 instances
* *State Mutation (weighted view):* 3746
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1049`, Structural Keywords (return/def/void/export) `structural_boundaries: 655`, Calls & Signatures With Arguments `args: 244`, Function Declarations `func_start: 207`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 59`, State Mutation `state_mutation: 1470`, FIXME / HACK Markers `fragile_debt: 46`, Unreferenced Definitions `unreferenced_by_name: 97`
* *Architecture:* Public / Exported Surface `api: 152`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 18`
* *Defense:* Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 45`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.034
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 48):` gdiplus.h, gdiplus_private.h, limits.h, math.h, objbase.h, ocidl.h, ole2.h, olectl.h...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `drivers/filesystems/btrfs/flushthread.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 9.026)
- **Top Global Matches:** file_cluster_3: 9.026, file_cluster_8: 16.029, file_cluster_6: 28.771
- **Magnitude:** 8106.6 | **LOC:** 7947 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **6**; blast radius 0.029; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `flush_fcb` **(Many-Argument Workhorses)** (Impact: 344.4)
  * `drop_chunk` **(Many-Argument Workhorses)** (Impact: 215.9)
  * `update_tree_extents` **(Many-Argument Workhorses)** (Impact: 210.0)
  * `try_tree_amalgamate` **(Many-Argument Workhorses)** (Impact: 151.7)
  * `rationalize_extents` **(Many-Argument Workhorses)** (Impact: 137.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 1261 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 4125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1318`, Structural Keywords (return/def/void/export) `structural_boundaries: 802`, Calls & Signatures With Arguments `args: 582`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 64`, State Mutation `state_mutation: 1603`, FIXME / HACK Markers `fragile_debt: 15`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 6`
* *Defense:* Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 43):` ata.h, btrfs_drv.h, crc32c.h, ntddscsi.h, ntddstor.h, xxhash.h
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `dll/win32/oleaut32/variant.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.146)
- **Top Global Matches:** file_cluster_3: 6.146, file_cluster_8: 23.42, file_cluster_6: 36.356
- **Magnitude:** 7232.78 | **LOC:** 5933 | **CtrlFlow:** 48.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **145** in-repo importer(s); it depends on **9**; blast radius 0.203; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `VARIANT_Coerce` **(Many-Argument Workhorses)** (Impact: 791.3)
    * *Intent:* /* Convert a variant from one type to another */
  * `VarSub` **(Many-Argument Workhorses)** (Impact: 368.4)
    * *Intent:* /********************************************************************** * VarSub [OLEAUT32.159] * * ...
  * `VarNumFromParseNum` **(Many-Argument Workhorses)** (Impact: 358.3)
    * *Intent:* * NOTES * - The smallest favoured type present in dwVtBits that can represent the * number in pNumpr...
  * `VarParseNumFromStr` **(Many-Argument Workhorses)** (Impact: 343.4)
    * *Intent:* * DISP_E_TYPEMISMATCH, if the string is not a number or is formatted * incorrectly. * DISP_E_OVERFLO...
  * `VarImp` **(Many-Argument Workhorses)** (Impact: 336.0)
    * *Intent:* /********************************************************************** * VarImp [OLEAUT32.154] * * ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 766 instances
* *State Mutation (weighted view):* 2339
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1564`, Structural Keywords (return/def/void/export) `structural_boundaries: 596`, Calls & Signatures With Arguments `args: 373`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 807`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 16`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 9`
* *Defense:* Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.203
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 19):` resource.h, stdarg.h, stdlib.h, string.h, variant.h, winbase.h, windef.h, debug.h...
  * `Imported By (In-Degree: 145):` (Excluded from Brief to save tokens)

### `drivers/filesystems/btrfs/btrfs.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.71)
- **Top Global Matches:** file_cluster_8: 5.71, file_cluster_6: 15.286, file_cluster_3: 21.661
- **Magnitude:** 7139.22 | **LOC:** 6555 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **13**; blast radius 0.04; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_debug_message` **(Many-Argument Workhorses)** (Impact: 789.6)
  * `_free_fcb` **(Many-Argument Workhorses)** (Impact: 633.3)
  * `mount_vol` **(Many-Argument Workhorses)** (Impact: 263.6)
  * `drv_cleanup` **(Many-Argument Workhorses)** (Impact: 115.5)
  * `load_chunk_root` **(Many-Argument Workhorses)** (Impact: 104.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 900 instances
* *Async & Concurrency (weighted view):* 53
* *State Mutation (weighted view):* 3013
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 920`, Structural Keywords (return/def/void/export) `structural_boundaries: 688`, Calls & Signatures With Arguments `args: 502`, Function Declarations `func_start: 89`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 1213`, Commented-Out Code `dead_code: 10`, FIXME / HACK Markers `fragile_debt: 21`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 44`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 15`
* *Defense:* Locks & Synchronization `sync_locks: 13`, Immutability (const/readonly/final) `immutability_locks: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.04
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 86):` ata.h, btrfs.h, btrfs_drv.h, cpuid.h, crc32c.h, initguid.h, intrin.h, ntdddisk.h...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `modules/rostests/winetests/user32/msg.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.631)
- **Top Global Matches:** file_cluster_4: 7.631, file_cluster_6: 7.793, file_cluster_16: 14.172
- **Magnitude:** 7131.74 | **LOC:** 21055 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.021; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.6%), Complexity Load (formerly Cognitive Load) (27.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ok_sequence_` **(Many-Argument Workhorses)** (Impact: 126.0)
  * `MsgCheckProc` **(Many-Argument Workhorses)** (Impact: 98.3)
    * *Intent:* /************* window procedures ********************/
  * `subtest_swp_paint_regions_` **(Many-Argument Workhorses)** (Impact: 98.1)
  * `test_PeekMessage` **(I/O & Config Routines)** (Impact: 86.1)
  * `add_message_` **(Many-Argument Workhorses)** (Impact: 73.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 754 instances
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 3660
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 971`, Structural Keywords (return/def/void/export) `structural_boundaries: 995`, Calls & Signatures With Arguments `args: 1650`, Function Declarations `func_start: 220`, Class / Struct Declarations `class_start: 82`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, State Mutation `state_mutation: 2152`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 30`, FIXME / HACK Markers `fragile_debt: 16`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 7`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 466`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.021
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 69):` commctrl.h, dbt.h, imm.h, limits.h, stdarg.h, stdbool.h, stdio.h, winbase.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `drivers/filesystems/btrfs/fsctl.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 10.568)
- **Top Global Matches:** file_cluster_3: 10.568, file_cluster_8: 14.118, file_cluster_6: 26.778
- **Magnitude:** 6748.7 | **LOC:** 5958 | **CtrlFlow:** 26.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 0.023; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.3%), Guard Balance (formerly Safety Score) (81.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fsctl_oplock` **(Many-Argument Workhorses)** (Impact: 460.2)
  * `fsctl_request` **(Many-Argument Workhorses)** (Impact: 302.6)
  * `duplicate_extents` **(Many-Argument Workhorses)** (Impact: 301.1)
  * `fsctl_set_xattr` **(Many-Argument Workhorses)** (Impact: 221.7)
  * `mknod` **(Many-Argument Workhorses)** (Impact: 209.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 985 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 3185
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 972`, Structural Keywords (return/def/void/export) `structural_boundaries: 698`, Calls & Signatures With Arguments `args: 384`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, State Mutation `state_mutation: 1215`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 11`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 6`
* *Defense:* Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.023
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 54):` btrfs_drv.h, btrfsioctl.h, crc32c.h, ntdddisk.h, ntddstor.h, stat.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `drivers/filesystems/btrfs/fileinfo.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 9.05)
- **Top Global Matches:** file_cluster_3: 9.05, file_cluster_8: 16.153, file_cluster_6: 28.875
- **Magnitude:** 6713.5 | **LOC:** 6067 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **2**; blast radius 0.025; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.6%), Guard Balance (formerly Safety Score) (81.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `drv_set_information` **(Many-Argument Workhorses)** (Impact: 602.5)
  * `set_rename_information` **(Many-Argument Workhorses)** (Impact: 338.3)
  * `move_across_subvols` **(Many-Argument Workhorses)** (Impact: 269.2)
  * `rename_file_to_stream` **(Many-Argument Workhorses)** (Impact: 191.0)
  * `set_link_information` **(Many-Argument Workhorses)** (Impact: 181.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 996 instances
* *Async & Concurrency (weighted view):* 36
* *State Mutation (weighted view):* 3311
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 887`, Structural Keywords (return/def/void/export) `structural_boundaries: 475`, Calls & Signatures With Arguments `args: 260`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, State Mutation `state_mutation: 1319`, FIXME / HACK Markers `fragile_debt: 14`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 2`
* *Defense:* Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 37):` btrfs_drv.h, crc32c.h
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `win32ss/gdi/ntgdi/freetype.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 4.873)
- **Top Global Matches:** file_cluster_6: 4.873, file_cluster_4: 10.362, file_cluster_8: 14.241
- **Magnitude:** 6654.24 | **LOC:** 7659 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **6**; blast radius 0.068; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (85.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.9%)
- **Documentation Coverage:** 98.8166% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `IntExtTextOutW` **(Many-Argument Workhorses)** (Impact: 318.3)
  * `ftGdiGetGlyphOutline` **(Many-Argument Workhorses)** (Impact: 300.4)
    * *Intent:* /* * Based on WineEngGetGlyphOutline */
  * `GetFontPenalty` **(Many-Argument Workhorses)** (Impact: 171.2)
    * *Intent:* // NOTE: See Table 1. of https://learn.microsoft.com/en-us/previous-versions/ms969909(v=msdn.10)
  * `FillTM` **(Many-Argument Workhorses)** (Impact: 162.6)
  * `IntGdiGetFontResourceInfo` **(Many-Argument Workhorses)** (Impact: 151.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1098 instances
* *State Mutation (weighted view):* 3558
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 962`, Structural Keywords (return/def/void/export) `structural_boundaries: 380`, Calls & Signatures With Arguments `args: 600`, Function Declarations `func_start: 116`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 1362`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 15`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 55`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 4`, Test Assertions `test: 34`, Immutability (const/readonly/final) `immutability_locks: 46`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 54):` debug.h, font.h, ftcalc.h, floatobj.h, utils.h, win32k.h
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `dll/win32/ole32/storage32.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.279)
- **Top Global Matches:** file_cluster_4: 5.279, file_cluster_16: 9.005, file_cluster_12: 10.039
- **Magnitude:** 6572.34 | **LOC:** 10426 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **15**; blast radius 0.054; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.2%), Complexity Load (formerly Cognitive Load) (68.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `StgOpenStorage` **(Many-Argument Workhorses)** (Impact: 109.8)
    * *Intent:* /****************************************************************************** * StgOpenStorage [OL...
  * `OLECONVERT_LoadOLE10` **(Many-Argument Workhorses)** (Impact: 77.5)
    * *Intent:* * PARAMS * pOleStream [I] The OLESTREAM * pData [I] Data Structure for the OLESTREAM Data * * RETURN...
  * `StorageImpl_GrabLocks` **(Compute Cores)** (Impact: 75.1)
  * `StorageBaseImpl_CreateStorage` **(Many-Argument Workhorses)** (Impact: 70.8)
    * *Intent:* /************************************************************************ * StorageBaseImpl_CreateSt...
  * `StorageBaseImpl_CreateStream` **(Many-Argument Workhorses)** (Impact: 68.1)
    * *Intent:* /************************************************************************ * StorageBaseImpl_CreateSt...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 974 instances
* *Async & Concurrency (weighted view):* 9
* *State Mutation (weighted view):* 3170
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 980`, Structural Keywords (return/def/void/export) `structural_boundaries: 616`, Calls & Signatures With Arguments `args: 739`, Function Declarations `func_start: 247`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 70`, State Mutation `state_mutation: 1222`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 17`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 49`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 89`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.054
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 34):` assert.h, compobj_private.h, ole2.h, stdarg.h, stdio.h, stdlib.h, storage32.h, string.h...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `dll/win32/msi/action.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.369)
- **Top Global Matches:** file_cluster_4: 5.369, file_cluster_6: 10.577, file_cluster_16: 10.591
- **Magnitude:** 6563.0 | **LOC:** 7854 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **18**; blast radius 0.029; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.2%), Complexity Load (formerly Cognitive Load) (73.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MSI_SetFeatureStates` **(Compute Cores)** (Impact: 109.3)
  * `ITERATE_WriteEnvironmentString` **(Many-Argument Workhorses)** (Impact: 92.7)
  * `parse_prop` **(Many-Argument Workhorses)** (Impact: 84.6)
  * `ITERATE_RemoveEnvironmentString` **(Many-Argument Workhorses)** (Impact: 65.7)
  * `env_parse_flags` **(Many-Argument Workhorses)** (Impact: 59.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 32 instances
* *Amplified Cascading Flux:* 1137 instances
* *Manual Memory Allocation (weighted view):* 21
* *State Mutation (weighted view):* 3580
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1075`, Structural Keywords (return/def/void/export) `structural_boundaries: 647`, Calls & Signatures With Arguments `args: 275`, Function Declarations `func_start: 217`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 1306`, FIXME / HACK Markers `fragile_debt: 31`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Immutability (const/readonly/final) `immutability_locks: 97`, Resource Cleanup (close/free/dispose) `cleanup: 173`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 58):` imagehlp.h, mscoree.h, msidefs.h, msipriv.h, objbase.h, odbcinst.h, resource.h, shlobj.h...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `dll/win32/winhttp/request.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.207)
- **Top Global Matches:** file_cluster_4: 7.207, file_cluster_6: 8.169, file_cluster_16: 13.747
- **Magnitude:** 6558.16 | **LOC:** 6172 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **17**; blast radius 0.469; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `query_headers` **(Many-Argument Workhorses)** (Impact: 173.3)
  * `send_request` **(Many-Argument Workhorses)** (Impact: 120.9)
  * `do_authorization` **(Many-Argument Workhorses)** (Impact: 113.4)
  * `open_connection` **(Compute Cores)** (Impact: 56.7)
  * `receive_response` **(Compute Cores)** (Impact: 56.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 39 instances
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 1048 instances
* *Async & Concurrency (weighted view):* 90
* *Manual Memory Allocation (weighted view):* 17
* *State Mutation (weighted view):* 3297
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1061`, Structural Keywords (return/def/void/export) `structural_boundaries: 944`, Calls & Signatures With Arguments `args: 283`, Function Declarations `func_start: 193`, Class / Struct Declarations `class_start: 123`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 1201`, FIXME / HACK Markers `fragile_debt: 31`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 30`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Locks & Synchronization `sync_locks: 102`, Immutability (const/readonly/final) `immutability_locks: 52`, Resource Cleanup (close/free/dispose) `cleanup: 102`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.469
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 45):` assert.h, httprequest.h, httprequestid.h, inet_ntop.c, initguid.h, ntsecapi.h, ole2.h, schannel.h...
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `dll/win32/cryptui/main.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.585)
- **Top Global Matches:** file_cluster_6: 6.585, file_cluster_4: 6.932, file_cluster_16: 14.225
- **Magnitude:** 6515.66 | **LOC:** 7608 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **19**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.1%), Complexity Load (formerly Cognitive Load) (68.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cert_mgr_dlg_proc` **(Many-Argument Workhorses)** (Impact: 92.1)
  * `add_cert_to_list` **(Many-Argument Workhorses)** (Impact: 84.8)
  * `save_pfx` **(Many-Argument Workhorses)** (Impact: 80.0)
  * `select_cert_dlg_proc` **(Many-Argument Workhorses)** (Impact: 72.4)
  * `export_format_dlg_proc` **(Many-Argument Workhorses)** (Impact: 63.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 995 instances
* *State Mutation (weighted view):* 3342
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1093`, Structural Keywords (return/def/void/export) `structural_boundaries: 647`, Calls & Signatures With Arguments `args: 595`, Function Declarations `func_start: 201`, Class / Struct Declarations `class_start: 76`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 62`, State Mutation `state_mutation: 1352`, FIXME / HACK Markers `fragile_debt: 18`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 19`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 65`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 59):` commctrl.h, commdlg.h, cryptuiapi.h, cryptuires.h, hlink.h, ole2.h, richedit.h, richole.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `sdk/lib/rtl/actctx.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.926)
- **Top Global Matches:** file_cluster_6: 6.926, file_cluster_4: 8.426, file_cluster_16: 15.892
- **Magnitude:** 6470.68 | **LOC:** 6482 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **7**; blast radius 0.214; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.2%), Complexity Load (formerly Cognitive Load) (74.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RtlQueryInformationActivationContext` **(Many-Argument Workhorses)** (Impact: 235.9)
    * *Intent:* /*********************************************************************** * RtlQueryInformationActiva...
  * `RtlCreateActivationContext` **(Many-Argument Workhorses)** (Impact: 150.6)
    * *Intent:* /*********************************************************************** * RtlCreateActivationContex...
  * `parse_assembly_elem` **(Many-Argument Workhorses)** (Impact: 123.8)
  * `add_comserver_record` **(Many-Argument Workhorses)** (Impact: 93.0)
  * `parse_com_class_elem` **(Many-Argument Workhorses)** (Impact: 78.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 955 instances
* *Async & Concurrency (weighted view):* 46
* *State Mutation (weighted view):* 3152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1043`, Structural Keywords (return/def/void/export) `structural_boundaries: 930`, Calls & Signatures With Arguments `args: 354`, Function Declarations `func_start: 158`, Class / Struct Declarations `class_start: 272`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 61`, State Mutation `state_mutation: 1242`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 50`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 32`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 7`
* *Defense:* Locks & Synchronization `sync_locks: 11`, Immutability (const/readonly/final) `immutability_locks: 161`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.214
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 44):` compat_undoc.h, ntstrsafe.h, rtl.h, stdlib.h, debug.h, exception.h, unicode.h
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `dll/win32/samsrv/samrpc.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.992)
- **Top Global Matches:** file_cluster_6: 5.992, file_cluster_4: 9.336, file_cluster_8: 16.146
- **Magnitude:** 6384.96 | **LOC:** 9825 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **1**; blast radius 0.036; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SampQueryUserAll` **(Many-Argument Workhorses)** (Impact: 160.9)
  * `SamrCreateUser2InDomain` **(Many-Argument Workhorses)** (Impact: 139.4)
    * *Intent:* /* Function 50 */
  * `SamrChangePasswordUser` **(Many-Argument Workhorses)** (Impact: 135.1)
    * *Intent:* /* Function 38 */
  * `SamrLookupIdsInDomain` **(Many-Argument Workhorses)** (Impact: 119.4)
    * *Intent:* /* Function 18 */
  * `SamrCreateUserInDomain` **(Many-Argument Workhorses)** (Impact: 110.7)
    * *Intent:* /* Function 12 */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 979 instances
* *State Mutation (weighted view):* 3215
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1035`, Structural Keywords (return/def/void/export) `structural_boundaries: 323`, Calls & Signatures With Arguments `args: 1310`, Function Declarations `func_start: 130`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 1257`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 16`, Unreferenced Definitions `unreferenced_by_name: 58`
* *Architecture:* Public / Exported Surface `api: 84`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.036
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 28):` samsrv.h
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `modules/rostests/winetests/ws2_32/sock.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.031)
- **Top Global Matches:** file_cluster_6: 6.031, file_cluster_4: 10.416, file_cluster_8: 15.239
- **Magnitude:** 6267.94 | **LOC:** 11861 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.021; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.1%), Complexity Load (formerly Cognitive Load) (67.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_events` **(Many-Argument Workhorses)** (Impact: 133.2)
  * `test_AcceptEx` **(I/O & Config Routines)** (Impact: 101.3)
  * `test_completion_port` **(I/O & Config Routines)** (Impact: 101.3)
  * `test_set_getsockopt` **(I/O & Config Routines)** (Impact: 65.8)
  * `get_event_details` **(Stateful Encapsulated Methods)** (Impact: 47.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 815 instances
* *State Mutation (weighted view):* 4199
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 673`, Structural Keywords (return/def/void/export) `structural_boundaries: 740`, Calls & Signatures With Arguments `args: 755`, Function Declarations `func_start: 120`, Class / Struct Declarations `class_start: 91`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 49`, State Mutation `state_mutation: 2569`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 8`
* *Architecture:* File & Network I/O `io: 186`, Public / Exported Surface `api: 53`, Imports & Includes `import: 12`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 51`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.021
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 45):` iphlpapi.h, mstcpip.h, mswsock.h, ntstatus.h, stdio.h, windows.h, test.h, winsock2.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `sdk/include/c++/stlport/stl/_raw_storage_iter.h` (CPP) | Magnitude: 14.44 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 27), Space Indentation (indent_spaces: 22), Function Declarations (func_start: 6), State Mutation (state_mutation: 4)
- `sdk/include/c++/stlport/stl/msl_string.h` (CPP) | Magnitude: 15.54 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Preprocessor Directives & Macros (macros: 6), Class / Struct Declarations (class_start: 2), Generics & Type Parameters (generics: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `modules/rostests/winetests/mshtml/events.html` (HTML) | Magnitude: 84.1 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 149), Variable Declarations (core_var_decl: 42), snake_case Names (design_snake_case: 42), Global State (globals: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `modules/rostests/win32/smss/movefile/movefile.cpp` (CPP) | Magnitude: 87.5 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 161), Variable Declarations (core_var_decl: 26), Branches & Conditionals (branch: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 21)
- `sdk/tools/isohybrid/reactos_support_code.c` (C) | Magnitude: 0.01 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)
- `sdk/include/c++/stlport/stl/_string_base.h` (CPP) | Magnitude: 146.08 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 121), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Preprocessor Directives & Macros (macros: 29), State Mutation (state_mutation: 26)
- `drivers/network/tcpip/lwip/src/apps/netbiosns/netbiosns.c` (C) | Magnitude: 172.4 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 178), Pointers & Addressing (pointers: 71), Calls & Signatures With Arguments (args: 68), Preprocessor Directives & Macros (macros: 46)
- `dll/shellext/cabview/cabview.cpp` (CPP) | Magnitude: 26.14 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Calls & Signatures With Arguments (args: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `dll/directx/ddraw/main.c` (C) | Magnitude: 180.44 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 175), Variable Declarations (core_var_decl: 27), Branches & Conditionals (branch: 26), Pointers & Addressing (pointers: 25)
- `modules/rostests/dibtests/icontest/icontest.c` (C) | Magnitude: 98.22 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 148), State Mutation (state_mutation: 24), Calls & Signatures With Arguments (args: 13), Pointers & Addressing (pointers: 13)
- `ntoskrnl/ke/amd64/usercall.c` (C) | Magnitude: 165.12 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 183), Pointers & Addressing (pointers: 97), State Mutation (state_mutation: 73), Calls & Signatures With Arguments (args: 23)
- `modules/rostests/apitests/win32u/ntgdi/NtGdiGetDIBitsInternal.c` (C) | Magnitude: 30.04 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Calls & Signatures With Arguments (args: 34), Pointers & Addressing (pointers: 23), State Mutation (state_mutation: 10)
- `modules/rostests/winetests/imagehlp/image.c` (C) | Magnitude: 212.32 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 346), Pointers & Addressing (pointers: 120), Structural Keywords (return/def/void/export) (structural_boundaries: 64), State Mutation (state_mutation: 49)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `dll/win32/wmiutils/wmiutils_private.h` (C) | Magnitude: 10.8 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Calls & Signatures With Arguments (args: 3), Public / Exported Surface (api: 3), Pointers & Addressing (pointers: 3)
- `dll/opengl/glu32/src/libnurbs/internals/bufpool.h` (CPP) | Magnitude: 40.3 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 49), Space Indentation (indent_spaces: 32), Calls & Signatures With Arguments (args: 16), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 15)
- `modules/rostests/apitests/crt/strcpy.c` (C) | Magnitude: 1.7 | Delta: **0.155** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Imports & Includes (import: 2), Function Declarations (func_start: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), Unreferenced Definitions (unreferenced_by_name: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `modules/rostests/apitests/win32u/ntgdi/NtGdiExtTextOutW.c` (C) | Magnitude: 9.44 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Calls & Signatures With Arguments (args: 36), Pointers & Addressing (pointers: 30), Variable Declarations (core_var_decl: 6)
- `base/applications/rapps/include/appinfo.h` (CPP) | Magnitude: 34.1 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 164), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Pointers & Addressing (pointers: 49), Calls & Signatures With Arguments (args: 43)
- `sdk/lib/crt/math/_dtest.c` (C) | Magnitude: 5.06 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 4), Public / Exported Surface (api: 3), Preprocessor Directives & Macros (macros: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 1)
- `sdk/lib/crt/math/_fdtest.c` (C) | Magnitude: 5.06 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 4), Public / Exported Surface (api: 3), Preprocessor Directives & Macros (macros: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 1)
- `sdk/lib/rtl/random.c` (C) | Magnitude: 24.0 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), State Mutation (state_mutation: 12), Variable Declarations (core_var_decl: 8), PascalCase Names (design_pascal_case: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `sdk/include/ucrt/corecrt_wtime.h` (C) | Magnitude: 24.4 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 101), Calls & Signatures With Arguments (args: 25), Immutability (const/readonly/final) (immutability_locks: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 19)
- `hal/halx86/pc98/cmos.c` (C) | Magnitude: 156.3 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 132), Calls & Signatures With Arguments (args: 56), State Mutation (state_mutation: 32), Bitwise Operations (bitwise_ops: 21)
- `dll/win32/combase/roapi.c` (C) | Magnitude: 324.22 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 290), Pointers & Addressing (pointers: 106), Structural Keywords (return/def/void/export) (structural_boundaries: 69), Branches & Conditionals (branch: 47)
- `dll/directx/d3d9/device.c` (C) | Magnitude: 75.92 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Pointers & Addressing (pointers: 38), State Mutation (state_mutation: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 10)
- `ntoskrnl/fsrtl/largemcb.c` (C) | Magnitude: 614.26 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 558), Pointers & Addressing (pointers: 285), State Mutation (state_mutation: 131), Calls & Signatures With Arguments (args: 76)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `sdk/lib/drivers/wdf/shared/inc/private/km/fxtypedefskm.hpp` (CPP) | Magnitude: 15.44 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 8), Preprocessor Directives & Macros (macros: 1)
- `modules/rostests/apitests/gdi32/OffsetClipRgn.c` (C) | Magnitude: 18.1 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Calls & Signatures With Arguments (args: 18), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6)
- `sdk/lib/drivers/wdf/shared/inc/primitives/km/mxmemorykm.h` (C) | Magnitude: 15.4 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Calls & Signatures With Arguments (args: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Imports & Includes (import: 1)
- `dll/win32/msvcrt/include/sys/timeb.h` (C) | Magnitude: 9.4 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 12), Preprocessor Directives & Macros (macros: 9), Calls & Signatures With Arguments (args: 5)
- `win32ss/printing/include/marshalling/jobs.h` (C) | Magnitude: 16.22 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 112), Space Indentation (indent_spaces: 53), Global State (globals: 4), Immutability (const/readonly/final) (immutability_locks: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `sdk/include/reactos/dll/newdevp.h` (C) | Magnitude: 19.62 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Public / Exported Surface (api: 4), Preprocessor Directives & Macros (macros: 4), Calls & Signatures With Arguments (args: 3)
- `dll/keyboard/kbdsp/kbdsp.c` (C) | Magnitude: 12.06 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 412), Bitwise Operations (bitwise_ops: 54), Calls & Signatures With Arguments (args: 48), Preprocessor Directives & Macros (macros: 14)
- `sdk/include/asm/ksx.template.h` (CPP) | Magnitude: 30.02 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 541), Preprocessor Directives & Macros (macros: 66), FIXME / HACK Markers (fragile_debt: 15), Documentation Blocks (doc: 14)
- `sdk/lib/drivers/sound/legacy/hardware.c` (C) | Magnitude: 13.4 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Calls & Signatures With Arguments (args: 3), State Mutation (state_mutation: 3), Imports & Includes (import: 3)
- `sdk/lib/drivers/wdf/shared/core/um/fxrequestapium.cpp` (CPP) | Magnitude: 54.08 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 235), Pointers & Addressing (pointers: 54), Calls & Signatures With Arguments (args: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_3
- `win32ss/drivers/font/ftfd/sprintf.c` (C) | Magnitude: 1336.36 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 501), State Mutation (state_mutation: 233), Branches & Conditionals (branch: 205), Pointers & Addressing (pointers: 105)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `win32ss/user/user32/controls/ghost.c` (C) | Magnitude: 350.16 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 369), Branches & Conditionals (branch: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 60), State Mutation (state_mutation: 49)
- `modules/rostests/winetests/riched20/editor.c` (C) | Magnitude: 3668.68 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6844), State Mutation (state_mutation: 1871), Variable Declarations (core_var_decl: 1082), snake_case Names (design_snake_case: 877)
- `dll/win32/rpcrt4/ndr_marshall.c` (C) | Magnitude: 6089.2 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5092), Pointers & Addressing (pointers: 1729), Branches & Conditionals (branch: 1104), State Mutation (state_mutation: 1029)
- `modules/rostests/kmtests/kmtest_drv/kmtest_standalone.c` (C) | Magnitude: 250.9 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 223), State Mutation (state_mutation: 52), Pointers & Addressing (pointers: 36), Branches & Conditionals (branch: 33)
- `modules/rostests/winetests/gdiplus/image.c` (C) | Magnitude: 2637.02 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4263), State Mutation (state_mutation: 1163), Variable Declarations (core_var_decl: 945), Calls & Signatures With Arguments (args: 917)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `drivers/wdm/audio/drivers/CMIDriver/adapter.cpp` (CPP) | Magnitude: 312.74 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 257), Pointers & Addressing (pointers: 120), State Mutation (state_mutation: 79), Variable Declarations (core_var_decl: 47)
- `modules/rostests/winetests/sti/sti.c` (C) | Magnitude: 126.58 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 177), Branches & Conditionals (branch: 38), Pointers & Addressing (pointers: 33), Variable Declarations (core_var_decl: 31)
- `base/system/diskpart/list.c` (C) | Magnitude: 352.2 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 323), Pointers & Addressing (pointers: 109), State Mutation (state_mutation: 68), Branches & Conditionals (branch: 64)
- `drivers/storage/floppy/fdc/fdo.c` (C) | Magnitude: 309.56 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 335), Pointers & Addressing (pointers: 137), State Mutation (state_mutation: 83), Branches & Conditionals (branch: 46)
- `modules/rostests/winetests/d3dx9_36/shader.c` (C) | Magnitude: 1287.82 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5010), Calls & Signatures With Arguments (args: 390), Variable Declarations (core_var_decl: 385), snake_case Names (design_snake_case: 384)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `modules/rostests/tests/create-links/create-links.c` (C) | Magnitude: 55.84 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 45), Pointers & Addressing (pointers: 21), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10)
- `sdk/include/reactos/libs/mbedtls/pkcs11.h` (C) | Magnitude: 17.38 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 28), Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Calls & Signatures With Arguments (args: 13)
- `base/shell/explorer/shellservice.cpp` (CPP) | Magnitude: 60.76 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Pointers & Addressing (pointers: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 13)
- `modules/rostests/apitests/atl/CComObject.cpp` (CPP) | Magnitude: 21.96 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Pointers & Addressing (pointers: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 11)
- `modules/rostests/winetests/netapi32/apibuf.c` (C) | Magnitude: 24.06 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Pointers & Addressing (pointers: 15), Imports & Includes (import: 9), Calls & Signatures With Arguments (args: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_8
- `drivers/network/tcpip/lwip/src/netif/ppp/fsm.c` (C) | Magnitude: 660.94 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 340), Space Indentation (indent_spaces: 216), Tab Indentation (indent_tabs: 200), Branches & Conditionals (branch: 167)
- `base/setup/lib/utils/bldrsup.c` (C) | Magnitude: 918.16 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 912), Pointers & Addressing (pointers: 213), Calls & Signatures With Arguments (args: 170), Branches & Conditionals (branch: 156)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `drivers/wdm/audio/sysaudio/deviface.c` (C) | Magnitude: 113.96 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 173), Pointers & Addressing (pointers: 65), Calls & Signatures With Arguments (args: 30), Variable Declarations (core_var_decl: 25)
- `dll/win32/wbemprox/reg.c` (C) | Magnitude: 487.14 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 333), Pointers & Addressing (pointers: 124), State Mutation (state_mutation: 86), Branches & Conditionals (branch: 79)
- `boot/freeldr/freeldr/lib/arcsupp.c` (C) | Magnitude: 38.44 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Calls & Signatures With Arguments (args: 6), Branches & Conditionals (branch: 5), State Mutation (state_mutation: 4)
- `modules/rostests/apitests/sfc/SfcIsFileProtected.c` (C) | Magnitude: 35.08 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Calls & Signatures With Arguments (args: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Branches & Conditionals (branch: 7)
- `ntoskrnl/ke/devqueue.c` (C) | Magnitude: 188.28 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 186), Pointers & Addressing (pointers: 83), State Mutation (state_mutation: 40), Calls & Signatures With Arguments (args: 35)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `boot/freeldr/freeldr/arch/uefi/uefivid.c` -> Churn: **89.77%** | Cog Load: 84.0364% | Debt: 40.3468%
- `dll/win32/netcfgx/tcpipconf_notify.c` -> Churn: **85.66%** | Cog Load: 68.6001% | Debt: 8.5284%
- `win32ss/gdi/ntgdi/freetype.c` -> Churn: **85.66%** | Cog Load: 68.0082% | Debt: 19.817%
- `boot/freeldr/freeldr/ntldr/winldr.c` -> Churn: **81.07%** | Cog Load: 65.0292% | Debt: 56.9001%
- `boot/freeldr/freeldr/arch/uefi/uefihw.c` -> Churn: **75.87%** | Cog Load: 67.0697% | Debt: 86.1395%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `dll/win32/msvcrt/scanf.h` -> **Timo Kreuzer** (100.0% isolated ownership) | Magnitude: 13538.97
- `modules/rostests/winetests/user32/msg.c` -> **Carl J. Bialorucki** (100.0% isolated ownership) | Magnitude: 7131.74
- `win32ss/gdi/ntgdi/freetype.c` -> **Katayama Hirofumi MZ** (100.0% isolated ownership) | Magnitude: 6654.24
- `dll/win32/ole32/storage32.c` -> **Mikhail Tyukin** (100.0% isolated ownership) | Magnitude: 6572.34
- `dll/win32/winhttp/request.c` -> **winesync** (100.0% isolated ownership) | Magnitude: 6558.16

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `boot/armllb/crtsupp.c` -> **Severity: 1581.5** (Blast Radius: 15.815 * Doc Risk: 100.0%)
- `dll/win32/msvcrt/wcs.c` -> **Severity: 1355.1** (Blast Radius: 13.551 * Doc Risk: 100.0%)
- `dll/win32/msvcrt/file.c` -> **Severity: 981.5** (Blast Radius: 9.815 * Doc Risk: 100.0%)
- `dll/win32/msvcrt/string.c` -> **Severity: 975.5** (Blast Radius: 9.755 * Doc Risk: 100.0%)
- `modules/rosapps/templates/dialog/trace.c` -> **Severity: 865.0** (Blast Radius: 8.65 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 4278 literal sites + 120 sites through wrappers = 4398
- **`memory_alloc`:** 3890 literal sites + 2648 sites through wrappers = 6538
- **`panics_and_aborts`:** 2456 literal sites + 219 sites through wrappers = 2675

- `malloc` (macro, memory_alloc, via _malloc_dbg): 1905 call sites in 428 files -- `sdk/include/ucrt/crtdbg.h`
- `error` (function, debug_prints, primitive): 54 call sites in 1 files -- `sdk/tools/txt2nls/main.cpp`
- `error` (function, panics_and_aborts, primitive): 54 call sites in 1 files -- `sdk/tools/txt2nls/main.cpp`
- `cmd_alloc` (macro, memory_alloc, primitive): 48 call sites in 20 files -- `base/shell/cmd/cmddbg.h`
- `DEFARRAY` (macro, memory_alloc, primitive): 38 call sites in 4 files -- `dll/opengl/mesa/macros.h`
- `put_data` (function, memory_alloc, via check_output_buffer_space): 38 call sites in 3 files -- `sdk/tools/tools.h`
- `wstrdupa_utf8` (function, memory_alloc, primitive): 34 call sites in 3 files -- `dll/win32/msvcrt/msvcrt.h`
- `block_from_header` (function, panics_and_aborts, primitive): 27 call sites in 1 files -- `sdk/lib/ucrt/heap/debug_heap.cpp`
- `DxHeapMemAlloc` (macro, memory_alloc, primitive): 26 call sites in 7 files -- `dll/directx/ddraw/rosdraw.h`
- `new_attrib_node` (function, memory_alloc, primitive): 23 call sites in 1 files -- `dll/opengl/mesa/attrib.c`
- `MALLOC_STRUCT` (macro, memory_alloc, primitive): 22 call sites in 1 files -- `dll/opengl/mesa/attrib.c`
- `com_get_tlsdata` (function, memory_alloc, via InternalTlsAllocData): 21 call sites in 5 files -- `dll/win32/combase/combase_private.h`
*(+234 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 915903 call pairs -- scoped 19.3%, unique 39.7%, ambiguous 11.2%, external 29.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 796064 | 17.8% | 43.5% | 8.9% | 29.8% |
| cpp | 116453 | 29.0% | 14.9% | 27.0% | 29.1% |
| yacc | 1407 | 6.9% | 19.5% | 10.2% | 63.4% |
| python | 569 | 30.1% | 0.0% | 1.1% | 68.9% |
| assembly | 500 | 46.0% | 9.0% | 4.4% | 40.6% |
| javascript | 415 | 18.6% | 0.0% | 8.0% | 73.5% |
| html | 188 | 43.6% | 0.5% | 1.6% | 54.3% |
| livecode | 140 | 0.0% | 0.0% | 0.0% | 100.0% |
| perl | 103 | 21.4% | 0.0% | 0.0% | 78.6% |
| shell | 49 | 20.4% | 0.0% | 0.0% | 79.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 8662 source files by call graph, 5157 headers by include count, 2264 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `dll/win32/kernel32/client/except.c` | 1631 (+15 possible) | 7765 | 12739 |
| `dll/win32/kernel32/client/heapmem.c` | 1275 (+172 possible) | 4665 | 7875 |
| `boot/freeldr/bootsect/isoboot.S` | 1154 (+1 possible) | 10959 | 3153 |
| `sdk/lib/rtl/mem.c` | 1044 (+2 possible) | 2338 | 5203 |
| `modules/rostests/apitests/ntdll/sprintf.c` | 1040 | 2377 | 4415 |

| Header | Files that include it |
|---|---|
| `sdk/include/psdk/windef.h` | 1698 |
| `dll/win32/msvcrt/include/stdarg.h` | 1363 |
| `dll/win32/msvcrt/include/stdio.h` | 1130 |
| `sdk/include/wine/debug.h` | 1109 |
| `sdk/include/psdk/windows.h` | 624 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| openssl | 38 | 83 | 6 |
| mbedtls | 22 | 282 | 109 |
| uniscribe | 14 | 14 | 0 |
| zlib | 13 | 21 | 4 |
| glib | 9 | 19 | 16 |
| freetype | 5 | 97 | 42 |
| minizip | 4 | 14 | 0 |
| using | 4 | 4 | 0 |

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
