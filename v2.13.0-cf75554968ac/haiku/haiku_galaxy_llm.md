# ARCHITECTURAL_BRIEF: haiku
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/haiku/haiku.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 15612 analyzed artifact(s), 2811134 LOC.
- **Load-bearing artifact:** `src/tools/fs_shell/string.cpp` -- 3216 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/libs/iconv/converters.h` -- pulls in 145 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/add-ons/kernel/drivers/network/wlan/idualwifi7260/dev/pci/if_iwm.c` at magnitude 10767.56 (structural weight, not risk).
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
| Total Artifacts | 26100 |
| Analyzed Artifacts (Scanned) | 15612 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 10488 |
| Total LOC | 2811134 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 59.8% |
| Dominant Lang | CPP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6108 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.071 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 17.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 614 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CPP | 11768 | 1972563 | 75.4% |
| C | 3333 | 800065 | 21.3% |
| ASSEMBLY | 263 | 12811 | 1.7% |
| PLAINTEXT | 91 | 1 | 0.6% |
| SHELL | 59 | 3119 | 0.4% |
| HTML | 34 | 9150 | 0.2% |
| MARKDOWN | 16 | 0 | 0.1% |
| MAKEFILE | 12 | 4881 | 0.1% |
| PYTHON | 11 | 1470 | 0.1% |
| XML | 7 | 16 | 0.0% |
| YACC | 7 | 3919 | 0.0% |
| JSON | 3 | 285 | 0.0% |
| CSS | 2 | 885 | 0.0% |
| GLSL | 2 | 42 | 0.0% |
| JAVASCRIPT | 2 | 1751 | 0.0% |
| BMS | 1 | 13 | 0.0% |
| OBJECTIVE-C | 1 | 163 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 3 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 15608 |
| cp1252 | cp1252-fallback | 2 |
| latin-1 | latin-1-fallback | 1 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 32%, Large Core Modules (3) 18%, Parameter Forwarders Files 9%, Interface Declarations Files 8%, Large Core Modules 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 15504 | 99.3% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 106 | 0.7% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 10488*

**Composition by Extension & Reason:**
- `.catkeys`: 5250x Excluded (Unsupported Extension: '.catkeys'), 140x Unsupported Format (.catkeys), 33x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 1538x Unsupported Format (.undeterminable), 772x Excluded (Binary Format Detected), 164x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.h`: 306x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 303x Excluded (ignored directory: build), 40x Excluded (ignored directory: debug)
- `.cpp`: 253x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 81x Excluded (ignored directory: debug), 39x Excluded (ignored directory: build)
- `.rdef`: 319x Unsupported Format (.rdef), 20x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: debug)
- `.dox`: 228x Excluded (Unsupported Extension: '.dox')
- `.c`: 117x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: build), 1x Excluded (Embedded Hex Payload: 5456 hex tokens in 556 LOC)
- `.png`: 118x Excluded (Explicitly Denied Extension: '.png')
- `.rst`: 95x Excluded (Unsupported Extension: '.rst'), 15x Excluded (ignored directory: build), 2x Excluded (ignored directory: release)
- `.keymap`: 69x Unsupported Format (.keymap)
- `.ld`: 31x Unsupported Format (.ld)
- `.sh`: 24x Excluded (ignored directory: 3rdparty), 2x Excluded (ignored directory: build), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ini`: 2x Unsupported Format (.ini), 1x Excluded (Embedded Hex Payload: 3386 hex tokens in 1537 LOC), 1x Excluded (Embedded Hex Payload: 4064 hex tokens in 1895 LOC)
- `.html`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Saturation: Line 44 exceeds 500 chars), 1x Excluded (Saturation: Line 46 exceeds 500 chars)
- `.s`: 13x Excluded: Neighborhood Micro-Mass Limit Exceeded, 2x Excluded (ignored directory: debug)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 22.6 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.8 | 36.9 | 52.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 30.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 19.0 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 10.6 | 1.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 36.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 1.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 85.3 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 63.5 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 41455 | 5325 | 7 | `src/libs/iconv/aliases.h` |
| cleanup | 4639 | 1427 | 0 | `src/add-ons/kernel/file_systems/ntfs/utils/mkntfs.c` |
| guards | 144330 | 11000 | 23 | `src/libs/zydis/Zydis/Generated/FormatterStrings.inc` |
| danger | 29506 | 4473 | 4 | `src/system/boot/platform/amiga_m68k/rom_calls.h` |
| concurrency | 6100 | 1178 | 0 | `src/system/kernel/locks/lock.cpp` |
| connectivity | 48122 | 8042 | 6 | `src/system/libroot/stubbed/libroot_stubs.c` |
| io | 3928 | 617 | 0 | `src/add-ons/kernel/network/stack/net_socket.cpp` |
| crypto | 5 | 3 | 0 | `src/tests/kits/net/netservices2/testserver.py` |
| ipc | 1038 | 457 | 0 | `src/add-ons/kernel/busses/usb/ehci.cpp` |
| time | 195 | 54 | 0 | `src/system/libroot/stubbed/libroot_stubs.c` |
| serialization | 0 | 0 | 0 | - |
| regex | 102 | 28 | 0 | `src/tools/checkstyle/checkstyle.py` |
| events | 2902 | 472 | 0 | `src/add-ons/kernel/file_systems/userlandfs/kernel_add_on/Volume.cpp` |
| tests | 660 | 117 | 0 | `src/tests/system/libroot/posix/realtime_sem_test1.cpp` |
| docs | 9259 | 900 | 0 | `headers/libs/zydis/Zydis/DecoderTypes.h` |
| debt | 25345 | 3806 | 4 | `src/tests/system/libroot/posix/wcs_test.cpp` |
| mutation | 573104 | 10078 | 92 | `src/libs/x86emu/ops.c` |
| dead_code | 77066 | 7097 | 13 | `src/system/libroot/stubbed/libroot_stubs.c` |
| credential | 23 | 13 | 0 | `src/tests/kits/net/service/DataTest.cpp` |
| threat | 18 | 11 | 0 | `src/add-ons/kernel/file_systems/fat/encodings.cpp` |
| ml_ai | 938 | 335 | 0 | `src/tests/kits/opengl/demos/gears/gears.c` |
| ui | 699 | 30 | 0 | `docs/apps/mail/Public API/MailMessage.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **2.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/add-ons/kernel/network/stack/net_socket.cpp` (Hits: 309)
- `src/add-ons/kernel/busses/scsi/usb/ReadMe.html` (Hits: 154)
- `docs/apps/mail/spamdbm/index.html` (Hits: 129)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **string.cpp** (`src/tools/fs_shell/string.cpp`) — 3216 inbound connections
2. **kernel_export.cpp** (`src/tools/fs_shell/kernel_export.cpp`) — 2433 inbound connections
3. **SupportDefs.h** (`headers/os/support/SupportDefs.h`) — 1265 inbound connections
4. **Message.cpp** (`src/kits/app/Message.cpp`) — 1114 inbound connections
5. **malloc.cpp** (`src/libs/compat/freebsd_network/malloc.cpp`) — 1088 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **converters.h** (`src/libs/iconv/converters.h`) — 145 outbound dependencies
2. **MainWindow.cpp** (`src/apps/icon-o-matic/MainWindow.cpp`) — 75 outbound dependencies
3. **if_ath.c** (`src/add-ons/kernel/drivers/network/wlan/atheroswifi/dev/ath/if_ath.c`) — 65 outbound dependencies
4. **iflib.c** (`src/libs/compat/freebsd_iflib/iflib.c`) — 64 outbound dependencies
5. **if_ath_descdma.c** (`src/add-ons/kernel/drivers/network/wlan/atheroswifi/dev/ath/if_ath_descdma.c`) — 60 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_IO_vfscanf_internal` **(Many-Argument Workhorses)** (@ `src/system/libroot/posix/glibc/stdio-common/vfscanf.c`) -> Impact: **1770.3** | LOC: 2714
- `borrow_from_hole` **(Many-Argument Workhorses)** (@ `src/add-ons/kernel/file_systems/ntfs/libntfs/attrib.c`) -> Impact: **1535.7** | LOC: 2881
  * *Intent:* /* * Borrow space from adjacent hole for appending data * The hole may have to be split so that the end of hole is not * affected by cluster allocatio...
- `ServerApp::_DispatchMessage` **(Many-Argument Workhorses)** (@ `src/servers/app/ServerApp.cpp`) -> Impact: **1147.0** | LOC: 3057
  * *Intent:* */
- `rge_attach` **(Many-Argument Workhorses)** (@ `src/add-ons/kernel/drivers/network/ether/rtl8125/dev/pci/if_rge.c`) -> Impact: **752.0** | LOC: 2079
- `PicturePlayer::_Play` **(Many-Argument Workhorses)** (@ `src/kits/interface/PicturePlayer.cpp`) -> Impact: **741.7** | LOC: 792
- `ns_sprintrrf` **(Many-Argument Workhorses)** (@ `src/system/libnetwork/netresolv/nameser/ns_print.c`) -> Impact: **738.0** | LOC: 987
  * *Intent:* /*% * Convert the fields of an RR into presentation format. * * return: *\li Number of characters written to buf, or -1 (check errno). */
- `OutlineView::Draw` **(Many-Argument Workhorses)** (@ `src/kits/interface/ColumnListView.cpp`) -> Impact: **725.7** | LOC: 1956
- `ieee80211_ioctl_set80211` **(Many-Argument Workhorses)** (@ `src/libs/compat/freebsd_wlan/net80211/ieee80211_ioctl.c`) -> Impact: **677.0** | LOC: 819
- `ar9300_attach` **(Many-Argument Workhorses)** (@ `src/add-ons/kernel/drivers/network/wlan/atheroswifi/contrib/ath_hal/ar9300/ar9300_attach.c`) -> Impact: **592.7** | LOC: 1842
  * *Intent:* /* * Attach for an AR9300 part. */
- `big5_2003_wctomb` **(Many-Argument Workhorses)** (@ `src/libs/iconv/big5_2003.h`) -> Impact: **576.1** | LOC: 207

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/kits/interface` | 107 | 52709.98 | 42.55% | 91.77% |
| `src/add-ons/kernel/file_systems/ntfs/libntfs` | 73 | 45122.86 | 31.72% | 15.54% |
| `src/libs/libsolv/solv` | 65 | 37848.84 | 38.52% | 21.82% |
| `src/libs/compat/freebsd_wlan/net80211` | 78 | 37201.92 | 36.66% | 45.63% |
| `headers/libs/agg` | 121 | 28169.38 | 42.62% | 33.9% |
| `src/libs/iconv` | 203 | 27043.54 | 39.31% | 1.33% |
| `src/libs/compat/openbsd_wlan/net80211` | 35 | 19202.36 | 45.09% | 24.79% |
| `src/system/kernel` | 33 | 16832.18 | 38.81% | 63.52% |
| `src/servers/app` | 95 | 16275.44 | 20.47% | 43.31% |
| `src/bin` | 105 | 15503.12 | 47.86% | 31.32% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `headers/cpp/stdiostream.h` -> **100.0%** Exposure
- `headers/cpp/stl_hash_fun.h` -> **100.0%** Exposure
- `headers/cpp/stl_hash_map.h` -> **100.0%** Exposure
- `headers/cpp/stl_hash_set.h` -> **100.0%** Exposure
- `headers/cpp/strstream.h` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/system/libroot/stubbed/generate_stubs.py` -> **100.0%** Exposure
- `src/tools/checkstyle/checkstyle.py` -> **100.0%** Exposure
- `src/tools/generate_build_packages_repo.py` -> **100.0%** Exposure
- `headers/cpp/std/complext.cc` -> **100.0%** Exposure
- `headers/cpp/stl_algo.h` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/system/libroot/stubbed/libroot_stubs.c` -> **2534** Orphaned Functions | **0** Duplicates
- `src/system/libroot/stubbed/libroot_stubs_legacy.c` -> **2496** Orphaned Functions | **0** Duplicates
- `src/kits/debugger/dwarf/DebugInfoEntries.cpp` -> **322** Orphaned Functions | **0** Duplicates
- `src/add-ons/kernel/file_systems/udf/UdfStructures.h` -> **0** Orphaned Functions | **234** Duplicates
- `src/kits/interface/View.cpp` -> **222** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `src/tests/apps/haikudepot/DataIOUtilsTest.cpp` -> **99.9995%** Exposure
- `src/tests/apps/haikudepot/JwtTokenHelperTest.cpp` -> **99.6391%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `106` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `75413` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/add-ons/kernel/drivers/network/wlan/idualwifi7260/dev/pci/if_iwm.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.317)
- **Top Global Matches:** file_cluster_4: 6.317, file_cluster_6: 7.863, file_cluster_15: 13.987
- **Magnitude:** 10767.56 | **LOC:** 12375 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **34**; blast radius 0.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `iwm_rx_pkt` **(Many-Argument Workhorses)** (Impact: 206.0)
  * `iwm_attach` **(Many-Argument Workhorses)** (Impact: 167.9)
  * `iwm_tx` **(Many-Argument Workhorses)** (Impact: 154.2)
  * `iwm_rx_reorder` **(Many-Argument Workhorses)** (Impact: 139.4)
    * *Intent:* /* * Handle re-ordering of frames which were de-aggregated in hardware. * Returns 1 if the MPDU was ...
  * `iwm_read_firmware` **(Many-Argument Workhorses)** (Impact: 130.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 1719 instances
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 5495
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1556`, Structural Keywords (return/def/void/export) `structural_boundaries: 2205`, Calls & Signatures With Arguments `args: 698`, Function Declarations `func_start: 268`, Class / Struct Declarations `class_start: 472`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 67`, State Mutation `state_mutation: 2057`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 24`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 525`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 92`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 50):` if_iwmreg.h, if_iwmvar.h, pcireg.h, pcivar.h, bus.h, bpf.h, if.h, if_dl.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/add-ons/kernel/drivers/network/wlan/iaxwifi200/dev/pci/if_iwx.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.484)
- **Top Global Matches:** file_cluster_4: 6.484, file_cluster_6: 7.965, file_cluster_15: 14.133
- **Magnitude:** 10529.74 | **LOC:** 12292 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **27**; blast radius 0.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `iwx_rx_pkt` **(Many-Argument Workhorses)** (Impact: 244.2)
  * `iwx_attach` **(Many-Argument Workhorses)** (Impact: 201.8)
  * `iwx_read_firmware` **(Many-Argument Workhorses)** (Impact: 170.4)
  * `iwx_rx_reorder` **(Many-Argument Workhorses)** (Impact: 139.4)
    * *Intent:* /* * Handle re-ordering of frames which were de-aggregated in hardware. * Returns 1 if the MPDU was ...
  * `iwx_rx_frame` **(Many-Argument Workhorses)** (Impact: 115.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 1686 instances
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 5428
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1529`, Structural Keywords (return/def/void/export) `structural_boundaries: 2188`, Calls & Signatures With Arguments `args: 766`, Function Declarations `func_start: 258`, Class / Struct Declarations `class_start: 473`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 67`, State Mutation `state_mutation: 2056`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 14`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 502`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 84`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 43):` if_iwxreg.h, if_iwxvar.h, pcireg.h, pcivar.h, bus.h, bpf.h, if.h, if_dl.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/libs/x86emu/ops.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.69)
- **Top Global Matches:** file_cluster_4: 6.69, file_cluster_16: 9.986, file_cluster_15: 11.534
- **Magnitude:** 8287.56 | **LOC:** 12308 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.6%), Complexity Load (formerly Cognitive Load) (63.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `x86emuOp_opcF7_word_RM` **(Many-Argument Workhorses)** (Impact: 172.5)
    * *Intent:* ****************************************************************************/
  * `x86emuOp_opcFF_word_RM` **(Compute Cores)** (Impact: 127.4)
    * *Intent:* ****************************************************************************/
  * `x86emuOp_opcF6_byte_RM` **(Compute Cores)** (Impact: 73.4)
    * *Intent:* ****************************************************************************/
  * `x86emuOp_opc81_word_RM_IMM` **(Compute Cores)** (Impact: 54.0)
    * *Intent:* ****************************************************************************/
  * `x86emuOp_opc83_word_RM_IMM` **(Compute Cores)** (Impact: 53.5)
    * *Intent:* ****************************************************************************/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1586 instances
* *State Mutation (weighted view):* 5250
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1376`, Structural Keywords (return/def/void/export) `structural_boundaries: 700`, Calls & Signatures With Arguments `args: 546`, Function Declarations `func_start: 245`
* *Risk/State:* State Mutation `state_mutation: 2078`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 13`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 7):` x86emui.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/add-ons/kernel/file_systems/ntfs/libntfs/attrib.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.401)
- **Top Global Matches:** file_cluster_8: 11.401, file_cluster_3: 15.174, file_cluster_6: 23.074
- **Magnitude:** 7825.26 | **LOC:** 7256 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **26**; blast radius 0.095; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.8%)
- **Documentation Coverage:** 40.6015% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `borrow_from_hole` **(Many-Argument Workhorses)** (Impact: 1535.7)
    * *Intent:* /* * Borrow space from adjacent hole for appending data * The hole may have to be split so that the ...
  * `ntfs_attr_pwrite_i` **(Many-Argument Workhorses)** (Impact: 288.9)
    * *Intent:* * @b: data buffer to write to disk * * This function will write @count bytes from data buffer @b to ...
  * `ntfs_non_resident_attr_expand_i` **(Many-Argument Workhorses)** (Impact: 285.9)
    * *Intent:* /** * ntfs_non_resident_attr_expand - expand a non-resident, open ntfs attribute * @na: non-resident...
  * `ntfs_external_attr_find` **(Many-Argument Workhorses)** (Impact: 252.0)
    * *Intent:* * this is the correct place to insert it into, and if there is not enough * space, the attribute sho...
  * `ntfs_attr_update_mapping_pairs_i` **(Many-Argument Workhorses)** (Impact: 175.8)
    * *Intent:* /** * ntfs_attr_update_mapping_pairs_i - see ntfs_attr_update_mapping_pairs */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 951 instances
* *State Mutation (weighted view):* 2937
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 923`, Structural Keywords (return/def/void/export) `structural_boundaries: 320`, Calls & Signatures With Arguments `args: 128`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 101`, State Mutation `state_mutation: 1035`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 19`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 48`, Imports & Includes `import: 26`
* *Defense:* Documentation Blocks `doc: 48`, Immutability (const/readonly/final) `immutability_locks: 96`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.095
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 40):` attrib.h, attrlist.h, bitmap.h, compat.h, compress.h, config.h, debug.h, device.h...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `src/add-ons/kernel/drivers/network/wlan/iprowifi4965/dev/iwn/if_iwn.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.561)
- **Top Global Matches:** file_cluster_4: 7.561, file_cluster_16: 11.312, file_cluster_6: 12.382
- **Magnitude:** 6886.82 | **LOC:** 9250 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **40**; blast radius 0.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `iwn_config_specific` **(Many-Argument Workhorses)** (Impact: 405.0)
    * *Intent:* /* * Define specific configuration based on device id and subdevice id * pid : PCI device id */
  * `iwn_tx_data` **(Many-Argument Workhorses)** (Impact: 110.5)
  * `iwn_scan` **(Many-Argument Workhorses)** (Impact: 78.0)
  * `iwn_read_firmware_tlv` **(Many-Argument Workhorses)** (Impact: 72.2)
    * *Intent:* /* * Extract text and data sections from a TLV firmware image. */
  * `iwn4965_set_txpower` **(Many-Argument Workhorses)** (Impact: 68.1)
    * *Intent:* /* * Set TX power for current channel (each rate has its own power settings). * This function takes ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 1174 instances
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 3847
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1125`, Structural Keywords (return/def/void/export) `structural_boundaries: 1508`, Calls & Signatures With Arguments `args: 476`, Function Declarations `func_start: 203`, Class / Struct Declarations `class_start: 301`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 1499`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 43`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 40`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 56`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 68):` if_iwn_chip_cfg.h, if_iwn_debug.h, if_iwn_devid.h, if_iwn_ioctl.h, if_iwnreg.h, if_iwnvar.h, pcireg.h, pcivar.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/add-ons/kernel/file_systems/ntfs/libntfs/acls.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 8.651)
- **Top Global Matches:** file_cluster_3: 8.651, file_cluster_8: 16.549, file_cluster_6: 29.31
- **Magnitude:** 6541.46 | **LOC:** 4521 | **CtrlFlow:** 30.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 0.018; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.6%), Complexity Load (formerly Cognitive Load) (84.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 97.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ntfs_build_permissions_posix` **(Many-Argument Workhorses)** (Impact: 372.2)
    * *Intent:* /* * Build Posix permissions from an ACL * returns a pointer to the requested permissions * or a nul...
  * `buildacls_posix` **(Many-Argument Workhorses)** (Impact: 223.2)
    * *Intent:* * - grants to world (unless none) * - full privileges to administrator, always present * - full priv...
  * `buildacls` **(Many-Argument Workhorses)** (Impact: 221.6)
  * `ntfs_inherit_acl` **(Many-Argument Workhorses)** (Impact: 182.4)
    * *Intent:* /* * Copy the inheritable parts of an ACL * * Returns the size of the new ACL * or zero if nothing i...
  * `build_group_denials_grant` **(Many-Argument Workhorses)** (Impact: 169.8)
    * *Intent:* /* a grant ACE for group */ /* unless group-obj has the same rights as world */ /* but present if gr...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 1229 instances
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 3842
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 771`, Structural Keywords (return/def/void/export) `structural_boundaries: 241`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 48`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 1384`, TODO / Stub Markers `planned_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 16`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 181`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.018
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 17):` acls.h, config.h, errno.h, fcntl.h, grp.h, layout.h, misc.h, pwd.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/system/kernel/fs/vfs.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.709)
- **Top Global Matches:** file_cluster_4: 5.709, file_cluster_15: 10.023, file_cluster_12: 10.657
- **Magnitude:** 6450.5 | **LOC:** 10260 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 71.4%
- **Blast Radius:** changing it is visible to **35** in-repo importer(s); it depends on **55**; blast radius 0.08; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (67.0%), Guard Balance (formerly Safety Score) (64.2%)
- **Documentation Coverage:** 90.6344% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `common_fcntl` **(Many-Argument Workhorses)** (Impact: 170.5)
  * `fs_mount` **(Many-Argument Workhorses)** (Impact: 170.1)
    * *Intent:* // #pragma mark - General File System functions
  * `vnode_path_to_vnode` **(Many-Argument Workhorses)** (Impact: 146.6)
    * *Intent:* */
  * `common_file_io_vec_pages` **(Many-Argument Workhorses)** (Impact: 114.1)
    * *Intent:* */
  * `fs_unmount` **(Many-Argument Workhorses)** (Impact: 110.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 625 instances
* *Manual Memory Allocation (weighted view):* 9
* *State Mutation (weighted view):* 1913
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1313`, Structural Keywords (return/def/void/export) `structural_boundaries: 1492`, Calls & Signatures With Arguments `args: 396`, Function Declarations `func_start: 331`, Class / Struct Declarations `class_start: 207`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 49`, State Mutation `state_mutation: 663`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 18`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 137`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 55`
* *Defense:* Documentation Blocks `doc: 146`, Test Assertions `test: 5`, Locks & Synchronization `sync_locks: 109`, Immutability (const/readonly/final) `immutability_locks: 176`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.08
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 85):` vnode_store.h, AutoDeleter.h, AutoDeleterDrivers.h, EntryCache.h, IORequest.h, KPath.h, NodeMonitor.h, OS.h...
  * `Imported By (In-Degree: 35):` (Excluded from Brief to save tokens)

### `src/add-ons/kernel/file_systems/ntfs/libntfs/security.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.465)
- **Top Global Matches:** file_cluster_8: 6.465, file_cluster_6: 13.0, file_cluster_4: 21.701
- **Magnitude:** 5752.94 | **LOC:** 5414 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **23**; blast radius 0.02; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.7%)
- **Documentation Coverage:** 88.2812% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `access_check_posix` **(Many-Argument Workhorses)** (Impact: 129.0)
    * *Intent:* /* * Determine which access types to a file are allowed * according to the relation of current proce...
  * `ntfs_set_posix_acl` **(Many-Argument Workhorses)** (Impact: 86.8)
    * *Intent:* /* * Set a new access or default Posix ACL to a file * (or remove ACL if no input data) * Validity o...
  * `mergesecurityattr` **(Many-Argument Workhorses)** (Impact: 86.1)
    * *Intent:* /* * Merge a new security descriptor into the old one * and assign to designated file * * Returns TR...
  * `ntfs_get_posix_acl` **(Many-Argument Workhorses)** (Impact: 77.0)
    * *Intent:* /* * Get a Posix ACL * * returns size or -errno if there is a problem * if size was too small, no co...
  * `enter_cache` **(Many-Argument Workhorses)** (Impact: 76.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 1061 instances
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 3317
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 716`, Structural Keywords (return/def/void/export) `structural_boundaries: 384`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 72`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, State Mutation `state_mutation: 1195`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 48`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 180`, Resource Cleanup (close/free/dispose) `cleanup: 50`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 36):` acls.h, attrib.h, bitmap.h, cache.h, compat.h, config.h, dir.h, errno.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/libs/compat/freebsd_iflib/iflib.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.016)
- **Top Global Matches:** file_cluster_4: 5.016, file_cluster_16: 9.819, file_cluster_6: 10.796
- **Magnitude:** 5701.4 | **LOC:** 7285 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **64**; blast radius 0.02; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.6%), Complexity Load (formerly Cognitive Load) (72.1%)
- **Documentation Coverage:** 98.8971% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `iflib_device_register` **(Many-Argument Workhorses)** (Impact: 101.7)
  * `iflib_if_ioctl` **(Many-Argument Workhorses)** (Impact: 99.2)
  * `iflib_parse_header` **(Many-Argument Workhorses)** (Impact: 71.0)
  * `iflib_encap` **(Many-Argument Workhorses)** (Impact: 67.9)
  * `iflib_fl_refill` **(Many-Argument Workhorses)** (Impact: 57.2)
    * *Intent:* /** * iflib_fl_refill - refill an rxq free-buffer list * @ctx: the iflib context * @fl: the free lis...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 1086 instances
* *Async & Concurrency (weighted view):* 16
* *Manual Memory Allocation (weighted view):* 16
* *State Mutation (weighted view):* 3455
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 722`, Structural Keywords (return/def/void/export) `structural_boundaries: 726`, Calls & Signatures With Arguments `args: 254`, Function Declarations `func_start: 174`, Class / Struct Declarations `class_start: 139`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 1283`, FIXME / HACK Markers `fragile_debt: 29`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* Public / Exported Surface `api: 61`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 64`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 3`, Locks & Synchronization `sync_locks: 14`, Immutability (const/readonly/final) `immutability_locks: 20`, Resource Cleanup (close/free/dispose) `cleanup: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 75):` led.h, netmap_kern.h, pci_iov.h, pci_private.h, pcireg.h, pcivar.h, device_if.h, ifdi_if.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/system/libroot/stubbed/libroot_stubs.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.372)
- **Top Global Matches:** file_cluster_11: 5.372, file_cluster_2: 7.448, file_cluster_15: 7.826
- **Magnitude:** 5493.92 | **LOC:** 2710 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **112** in-repo importer(s); it depends on **1**; blast radius 0.1; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.0%), Connectivity (formerly Api Exposure) (19.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_Exit` **(Interface Declarations)** (Impact: 1.1)
  * `_IO_adjust_column` **(Interface Declarations)** (Impact: 1.1)
  * `_IO_adjust_wcolumn` **(Interface Declarations)** (Impact: 1.1)
  * `_IO_cleanup` **(Interface Declarations)** (Impact: 1.1)
  * `_IO_cookie_init` **(Interface Declarations)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2588`, Function Declarations `func_start: 2588`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 13`, Unreferenced Definitions `unreferenced_by_name: 2534`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 2588`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.1
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` symbol_versioning.h
  * `Imported By (In-Degree: 112):` (Excluded from Brief to save tokens)

### `src/system/libroot/stubbed/libroot_stubs_legacy.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.428)
- **Top Global Matches:** file_cluster_11: 5.428, file_cluster_2: 7.485, file_cluster_15: 7.862
- **Magnitude:** 5411.02 | **LOC:** 2705 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 0.026; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.0%), Connectivity (formerly Api Exposure) (19.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AddArray__Q28BPrivate8KMessagePCcUlPCvll` **(Interface Declarations)** (Impact: 1.1)
  * `AddData__Q28BPrivate8KMessagePCcUlPCvlb` **(Interface Declarations)** (Impact: 1.1)
  * `AddElement__Q28BPrivate13KMessageFieldPCvl` **(Interface Declarations)** (Impact: 1.1)
  * `AddElements__Q28BPrivate13KMessageFieldPCvll` **(Interface Declarations)** (Impact: 1.1)
  * `AddField__Q28BPrivate8KMessagePCcUllPQ28BPrivate13KMessageField` **(Interface Declarations)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2550`, Function Declarations `func_start: 2550`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 13`, Unreferenced Definitions `unreferenced_by_name: 2496`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 2550`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` symbol_versioning.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/add-ons/kernel/drivers/network/wlan/ralinkwifi/dev/usb/wlan/if_run.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.464)
- **Top Global Matches:** file_cluster_6: 5.464, file_cluster_4: 10.473, file_cluster_8: 14.627
- **Magnitude:** 5027.28 | **LOC:** 6444 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **43**; blast radius 0.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_read_eeprom` **(Many-Argument Workhorses)** (Impact: 102.2)
  * `run_init_locked` **(Many-Argument Workhorses)** (Impact: 89.0)
  * `run_select_chan_group` **(Many-Argument Workhorses)** (Impact: 85.1)
  * `run_rx_frame` **(Many-Argument Workhorses)** (Impact: 85.0)
  * `run_rt3593_set_chan` **(Many-Argument Workhorses)** (Impact: 84.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 859 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 2732
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 926`, Structural Keywords (return/def/void/export) `structural_boundaries: 884`, Calls & Signatures With Arguments `args: 466`, Function Declarations `func_start: 123`, Class / Struct Declarations `class_start: 172`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 1014`, TODO / Stub Markers `planned_debt: 11`, FIXME / HACK Markers `fragile_debt: 12`
* *Architecture:* Imports & Includes `import: 43`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 46`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 63):` usb.h, usb_debug.h, usbdi.h, if_runreg.h, if_runvar.h, bpf.h, ethernet.h, if.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `data/trust_db/haiku-2019.pub` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/system/kernel/vm/vm.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.345)
- **Top Global Matches:** file_cluster_4: 7.345, file_cluster_6: 8.717, file_cluster_12: 13.695
- **Magnitude:** 4835.26 | **LOC:** 7007 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **101** in-repo importer(s); it depends on **44**; blast radius 0.575; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.3%)
- **Documentation Coverage:** 93.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `vm_create_anonymous_area` **(Many-Argument Workhorses)** (Impact: 365.6)
    * *Intent:* */
  * `vm_soft_fault` **(Many-Argument Workhorses)** (Impact: 168.5)
    * *Intent:* */
  * `_vm_map_file` **(Many-Argument Workhorses)** (Impact: 136.6)
    * *Intent:* */
  * `cut_area` **(Many-Argument Workhorses)** (Impact: 132.8)
    * *Intent:* */
  * `map_backing_store` **(Many-Argument Workhorses)** (Impact: 124.3)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 455 instances
* *State Mutation (weighted view):* 1437
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 957`, Structural Keywords (return/def/void/export) `structural_boundaries: 597`, Calls & Signatures With Arguments `args: 162`, Function Declarations `func_start: 180`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 96`, State Mutation `state_mutation: 527`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 22`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 74`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 44`
* *Defense:* Documentation Blocks `doc: 40`, Test Assertions `test: 7`, Locks & Synchronization `sync_locks: 60`, Immutability (const/readonly/final) `immutability_locks: 97`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.575
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 75):` AutoDeleterDrivers.h, IORequest.h, KernelExport.h, OS.h, VMAddressSpaceLocking.h, VMAnonymousCache.h, VMAnonymousNoSwapCache.h, algorithm...
  * `Imported By (In-Degree: 101):` (Excluded from Brief to save tokens)

### `src/add-ons/kernel/drivers/network/ether/broadcom570x/dev/bge/if_bge.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.941)
- **Top Global Matches:** file_cluster_6: 5.941, file_cluster_4: 10.516, file_cluster_8: 15.026
- **Magnitude:** 4694.48 | **LOC:** 6864 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **39**; blast radius 0.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.9%), Guard Balance (formerly Safety Score) (72.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bge_attach` **(Many-Argument Workhorses)** (Impact: 269.8)
  * `bge_blockinit` **(Many-Argument Workhorses)** (Impact: 211.3)
  * `bge_ioctl` **(Many-Argument Workhorses)** (Impact: 105.9)
  * `bge_reset` **(Many-Argument Workhorses)** (Impact: 91.8)
  * `bge_encap` **(Many-Argument Workhorses)** (Impact: 82.0)
    * *Intent:* /* * Encapsulate an mbuf chain in the tx ring by coupling the mbuf data * pointers to descriptors. *...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 743 instances
* *State Mutation (weighted view):* 2404
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 921`, Structural Keywords (return/def/void/export) `structural_boundaries: 658`, Calls & Signatures With Arguments `args: 217`, Function Declarations `func_start: 106`, Class / Struct Declarations `class_start: 74`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 918`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 31`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 46):` if_bgereg.h, brgphyreg.h, mii.h, miivar.h, pcireg.h, pcivar.h, bus.h, resource.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/libs/libsolv/solv/solver.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.767)
- **Top Global Matches:** file_cluster_8: 5.767, file_cluster_6: 15.806, file_cluster_3: 21.095
- **Magnitude:** 4616.58 | **LOC:** 4234 | **CtrlFlow:** 31.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **13**; blast radius 0.04; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `solver_run_sat` **(Many-Argument Workhorses)** (Impact: 571.5)
    * *Intent:* /*------------------------------------------------------------------- * * solver_run_sat * * all rul...
  * `solver_solve` **(Many-Argument Workhorses)** (Impact: 358.3)
    * *Intent:* /* * * solve job queue * */
  * `solver_get_recommendations` **(Many-Argument Workhorses)** (Impact: 138.0)
  * `makeruledecisions` **(Compute Cores)** (Impact: 120.8)
    * *Intent:* /* * make assertion rules into decisions * * Go through rules and add direct assertions to the decis...
  * `analyze` **(Many-Argument Workhorses)** (Impact: 106.5)
    * *Intent:* /********************************************************************/ /* Analysis */ /*------------...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 723 instances
* *State Mutation (weighted view):* 2206
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 851`, Structural Keywords (return/def/void/export) `structural_boundaries: 369`, Calls & Signatures With Arguments `args: 164`, Function Declarations `func_start: 53`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 760`, FIXME / HACK Markers `fragile_debt: 11`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.04
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 24):` assert.h, bitmap.h, policy.h, pool.h, poolarch.h, solver.h, solver_private.h, solverdebug.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/add-ons/kernel/drivers/network/ether/dec21xxx/dev/de/if_de.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.337)
- **Top Global Matches:** file_cluster_6: 6.337, file_cluster_8: 11.249, file_cluster_4: 13.825
- **Magnitude:** 4583.94 | **LOC:** 5010 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **34**; blast radius 0.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tulip_srom_decode` **(Many-Argument Workhorses)** (Impact: 124.1)
  * `tulip_media_poll` **(Many-Argument Workhorses)** (Impact: 123.5)
  * `tulip_read_macaddr` **(Compute Cores)** (Impact: 89.2)
    * *Intent:* /* * This deals with the vagaries of the address roms and the * brain-deadness that various vendors ...
  * `tulip_pci_attach` **(Compute Cores)** (Impact: 73.6)
  * `tulip_rx_intr` **(Many-Argument Workhorses)** (Impact: 65.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 899 instances
* *State Mutation (weighted view):* 2881
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 735`, Structural Keywords (return/def/void/export) `structural_boundaries: 356`, Calls & Signatures With Arguments `args: 217`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 1083`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 35`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 152`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 39):` ddb.h, dc21040reg.h, if_devar.h, pcireg.h, pcivar.h, bus.h, bus_dma.h, resource.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/kits/interface/TextView.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.158)
- **Top Global Matches:** file_cluster_4: 6.158, file_cluster_6: 8.489, file_cluster_15: 13.336
- **Magnitude:** 4567.48 | **LOC:** 6184 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **104** in-repo importer(s); it depends on **32**; blast radius 0.097; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.4%), Complexity Load (formerly Cognitive Load) (86.8%), Guard Balance (formerly Safety Score) (69.8%)
- **Documentation Coverage:** 93.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BTextView::_HandleArrowKey` **(Many-Argument Workhorses)** (Impact: 164.5)
    * *Intent:* //! Handles when an arrow key is pressed.
  * `BTextView::_HandlePageKey` **(Many-Argument Workhorses)** (Impact: 124.7)
    * *Intent:* //! Handles when the Page Up, Page Down, Home, or End key is pressed.
  * `BTextView::MessageReceived` **(Compute Cores)** (Impact: 118.3)
  * `BTextView::_DrawLine` **(Many-Argument Workhorses)** (Impact: 105.2)
  * `BTextView::_FindLineBreak` **(Many-Argument Workhorses)** (Impact: 81.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 574 instances
* *State Mutation (weighted view):* 1845
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1030`, Structural Keywords (return/def/void/export) `structural_boundaries: 352`, Calls & Signatures With Arguments `args: 255`, Function Declarations `func_start: 207`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 697`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 12`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 176`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 32`
* *Defense:* Documentation Blocks `doc: 30`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 154`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.097
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 59):` Alignment.h, Application.h, Beep.h, Bitmap.h, Clipboard.h, ControlLook.h, Debug.h, Entry.h...
  * `Imported By (In-Degree: 104):` (Excluded from Brief to save tokens)

### `src/bin/mail_utils/spamdbm.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.732)
- **Top Global Matches:** file_cluster_8: 7.732, file_cluster_6: 10.662, file_cluster_4: 18.826
- **Magnitude:** 4543.56 | **LOC:** 7856 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **47**; blast radius 0.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ABSApp::ProcessScriptingMessage` **(Many-Argument Workhorses)** (Impact: 342.5)
    * *Intent:* with an "error" number and an "message" string with a description. */
  * `ABSApp::LoadSaveDatabase` **(Many-Argument Workhorses)** (Impact: 132.7)
    * *Intent:* */
  * `ABSApp::RecursivelyTokenizeMailComponent` **(Many-Argument Workhorses)** (Impact: 121.6)
    * *Intent:* their contents, up to the maximum depth specified. */
  * `CommanderLooper::ProcessArgs` **(Compute Cores)** (Impact: 99.3)
    * *Intent:* (so we can print the result). */
  * `ABSApp::AddPositionIOToDatabase` **(Many-Argument Workhorses)** (Impact: 93.5)
    * *Intent:* user. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 660 instances
* *State Mutation (weighted view):* 2263
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 900`, Structural Keywords (return/def/void/export) `structural_boundaries: 323`, Calls & Signatures With Arguments `args: 679`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 943`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 72`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 9`, Imports & Includes `import: 47`
* *Defense:* Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 117`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 85):` Alert.h, Application.h, Beep.h, Button.h, CheckBox.h, Cursor.h, Directory.h, Entry.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/libs/libsolv/solv/repodata.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.772)
- **Top Global Matches:** file_cluster_6: 6.772, file_cluster_4: 6.976, file_cluster_16: 14.99
- **Magnitude:** 4354.42 | **LOC:** 3328 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **15**; blast radius 0.025; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dataiterator_step` **(Compute Cores)** (Impact: 174.1)
  * `repodata_serialize_key` **(Many-Argument Workhorses)** (Impact: 121.2)
    * *Intent:* /*********************************/ /* internalalize some key into incore/vincore data */
  * `repodata_search` **(Many-Argument Workhorses)** (Impact: 98.3)
    * *Intent:* /* search a specific repodata */
  * `repodata_set_deltalocation` **(Many-Argument Workhorses)** (Impact: 81.8)
    * *Intent:* /* XXX: medianr is currently not stored */
  * `repodata_set_location` **(Many-Argument Workhorses)** (Impact: 69.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 710 instances
* *State Mutation (weighted view):* 2297
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 661`, Structural Keywords (return/def/void/export) `structural_boundaries: 377`, Calls & Signatures With Arguments `args: 111`, Function Declarations `func_start: 108`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 877`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 51`
* *Architecture:* Public / Exported Surface `api: 86`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 45`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 26):` assert.h, chksum.h, fnmatch.h, hash.h, pool.h, poolid_private.h, regex.h, repo.h...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/libs/compat/freebsd_wlan/net80211/ieee80211_ioctl.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.845)
- **Top Global Matches:** file_cluster_6: 7.845, file_cluster_8: 10.974, file_cluster_4: 15.124
- **Magnitude:** 4261.94 | **LOC:** 3750 | **CtrlFlow:** 31.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **22**; blast radius 0.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ieee80211_ioctl_set80211` **(Many-Argument Workhorses)** (Impact: 677.0)
  * `ieee80211_ioctl_get80211` **(Many-Argument Workhorses)** (Impact: 321.6)
  * `ieee80211_ioctl` **(Many-Argument Workhorses)** (Impact: 95.3)
  * `setmlme_common` **(Many-Argument Workhorses)** (Impact: 73.8)
  * `ieee80211_ioctl_setchannel` **(Many-Argument Workhorses)** (Impact: 46.0)
    * *Intent:* /* * Old api for setting the current channel; this is * deprecated because channel numbers are ambig...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 659 instances
* *State Mutation (weighted view):* 2016
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 874`, Structural Keywords (return/def/void/export) `structural_boundaries: 790`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 103`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 698`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 57`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 22`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 55`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 26):` ethernet.h, if.h, if_dl.h, if_media.h, if_private.h, if_var.h, ieee80211_input.h, ieee80211_ioctl.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/system/libroot/posix/glibc/regex/regexec.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.6)
- **Top Global Matches:** file_cluster_8: 6.6, file_cluster_6: 11.26, file_cluster_4: 19.82
- **Magnitude:** 4207.94 | **LOC:** 4327 | **CtrlFlow:** 24.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.019; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `re_search_internal` **(Many-Argument Workhorses)** (Impact: 329.7)
  * `check_node_accept_bytes` **(Many-Argument Workhorses)** (Impact: 174.4)
    * *Intent:* can only accept one byte. */
  * `group_nodes_into_DFAstates` **(Many-Argument Workhorses)** (Impact: 125.4)
    * *Intent:* /* Group all nodes belonging to STATE into several destinations.
  * `check_arrival` **(Many-Argument Workhorses)** (Impact: 109.6)
    * *Intent:* /* Check whether the node TOP_NODE at TOP_STR can arrive to the node
  * `build_trtable` **(Many-Argument Workhorses)** (Impact: 99.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 608 instances
* *State Mutation (weighted view):* 1846
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 702`, Structural Keywords (return/def/void/export) `structural_boundaries: 423`, Calls & Signatures With Arguments `args: 147`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 630`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Immutability (const/readonly/final) `immutability_locks: 168`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 8):` weight.h, shlib-compat.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/libs/libsolv/solv/rules.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.713)
- **Top Global Matches:** file_cluster_8: 7.713, file_cluster_3: 17.397, file_cluster_6: 19.462
- **Magnitude:** 4192.48 | **LOC:** 3693 | **CtrlFlow:** 34.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **14**; blast radius 0.021; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.6%), Guard Balance (formerly Safety Score) (77.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `solver_createcleandepsmap` **(Many-Argument Workhorses)** (Impact: 361.2)
    * *Intent:* * also remove B, as installing A will have pulled in B. * after this pass, we have a set of still in...
  * `solver_addrpmrulesforsolvable` **(Many-Argument Workhorses)** (Impact: 207.0)
    * *Intent:* * * Algorithm: 'visit all nodes of a graph'. The graph nodes are * solvables, the edges their depend...
  * `jobtodisablelist` **(Many-Argument Workhorses)** (Impact: 161.5)
  * `solver_ruleinfo` **(Many-Argument Workhorses)** (Impact: 125.8)
  * `solver_addchoicerules` **(Compute Cores)** (Impact: 103.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 611 instances
* *State Mutation (weighted view):* 1847
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 758`, Structural Keywords (return/def/void/export) `structural_boundaries: 360`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 625`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.021
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 28):` assert.h, bitmap.h, evr.h, policy.h, pool.h, poolarch.h, solver.h, solver_private.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/libs/zydis/Zydis/Decoder.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.907)
- **Top Global Matches:** file_cluster_8: 6.907, file_cluster_6: 11.536, file_cluster_4: 20.034
- **Magnitude:** 4164.3 | **LOC:** 5084 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 0.025; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.5%), Complexity Load (formerly Cognitive Load) (62.1%)
- **Documentation Coverage:** 53.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ZydisSetAVXInformation` **(Many-Argument Workhorses)** (Impact: 384.4)
    * *Intent:* * - Broadcast-factor (static and dynamic) * - Rounding-mode and SAE * - Mask mode * - Compressed 8-b...
  * `ZydisDecodeOperands` **(Many-Argument Workhorses)** (Impact: 293.8)
  * `ZydisSetOperandSizeAndElementInfo` **(Many-Argument Workhorses)** (Impact: 182.0)
    * *Intent:* /** * Sets the operand-size and element-specific information for the given operand. * * @param conte...
  * `ZydisSetAttributes` **(Many-Argument Workhorses)** (Impact: 155.5)
    * *Intent:* /** * Sets attributes for the given instruction. * * @param state A pointer to the `ZydisDecoderStat...
  * `ZydisCheckErrorConditions` **(Many-Argument Workhorses)** (Impact: 137.8)
    * *Intent:* /** * Checks for certain post-decode error-conditions. * * @param state A pointer to the `ZydisDecod...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 517 instances
* *State Mutation (weighted view):* 1695
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 843`, Structural Keywords (return/def/void/export) `structural_boundaries: 464`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 661`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 19`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 59`, Immutability (const/readonly/final) `immutability_locks: 142`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 9):` LibC.h, Decoder.h, DecoderData.h, SharedData.h, Status.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/add-ons/kernel/file_systems/ntfs/utils/mkntfs.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.03)
- **Top Global Matches:** file_cluster_6: 8.03, file_cluster_8: 13.691, file_cluster_4: 13.977
- **Magnitude:** 4107.42 | **LOC:** 4885 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **34**; blast radius 0.018; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.6%)
- **Documentation Coverage:** 5.3435% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mkntfs_create_root_structures` **(I/O & Config Routines)** (Impact: 125.8)
    * *Intent:* /** * mkntfs_create_root_structures - */
  * `insert_positioned_attr_in_mft_record` **(Many-Argument Workhorses)** (Impact: 113.6)
    * *Intent:* /** * insert_positioned_attr_in_mft_record * * Create a non-resident attribute with a predefined on ...
  * `insert_non_resident_attr_in_mft_record` **(Many-Argument Workhorses)** (Impact: 110.4)
    * *Intent:* /** * insert_non_resident_attr_in_mft_record * * Return 0 on success and -errno on error. */
  * `mkntfs_attr_find` **(Many-Argument Workhorses)** (Impact: 85.1)
    * *Intent:* * * ntfs_attr_find() only searches the specified mft record and it ignores the * presence of an attr...
  * `mkntfs_override_vol_params` **(Many-Argument Workhorses)** (Impact: 85.0)
    * *Intent:* /** * mkntfs_override_vol_params - */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 733 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 2433
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 593`, Structural Keywords (return/def/void/export) `structural_boundaries: 304`, Calls & Signatures With Arguments `args: 123`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 109`, State Mutation `state_mutation: 967`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 43`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 7`, Imports & Includes `import: 34`
* *Defense:* Documentation Blocks `doc: 56`, Immutability (const/readonly/final) `immutability_locks: 129`, Resource Cleanup (close/free/dispose) `cleanup: 67`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.018
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 47):` attrdef.h, attrib.h, bitmap.h, boot.h, bootsect.h, config.h, device.h, dir.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/libs/icon/generic/Container.h` (CPP) | Magnitude: 82.56 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 74), Calls & Signatures With Arguments (args: 24), Public / Exported Surface (api: 20)
- `headers/cpp/std/bastring.h` (CPP) | Magnitude: 287.1 | Delta: **0.136** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 317), Structural Keywords (return/def/void/export) (structural_boundaries: 311), Immutability (const/readonly/final) (immutability_locks: 156), Function Declarations (func_start: 118)
- `headers/tools/cppunit/TestUtils.h` (CPP) | Magnitude: 0.01 | Delta: **0.144** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Pointers & Addressing (pointers: 9), Immutability (const/readonly/final) (immutability_locks: 9), Calls & Signatures With Arguments (args: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `src/add-ons/kernel/bus_managers/isa/arch/ppc/isa_controller.c` (C) | Magnitude: 23.36 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 8)
- `src/add-ons/media/media-add-ons/usb_webcam/CamColorSpaceTransform.cpp` (CPP) | Magnitude: 17.54 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Function Declarations (func_start: 7), Unreferenced Definitions (unreferenced_by_name: 7)
- `src/tests/system/libroot/posix/realtime_sem_test1.cpp` (CPP) | Magnitude: 152.86 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 610), Test Assertions (test: 139), Variable Declarations (core_var_decl: 81), Pointers & Addressing (pointers: 64)
- `src/system/boot/platform/next_m68k/devices.cpp` (CPP) | Magnitude: 10.16 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 7), Function Declarations (func_start: 5)
- `headers/private/kernel/arch/arm64/arch_cpu.h` (CPP) | Magnitude: 8.94 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 65), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 60), Bitwise Operations (bitwise_ops: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/add-ons/kernel/bus_managers/hyperv/VMBusRequest.cpp` (CPP) | Magnitude: 62.28 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 57), State Mutation (state_mutation: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Pointers & Addressing (pointers: 11)
- `src/tests/add-ons/kernel/file_systems/shared/consistency_check/AdaptiveBuffering.h` (CPP) | Magnitude: 16.7 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Pointers & Addressing (pointers: 7), Calls & Signatures With Arguments (args: 2)
- `src/apps/tv/VideoNode.h` (CPP) | Magnitude: 17.04 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 39), Pointers & Addressing (pointers: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Immutability (const/readonly/final) (immutability_locks: 15)
- `headers/os/midi2/MidiProducer.h` (CPP) | Magnitude: 18.8 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Immutability (const/readonly/final) (immutability_locks: 22), Pointers & Addressing (pointers: 16)
- `src/libs/stdc++/legacy/iostream.cc` (CPP) | Magnitude: 771.82 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 292), Tab Indentation (indent_tabs: 231), Branches & Conditionals (branch: 186), Structural Keywords (return/def/void/export) (structural_boundaries: 136)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `headers/private/kernel/arch/m68k/stage2_priv.h` (CPP) | Magnitude: 15.64 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Pointers & Addressing (pointers: 14), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 6)
- `headers/private/kernel/arch/ppc/stage2_priv.h` (CPP) | Magnitude: 15.64 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Pointers & Addressing (pointers: 14), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 6)
- `src/system/boot/loader/file_systems/fat/File.h` (CPP) | Magnitude: 3.68 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 20), Tab Indentation (indent_tabs: 19), Pointers & Addressing (pointers: 14), Calls & Signatures With Arguments (args: 7)
- `headers/private/kernel/arch/riscv64/arch_vm_translation_map.h` (CPP) | Magnitude: 5.7 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 4), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 3), Global State (globals: 3)
- `src/system/kernel/arch/arm64/PMAPPhysicalPageMapper.h` (CPP) | Magnitude: 13.2 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Calls & Signatures With Arguments (args: 10), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/add-ons/kernel/busses/scsi/usb/proto_bulk.c` (C) | Magnitude: 200.76 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 185), Pointers & Addressing (pointers: 114), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Branches & Conditionals (branch: 36)
- `src/apps/showimage/ShowImageView.cpp` (CPP) | Magnitude: 1074.94 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1010), Branches & Conditionals (branch: 250), Variable Declarations (core_var_decl: 186), Pointers & Addressing (pointers: 184)
- `src/add-ons/kernel/bus_managers/isa/arch/arm/isa_controller.c` (C) | Magnitude: 23.34 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 8)
- `src/add-ons/kernel/bus_managers/isa/arch/arm64/isa_controller.c` (C) | Magnitude: 23.34 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 8)
- `src/add-ons/kernel/bus_managers/isa/arch/m68k/isa_controller.c` (C) | Magnitude: 23.34 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/add-ons/accelerants/radeon/CP.h` (C) | Magnitude: 16.82 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 23), Pointers & Addressing (pointers: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 12), State Mutation (state_mutation: 8)
- `src/add-ons/kernel/drivers/network/wlan/atheroswifi/dev/ath/if_ath_led.c` (C) | Magnitude: 28.92 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Imports & Includes (import: 47), Pointers & Addressing (pointers: 38), Tab Indentation (indent_tabs: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 13)
- `src/add-ons/kernel/file_systems/ntfs/libntfs/ntfstime.h` (C) | Magnitude: 28.72 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Preprocessor Directives & Macros (macros: 12), State Mutation (state_mutation: 9)
- `src/system/libroot/posix/musl/math/asin.c` (C) | Magnitude: 45.7 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 35), Variable Declarations (core_var_decl: 22), snake_case Names (design_snake_case: 12), State Mutation (state_mutation: 11)
- `src/system/libroot/posix/musl/math/log.c` (C) | Magnitude: 81.16 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 51), State Mutation (state_mutation: 30), Variable Declarations (core_var_decl: 28), snake_case Names (design_snake_case: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `headers/os/arch/m68k/arch_debugger.h` (CPP) | Magnitude: 15.48 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Preprocessor Directives & Macros (macros: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Class / Struct Declarations (class_start: 1)
- `src/system/libroot/posix/glibc/libio/fputwc_u.c` (C) | Magnitude: 5.26 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Imports & Includes (import: 2), Branches & Conditionals (branch: 1)
- `src/kits/textencoding/character_sets.cpp` (CPP) | Magnitude: 33.3 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 148), Immutability (const/readonly/final) (immutability_locks: 64), Pointers & Addressing (pointers: 32), Global State (globals: 31)
- `headers/os/drivers/pcmcia/ss.h` (CPP) | Magnitude: 16.66 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 39), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 38), Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 18)
- `src/system/libroot/posix/musl/math/nearbyint.c` (C) | Magnitude: 10.92 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 7), Calls & Signatures With Arguments (args: 3), Preprocessor Directives & Macros (macros: 3), State Mutation (state_mutation: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/add-ons/input_server/methods/pen/PenInputInkWindow.h` (CPP) | Magnitude: 16.34 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Tab Indentation (indent_tabs: 9), Calls & Signatures With Arguments (args: 2), Class / Struct Declarations (class_start: 2)
- `src/tests/kits/media/BufferTest.cpp` (CPP) | Magnitude: 22.66 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 47), Pointers & Addressing (pointers: 27), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 15)
- `src/add-ons/kernel/drivers/disk/nvme/libnvme/nvme_spec.h` (C) | Magnitude: 87.44 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 661), Variable Declarations (core_var_decl: 209), UPPER_CASE Names (design_upper_case: 209), Structural Keywords (return/def/void/export) (structural_boundaries: 163)
- `headers/private/app/RegistrarDefs.h` (CPP) | Magnitude: 17.66 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 99), Variable Declarations (core_var_decl: 89), UPPER_CASE Names (design_upper_case: 89), Long Names (design_long_vars: 36)
- `headers/private/package/hpkg/Stacker.h` (CPP) | Magnitude: 14.1 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Pointers & Addressing (pointers: 5), Function Declarations (func_start: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/libs/compat/freebsd_network/dev/mii/mii.c` (C) | Magnitude: 486.28 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 318), Pointers & Addressing (pointers: 152), State Mutation (state_mutation: 88), Structural Keywords (return/def/void/export) (structural_boundaries: 80)
- `src/apps/softwareupdater/SoftwareUpdaterWindow.cpp` (CPP) | Magnitude: 686.88 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 874), Pointers & Addressing (pointers: 239), Branches & Conditionals (branch: 167), Variable Declarations (core_var_decl: 167)
- `src/kits/package/FetchFileJob.cpp` (CPP) | Magnitude: 166.28 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 125), Branches & Conditionals (branch: 45), Immutability (const/readonly/final) (immutability_locks: 24), Variable Declarations (core_var_decl: 24)
- `src/apps/haikudepot/ui/ToLatestUserUsageConditionsWindow.cpp` (CPP) | Magnitude: 128.7 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 219), Branches & Conditionals (branch: 39), Pointers & Addressing (pointers: 37), Calls & Signatures With Arguments (args: 30)
- `src/add-ons/kernel/drivers/network/wlan/atheroswifi/dev/ath/ath_hal/ar9002/ar9280_olc.c` (C) | Magnitude: 312.46 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 160), Pointers & Addressing (pointers: 63), State Mutation (state_mutation: 57), Branches & Conditionals (branch: 40)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `src/add-ons/kernel/file_systems/packagefs/indices/NameIndex.h` (CPP) | Magnitude: 16.62 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 21), Tab Indentation (indent_tabs: 18), Calls & Signatures With Arguments (args: 6), Class / Struct Declarations (class_start: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/bin/package/command_dump.cpp` (CPP) | Magnitude: 138.44 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 134), Branches & Conditionals (branch: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 24), State Mutation (state_mutation: 15)
- `src/add-ons/kernel/drivers/network/wlan/atheroswifi/contrib/ath_hal/ar9300/ar9300_eeprom.c` (C) | Magnitude: 34.48 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2674), Pointers & Addressing (pointers: 759), State Mutation (state_mutation: 638), Branches & Conditionals (branch: 523)
- `src/apps/icon-o-matic/gui/GradientControl.cpp` (CPP) | Magnitude: 520.48 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 415), Branches & Conditionals (branch: 117), State Mutation (state_mutation: 93), Variable Declarations (core_var_decl: 93)
- `src/add-ons/kernel/drivers/graphics/intel_extreme/device.cpp` (CPP) | Magnitude: 192.44 | Delta: **0.149** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 224), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Branches & Conditionals (branch: 45), Pointers & Addressing (pointers: 41)
- `src/preferences/appearance/ColorsView.cpp` (CPP) | Magnitude: 165.02 | Delta: **0.15** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 241), Pointers & Addressing (pointers: 71), Branches & Conditionals (branch: 47), Variable Declarations (core_var_decl: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `src/add-ons/kernel/bus_managers/scsi/scsi_internal.h` (CPP) | Magnitude: 18.5 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 92), Pointers & Addressing (pointers: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Preprocessor Directives & Macros (macros: 18)
- `src/system/libroot/posix/musl/string/stpcpy.c` (C) | Magnitude: 48.78 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 18), State Mutation (state_mutation: 12), Tab Indentation (indent_tabs: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 7)
- `src/system/kernel/device_manager/IORequest.h` (CPP) | Magnitude: 116.78 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 227), Structural Keywords (return/def/void/export) (structural_boundaries: 110), Function Declarations (func_start: 48), Immutability (const/readonly/final) (immutability_locks: 47)
- `headers/private/storage/ResourcesContainer.h` (CPP) | Magnitude: 16.64 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 18), Immutability (const/readonly/final) (immutability_locks: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Pointers & Addressing (pointers: 8)
- `headers/os/drivers/pcmcia/k_compat.h` (CPP) | Magnitude: 16.4 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 114), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 112), Pointers & Addressing (pointers: 21), Bitwise Operations (bitwise_ops: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_8
- `src/add-ons/kernel/drivers/network/wlan/aironetwifi/dev/an/if_an.c` (C) | Magnitude: 3173.9 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 2309), Pointers & Addressing (pointers: 1112), Structural Keywords (return/def/void/export) (structural_boundaries: 636), State Mutation (state_mutation: 634)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/add-ons/kernel/drivers/network/ether/jmicron2x0/dev/mii/jmphy.c` (C) | Magnitude: 236.16 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 175), Bitwise Operations (bitwise_ops: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 54), State Mutation (state_mutation: 48)
- `src/libs/bsd/daemon.c` (C) | Magnitude: 36.94 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 35), Branches & Conditionals (branch: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Pointers & Addressing (pointers: 6)
- `src/add-ons/accelerants/et6x00/SetDisplayMode.c` (C) | Magnitude: 45.0 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Pointers & Addressing (pointers: 13), Branches & Conditionals (branch: 10), State Mutation (state_mutation: 10)
- `src/libs/libsolv/solv/chksum.c` (C) | Magnitude: 146.72 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 124), Pointers & Addressing (pointers: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Branches & Conditionals (branch: 38)
- `src/tests/kits/interface/pictureprint/DumpPrintJob.cpp` (CPP) | Magnitude: 42.24 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 54), Branches & Conditionals (branch: 13), Print / Console Output (debug_prints: 12), Variable Declarations (core_var_decl: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/system/kernel/vm/vm.cpp` -> Churn: **100.0%** | Cog Load: 76.2781% | Debt: 56.3165%
- `src/kits/interface/PicturePlayer.cpp` -> Churn: **60.85%** | Cog Load: 27.7919% | Debt: 99.1427%
- `src/system/kernel/vm/vm_page.cpp` -> Churn: **60.85%** | Cog Load: 80.8395% | Debt: 42.6276%
- `src/system/kernel/vm/VMCache.cpp` -> Churn: **57.01%** | Cog Load: 33.0525% | Debt: 98.6851%
- `src/system/kernel/arch/x86/paging/X86VMTranslationMap.cpp` -> Churn: **56.56%** | Cog Load: 21.5527% | Debt: 99.8073%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/add-ons/kernel/drivers/network/wlan/idualwifi7260/dev/pci/if_iwm.c` -> **Augustin Cavalier** (100.0% isolated ownership) | Magnitude: 10767.56
- `src/add-ons/kernel/drivers/network/wlan/iaxwifi200/dev/pci/if_iwx.c` -> **Augustin Cavalier** (100.0% isolated ownership) | Magnitude: 10529.74
- `src/add-ons/kernel/drivers/network/wlan/iprowifi4965/dev/iwn/if_iwn.c` -> **Augustin Cavalier** (100.0% isolated ownership) | Magnitude: 6886.82
- `src/libs/compat/freebsd_iflib/iflib.c` -> **Augustin Cavalier** (100.0% isolated ownership) | Magnitude: 5701.4
- `src/add-ons/kernel/drivers/network/wlan/ralinkwifi/dev/usb/wlan/if_run.c` -> **Augustin Cavalier** (100.0% isolated ownership) | Magnitude: 5027.28

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `headers/os/support/SupportDefs.h` -> **Severity: 5141.9** (Blast Radius: 51.419 * Doc Risk: 100.0%)
- `src/tools/fs_shell/string.cpp` -> **Severity: 1188.1** (Blast Radius: 11.881 * Doc Risk: 100.0%)
- `src/tools/fs_shell/kernel_export.cpp` -> **Severity: 707.1** (Blast Radius: 7.071 * Doc Risk: 100.0%)
- `headers/os/interface/Rect.h` -> **Severity: 518.5** (Blast Radius: 5.185 * Doc Risk: 100.0%)
- `headers/os/support/Referenceable.h` -> **Severity: 471.3** (Blast Radius: 4.713 * Doc Risk: 100.0%)

- **Mainframe skeleton completeness:** n/a (no channel has facts) (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: none.

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 13999 literal sites + 423 sites through wrappers = 14422
- **`memory_alloc`:** 19634 literal sites + 2504 sites through wrappers = 22138
- **`panics_and_aborts`:** 2184 literal sites + 255 sites through wrappers = 2439

- `malloc` (macro, memory_alloc, via _malloc): 899 call sites in 455 files -- `src/add-ons/kernel/file_systems/fat/bsd/sys/malloc.h`
- `T` (macro, memory_alloc, primitive): 222 call sites in 13 files -- `src/add-ons/kernel/file_systems/bfs/BlockAllocator.cpp`
- `err` (function, debug_prints, primitive): 177 call sites in 18 files -- `src/tests/system/network/ufunc.c`
- `err` (function, panics_and_aborts, primitive): 177 call sites in 18 files -- `src/tests/system/network/ufunc.c`
- `ntfs_malloc` (function, memory_alloc, primitive): 137 call sites in 24 files -- `src/add-ons/kernel/file_systems/ntfs/libntfs/misc.c`
- `solv_calloc` (function, memory_alloc, primitive): 72 call sites in 18 files -- `src/libs/libsolv/solv/util.c`
- `XDROutPacketAddInt32` (function, memory_alloc, via XDROutPacketGrow): 66 call sites in 2 files -- `src/add-ons/kernel/file_systems/nfs/XDROutPacket.c`
- `FF` (macro, memory_alloc, via F): 64 call sites in 4 files -- `src/add-ons/mail_daemon/inbound_protocols/pop3/md5c.c`
- `II` (macro, memory_alloc, via I): 64 call sites in 4 files -- `src/add-ons/mail_daemon/inbound_protocols/pop3/md5c.c`
- `R3` (macro, memory_alloc, via I): 56 call sites in 3 files -- `src/libs/compat/openbsd_wlan/crypto/sha1.c`
- `map_init` (function, memory_alloc, via solv_calloc): 50 call sites in 7 files -- `src/libs/libsolv/solv/bitmap.c`
- `R0` (macro, memory_alloc, via F): 48 call sites in 3 files -- `src/libs/compat/openbsd_wlan/crypto/sha1.c`
*(+321 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 501607 call pairs -- scoped 41.4%, unique 15.6%, ambiguous 24.2%, external 18.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| cpp | 375930 | 48.6% | 9.5% | 28.8% | 13.1% |
| c | 124273 | 20.2% | 34.2% | 10.5% | 35.1% |
| python | 442 | 20.4% | 0.0% | 7.5% | 72.2% |
| javascript | 308 | 8.4% | 0.0% | 0.0% | 91.6% |
| shell | 302 | 11.9% | 0.0% | 0.0% | 88.1% |
| yacc | 278 | 0.0% | 21.2% | 40.3% | 38.5% |
| assembly | 73 | 63.0% | 12.3% | 6.8% | 17.8% |
| html | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 7815 source files by call graph, 7257 headers by include count, 540 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/tools/fs_shell/string.cpp` | 3216 | 9781 | 8668 |
| `src/tools/fs_shell/kernel_export.cpp` | 2433 | 11338 | 8584 |
| `src/libs/compat/freebsd_network/malloc.cpp` | 1088 | 2854 | 2780 |
| `src/tools/fs_shell/stdio.cpp` | 769 | 1212 | 2328 |
| `src/tools/fs_shell/unistd.cpp` | 630 | 1582 | 1611 |

| Header | Files that include it |
|---|---|
| `src/system/libroot/posix/glibc/include/bits/stdio.h` | 2440 |
| `src/system/libroot/posix/glibc/include/string.h` | 2204 |
| `src/system/libroot/posix/glibc/include/stdlib.h` | 1614 |
| `src/add-ons/kernel/file_systems/packagefs/util/String.h` | 910 |
| `headers/os/kernel/OS.h` | 853 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| icu | 35 | 129 | 29 |
| freetype | 12 | 60 | 22 |
| openssl | 11 | 86 | 66 |
| ar5212 | 9 | 9 | 0 |
| zlib | 9 | 32 | 8 |
| coretext | 6 | 73 | 14 |
| Generated | 4 | 5 | 0 |
| package | 4 | 4 | 0 |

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
