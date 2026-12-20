# ARCHITECTURAL_BRIEF: circuitpython
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/adafruit/circuitpython` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 7149 analyzed artifact(s), 397608 LOC.
- **Load-bearing artifact:** `py/obj.h` -- 984 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `ports/stm/hal_conf/stm32h7xx_hal_conf.h` -- pulls in 60 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lib/oofatfs/ff.c` at magnitude 8784.58 (structural weight, not risk).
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
| Total Artifacts | 8374 |
| Analyzed Artifacts (Scanned) | 7149 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1225 |
| Total LOC | 397608 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 85.4% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5157 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1964 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 8.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 6.1537 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 366 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 4864 | 325213 | 68.0% |
| EMBEDDED_PYTHON | 953 | 24991 | 13.3% |
| MAKEFILE | 654 | 13669 | 9.1% |
| PYTHON | 502 | 28560 | 7.0% |
| MARKDOWN | 57 | 0 | 0.8% |
| PLAINTEXT | 27 | 1 | 0.4% |
| YAML | 22 | 1083 | 0.3% |
| CSV | 21 | 668 | 0.3% |
| HTML | 10 | 598 | 0.1% |
| SHELL | 9 | 784 | 0.1% |
| CPP | 8 | 1077 | 0.1% |
| ASSEMBLY | 6 | 192 | 0.1% |
| XML | 5 | 0 | 0.1% |
| JSON | 4 | 210 | 0.1% |
| JAVASCRIPT | 4 | 456 | 0.1% |
| CSS | 2 | 72 | 0.0% |
| CSHARP | 1 | 34 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 1 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 7144 |
| utf-8 | bom | 3 |
| cp1252 | cp1252-fallback | 1 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 44%, Data / Markup / Trivial 28%, Parameter Forwarders Files 7%, Large Core Modules (3) 5%, Encapsulated Accessors Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 7063 | 98.8% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 83 | 1.2% |
| Static: Minified & Vendor Opaque Mass | 2 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1225*

**Composition by Extension & Reason:**
- `.exp`: 381x Excluded (Unsupported Extension: '.exp')
- `no_extension`: 250x Unsupported Format (.undeterminable), 14x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Binary Format Detected)
- `.h`: 7x Excluded (Machine-Generated Source Code Signature: 27 LOC), 6x Excluded (Machine-Generated Source Code Signature: 45 LOC), 4x Excluded (Machine-Generated Source Code Signature: 22 LOC)
- `.ld`: 66x Excluded (Unsupported Extension: '.ld')
- `.defaults`: 45x Excluded (Unsupported Extension: '.defaults')
- `.toml`: 37x Excluded (Unsupported Extension: '.toml')
- `.rst`: 24x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 9x Excluded (Unsupported Extension: '.rst')
- `.png`: 31x Excluded (Explicitly Denied Extension: '.png')
- `.py`: 11x Excluded (ignored directory: coverage), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 526 LOC)
- `.license`: 20x Excluded (Unsupported Extension: '.license'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.license)
- `.conf`: 22x Excluded (Unsupported Extension: '.conf')
- `.po`: 21x Excluded (Unsupported Extension: '.po')
- `.wav`: 18x Excluded (Explicitly Denied Extension: '.wav')
- `.c`: 2x Excluded (Machine-Generated Source Code Signature: 356 LOC), 2x Excluded (Machine-Generated Source Code Signature: 150 LOC), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mk`: 3x Statistical Anomaly (Z-Score: -4.78 < -4.55), 2x Statistical Anomaly (Z-Score: -7.93 < -4.55), 2x Statistical Anomaly (Z-Score: -8.53 < -4.55)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 9.2 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 98.0 | 20.0 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 10.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 7.1 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 10.0 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 15.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.9 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.2 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.7 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 30.4 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 99.4 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 6275 | 1085 | 1 | `lib/cmsis/inc/core_armv81mml.h` |
| cleanup | 651 | 204 | 0 | `tools/cpboard.py` |
| guards | 27501 | 3237 | 9 | `lib/littlefs/lfs2.c` |
| danger | 5015 | 1098 | 1 | `ports/raspberrypi/Makefile` |
| concurrency | 1424 | 156 | 0 | `tests/extmod/asyncio_gather.py` |
| connectivity | 20606 | 2912 | 8 | `py/obj.h` |
| io | 1496 | 280 | 0 | `tools/pyboard.py` |
| crypto | 13 | 11 | 0 | `tools/gen_crt_bundle.py` |
| ipc | 710 | 67 | 0 | `ports/raspberrypi/common-hal/socketpool/Socket.c` |
| time | 78 | 25 | 0 | `tests/run-multitests.py` |
| serialization | 152 | 39 | 0 | `tests/extmod/json_loads.py` |
| regex | 202 | 69 | 0 | `tools/board_stubs/build_board_specific_stubs/board_stub_builder.py` |
| events | 149 | 40 | 0 | `ports/zephyr-cp/cptools/cpbuild.py` |
| tests | 314 | 53 | 0 | `ports/zephyr-cp/tests/zephyr_display/test_zephyr_display.py` |
| docs | 6532 | 297 | 0 | `ports/nordic/bluetooth/s140_nrf52_7.0.1/s140_nrf52_7.0.1_API/include/ble_gap.h` |
| debt | 10244 | 1623 | 4 | `tools/mpy-tool.py` |
| mutation | 84678 | 3157 | 26 | `lib/oofatfs/ff.c` |
| dead_code | 7250 | 1395 | 2 | `ports/zephyr-cp/common-hal/wifi/Radio.c` |
| credential | 6 | 5 | 0 | `ports/zephyr-cp/cptools/zephyr2cp.py` |
| threat | 124 | 28 | 0 | `tests/extmod/deflate_decompress.py` |
| ml_ai | 493 | 164 | 0 | `tests/basics/struct1.py` |
| ui | 89 | 19 | 0 | `supervisor/shared/web_workflow/static/directory.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tools/pyboard.py` (Hits: 43)
- `tools/board_stubs/build_board_specific_stubs/board_stub_builder.py` (Hits: 40)
- `tools/cpboard.py` (Hits: 36)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **obj.h** (`py/obj.h`) — 984 inbound connections
2. **runtime.h** (`py/runtime.h`) — 866 inbound connections
3. **__init__.h** (`shared-bindings/board/__init__.h`) — 700 inbound connections
4. **board.h** (`supervisor/board.h`) — 675 inbound connections
5. **runtime.c** (`py/runtime.c`) — 551 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **stm32h7xx_hal_conf.h** (`ports/stm/hal_conf/stm32h7xx_hal_conf.h`) — 60 outbound dependencies
2. **main.c** (`main.c`) — 58 outbound dependencies
3. **port.c** (`ports/espressif/supervisor/port.c`) — 51 outbound dependencies
4. **stm32l4xx_hal_conf.h** (`ports/stm/hal_conf/stm32l4xx_hal_conf.h`) — 50 outbound dependencies
5. **stm32f7xx_hal_conf.h** (`ports/stm/hal_conf/stm32f7xx_hal_conf.h`) — 48 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `dir_alloc` **(Many-Argument Workhorses)** (@ `lib/oofatfs/ff.c`) -> Impact: **1051.4** | LOC: 1940
  * *Intent:* /*-----------------------------------------------------------------------*/ /* Directory handling - Reserve a block of directory entries */ /*--------...
- `lfs2_file_rawopencfg` **(Many-Argument Workhorses)** (@ `lib/littlefs/lfs2.c`) -> Impact: **828.2** | LOC: 1868
  * *Intent:* /// Top level file operations ///
- `do_all_the_things` **(Many-Argument Workhorses)** (@ `tools/analyze_heap_dump.py`) -> Impact: **664.7** | LOC: 675
- `f_mkfs` **(Many-Argument Workhorses)** (@ `lib/oofatfs/ff.c`) -> Impact: **463.4** | LOC: 498
  * *Intent:* /*-----------------------------------------------------------------------*/ /* Create an FAT/exFAT volume */ /*---------------------------------------...
- `emit_inline_thumb_op` **(Many-Argument Workhorses)** (@ `py/emitinlinethumb.c`) -> Impact: **405.2** | LOC: 411
- `parse_compile_execute` **(Many-Argument Workhorses)** (@ `shared/runtime/pyexec.c`) -> Impact: **360.3** | LOC: 767
  * *Intent:* // parses, compiles and executes the code in the lexer // frees the lexer before returning // EXEC_FLAG_PRINT_EOF prints 2 EOF chars: 1 after normal o...
- `mp_obj_str_format_helper` **(Many-Argument Workhorses)** (@ `py/objstr.c`) -> Impact: **345.4** | LOC: 452
- `common_hal_busio_uart_construct` **(Many-Argument Workhorses)** (@ `ports/atmel-samd/common-hal/busio/UART.c`) -> Impact: **290.3** | LOC: 286
  * *Intent:* // shared-bindings validates that the tx and rx are not both missing, // and that the pins are distinct.
- `common_hal_picodvi_framebuffer_construct` **(Many-Argument Workhorses)** (@ `ports/raspberrypi/common-hal/picodvi/Framebuffer_RP2350.c`) -> Impact: **267.2** | LOC: 369
- `common_hal_busio_uart_construct` **(Many-Argument Workhorses)** (@ `ports/mimxrt10xx/common-hal/busio/UART.c`) -> Impact: **265.1** | LOC: 261

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `py` | 216 | 38507.64 | 29.6% | 20.97% |
| `lib/oofatfs` | 5 | 9325.14 | 29.67% | 6.6% |
| `tests/basics` | 558 | 9178.62 | 3.44% | 0.0% |
| `lib/littlefs` | 9 | 7955.04 | 34.44% | 11.78% |
| `tests/extmod` | 135 | 6855.9 | 15.06% | 0.0% |
| `ports/nordic` | 16 | 5329.98 | 5.1% | 18.75% |
| `lib/cmsis/inc` | 24 | 4910.86 | 6.24% | 11.75% |
| `extmod` | 36 | 4789.76 | 40.11% | 9.18% |
| `shared-module/displayio` | 21 | 3491.5 | 36.86% | 35.31% |
| `tests` | 8 | 3222.48 | 32.08% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `devices/ble_hci/common-hal/_bleio/Connection.c` -> **100.0%** Exposure
- `ports/analog/common-hal/microcontroller/Processor.c` -> **100.0%** Exposure
- `ports/atmel-samd/common-hal/alarm/time/TimeAlarm.c` -> **100.0%** Exposure
- `ports/broadcom/common-hal/videocore/Framebuffer.c` -> **100.0%** Exposure
- `ports/cxd56/supervisor/port.c` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `mpy-cross/Makefile` -> **100.0%** Exposure
- `ports/atmel-samd/Makefile` -> **100.0%** Exposure
- `ports/broadcom/Makefile` -> **100.0%** Exposure
- `ports/espressif/Makefile` -> **100.0%** Exposure
- `ports/litex/Makefile` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tools/ci.sh` -> **84** Orphaned Functions | **0** Duplicates
- `shared-module/_eve/__init__.c` -> **54** Orphaned Functions | **0** Duplicates
- `ports/zephyr-cp/common-hal/wifi/Radio.c` -> **43** Orphaned Functions | **0** Duplicates
- `py/compile.c` -> **40** Orphaned Functions | **0** Duplicates
- `py/runtime.c` -> **38** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `tools/gen_crt_bundle.py` -> **99.3517%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `3` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `16638` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lib/oofatfs/ff.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.874)
- **Top Global Matches:** file_cluster_8: 10.874, file_cluster_3: 15.41, file_cluster_6: 22.595
- **Magnitude:** 8784.58 | **LOC:** 6028 | **CtrlFlow:** 31.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **3**; blast radius 0.12; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.3%), Complexity Load (formerly Cognitive Load) (80.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dir_alloc` **(Many-Argument Workhorses)** (Impact: 1051.4)
    * *Intent:* /*-----------------------------------------------------------------------*/ /* Directory handling - ...
  * `f_mkfs` **(Many-Argument Workhorses)** (Impact: 463.4)
    * *Intent:* /*-----------------------------------------------------------------------*/ /* Create an FAT/exFAT v...
  * `create_name` **(Many-Argument Workhorses)** (Impact: 170.8)
    * *Intent:* /*-----------------------------------------------------------------------*/ /* Pick a top segment an...
  * `find_volume` **(Many-Argument Workhorses)** (Impact: 147.8)
    * *Intent:* /*-----------------------------------------------------------------------*/ /* Determine logical dri...
  * `f_open` **(Many-Argument Workhorses)** (Impact: 127.6)
    * *Intent:* /*-----------------------------------------------------------------------*/ /* Open or Create a File...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1433 instances
* *State Mutation (weighted view):* 4413
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1231`, Structural Keywords (return/def/void/export) `structural_boundaries: 393`, Calls & Signatures With Arguments `args: 137`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 1547`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 79`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.12
  * `Betweenness (structural):` 0.000173 | `Closeness (structural):` 0.070404
  * `Imports (Out-Degree: 6):` diskio.h, ff.h, string.h
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `lib/littlefs/lfs2.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.055)
- **Top Global Matches:** file_cluster_4: 9.055, file_cluster_6: 10.455, file_cluster_16: 14.856
- **Magnitude:** 5416.42 | **LOC:** 6331 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.5%)
- **Documentation Coverage:** 67.031% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lfs2_file_rawopencfg` **(Many-Argument Workhorses)** (Impact: 828.2)
    * *Intent:* /// Top level file operations ///
  * `lfs2_dir_fetchmatch` **(Many-Argument Workhorses)** (Impact: 208.9)
  * `lfs2_dir_relocatingcommit` **(Many-Argument Workhorses)** (Impact: 124.8)
  * `lfs2_dir_traverse` **(Many-Argument Workhorses)** (Impact: 106.9)
  * `lfs2_dir_orphaningcommit` **(Many-Argument Workhorses)** (Impact: 92.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 553 instances
* *State Mutation (weighted view):* 1888
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 761`, Structural Keywords (return/def/void/export) `structural_boundaries: 934`, Calls & Signatures With Arguments `args: 273`, Function Declarations `func_start: 181`, Class / Struct Declarations `class_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 75`, State Mutation `state_mutation: 782`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 51`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 20`, Immutability (const/readonly/final) `immutability_locks: 131`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` lfs2.h, lfs2_util.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ports/nordic/espruino_dfu_private_key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `py/compile.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.531)
- **Top Global Matches:** file_cluster_6: 7.531, file_cluster_4: 12.51, file_cluster_8: 14.819
- **Magnitude:** 2496.12 | **LOC:** 3703 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 0.193; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.3%), Complexity Load (formerly Cognitive Load) (64.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compile_scope_inline_asm` **(Many-Argument Workhorses)** (Impact: 98.7)
    * *Intent:* // requires 3 passes: SCOPE, CODE_SIZE, EMIT
  * `mp_compile_to_raw_code` **(Many-Argument Workhorses)** (Impact: 90.6)
  * `compile_expr_stmt` **(Many-Argument Workhorses)** (Impact: 68.1)
  * `compile_scope` **(Many-Argument Workhorses)** (Impact: 66.1)
  * `c_assign` **(Many-Argument Workhorses)** (Impact: 58.3)
    * *Intent:* // assigns top of stack to pn
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 241 instances
* *State Mutation (weighted view):* 763
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 607`, Structural Keywords (return/def/void/export) `structural_boundaries: 274`, Calls & Signatures With Arguments `args: 168`, Function Declarations `func_start: 100`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 89`, State Mutation `state_mutation: 281`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 69`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.193
  * `Betweenness (structural):` 0.000941 | `Closeness (structural):` 0.101658
  * `Imports (Out-Degree: 28):` assert.h, asmbase.h, compile.h, emit.h, grammar.h, nativeglue.h, persistentcode.h, runtime.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/littlefs/lfs1.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.874)
- **Top Global Matches:** file_cluster_4: 5.874, file_cluster_6: 8.004, file_cluster_16: 12.63
- **Magnitude:** 2254.7 | **LOC:** 2584 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.9%), Complexity Load (formerly Cognitive Load) (72.2%)
- **Documentation Coverage:** 79.3207% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lfs1_dir_commit` **(Many-Argument Workhorses)** (Impact: 72.3)
  * `lfs1_file_opencfg` **(Many-Argument Workhorses)** (Impact: 70.8)
    * *Intent:* /// Top level file operations ///
  * `lfs1_dir_find` **(Many-Argument Workhorses)** (Impact: 65.7)
  * `lfs1_ctz_extend` **(Many-Argument Workhorses)** (Impact: 58.6)
  * `lfs1_rename` **(Many-Argument Workhorses)** (Impact: 55.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 301 instances
* *State Mutation (weighted view):* 981
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 387`, Structural Keywords (return/def/void/export) `structural_boundaries: 370`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 379`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 29`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 12`, Immutability (const/readonly/final) `immutability_locks: 57`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` inttypes.h, lfs1.h, lfs1_util.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `py/objstr.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.608)
- **Top Global Matches:** file_cluster_4: 5.608, file_cluster_6: 10.701, file_cluster_16: 11.059
- **Magnitude:** 2140.98 | **LOC:** 2512 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **116** in-repo importer(s); it depends on **7**; blast radius 2.071; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mp_obj_str_format_helper` **(Many-Argument Workhorses)** (Impact: 345.4)
  * `str_modulo_format` **(Many-Argument Workhorses)** (Impact: 155.6)
  * `mp_obj_str_binary_op` **(Many-Argument Workhorses)** (Impact: 64.0)
    * *Intent:* // Note: this function is used to check if an object is a str or bytes, which // works because both ...
  * `mp_str_print_quoted` **(Many-Argument Workhorses)** (Impact: 55.6)
    * *Intent:* /******************************************************************************/ /* str */...
  * `mp_obj_str_split` **(Compute Cores)** (Impact: 47.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 243 instances
* *State Mutation (weighted view):* 754
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 430`, Structural Keywords (return/def/void/export) `structural_boundaries: 236`, Calls & Signatures With Arguments `args: 176`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 268`, TODO / Stub Markers `planned_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Immutability (const/readonly/final) `immutability_locks: 149`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.071
  * `Betweenness (structural):` 0.000374 | `Closeness (structural):` 0.124153
  * `Imports (Out-Degree: 22):` assert.h, cstack.h, objlist.h, objstr.h, runtime.h, unicode.h, string.h
  * `Imported By (In-Degree: 116):` (Excluded from Brief to save tokens)

### `lib/tjpgd/src/tjpgd.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 5.932)
- **Top Global Matches:** file_cluster_3: 5.932, file_cluster_8: 24.855, file_cluster_6: 37.887
- **Magnitude:** 1861.3 | **LOC:** 1158 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.064; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (94.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `jd_prepare` **(Many-Argument Workhorses)** (Impact: 174.0)
  * `mcu_output` **(Many-Argument Workhorses)** (Impact: 124.6)
    * *Intent:* /*-----------------------------------------------------------------------*/ /* Output an MCU: Conver...
  * `huffext` **(Many-Argument Workhorses)** (Impact: 70.7)
    * *Intent:* /*-----------------------------------------------------------------------*/ /* Extract a huffman dec...
  * `create_huffman_tbl` **(Many-Argument Workhorses)** (Impact: 52.0)
    * *Intent:* /*-----------------------------------------------------------------------*/ /* Create huffman code t...
  * `mcu_load` **(Compute Cores)** (Impact: 44.9)
    * *Intent:* /*-----------------------------------------------------------------------*/ /* Load all blocks in an...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 398 instances
* *State Mutation (weighted view):* 1260
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 234`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 464`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.064
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000186
  * `Imports (Out-Degree: 2):` tjpgd.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `py/mpz.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.493)
- **Top Global Matches:** file_cluster_4: 5.493, file_cluster_16: 8.625, file_cluster_15: 9.252
- **Magnitude:** 1798.46 | **LOC:** 1757 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 0.107; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mpz_as_str_inpl` **(Many-Argument Workhorses)** (Impact: 51.7)
    * *Intent:* // assumes enough space in str as calculated by mp_int_format_size // base must be between 2 and 32 ...
  * `mpn_div` **(Many-Argument Workhorses)** (Impact: 49.2)
    * *Intent:* */
  * `mpz_as_bytes` **(Many-Argument Workhorses)** (Impact: 44.0)
  * `mpz_set_from_str` **(Many-Argument Workhorses)** (Impact: 36.0)
    * *Intent:* // returns number of bytes from str that were processed
  * `mpz_set_from_float` **(Many-Argument Workhorses)** (Impact: 28.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 344 instances
* *State Mutation (weighted view):* 1075
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 195`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 50`
* *Risk/State:* State Mutation `state_mutation: 387`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Immutability (const/readonly/final) `immutability_locks: 70`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.107
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.090269
  * `Imports (Out-Degree: 3):` assert.h, mpz.h, string.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `py/emitnative.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.674)
- **Top Global Matches:** file_cluster_16: 6.674, file_cluster_4: 7.145, file_cluster_15: 9.253
- **Magnitude:** 1491.5 | **LOC:** 3238 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **7**; blast radius 0.237; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.8%), Complexity Load (formerly Cognitive Load) (40.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emit_native_binary_op` **(Many-Argument Workhorses)** (Impact: 127.2)
  * `emit_native_start_pass` **(Many-Argument Workhorses)** (Impact: 97.2)
  * `emit_native_store_subscr` **(Compute Cores)** (Impact: 73.1)
  * `emit_native_load_subscr` **(Compute Cores)** (Impact: 62.9)
  * `emit_native_call_function` **(Many-Argument Workhorses)** (Impact: 45.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 94 instances
* *State Mutation (weighted view):* 327
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 366`, Structural Keywords (return/def/void/export) `structural_boundaries: 266`, Calls & Signatures With Arguments `args: 166`, Function Declarations `func_start: 115`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 139`, TODO / Stub Markers `planned_debt: 17`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.237
  * `Betweenness (structural):` 9e-05 | `Closeness (structural):` 0.001117
  * `Imports (Out-Degree: 23):` assert.h, emit.h, nativeglue.h, objfun.h, objstr.h, stdio.h, string.h
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `ports/raspberrypi/common-hal/rp2pio/StateMachine.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.247)
- **Top Global Matches:** file_cluster_4: 5.247, file_cluster_6: 10.017, file_cluster_12: 11.357
- **Magnitude:** 1470.48 | **LOC:** 1537 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **17**; blast radius 0.111; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.3%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (78.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_transfer` **(Many-Argument Workhorses)** (Impact: 225.7)
  * `rp2pio_statemachine_construct` **(Many-Argument Workhorses)** (Impact: 207.6)
  * `common_hal_rp2pio_statemachine_construct` **(Many-Argument Workhorses)** (Impact: 101.3)
  * `consider_instruction` **(Many-Argument Workhorses)** (Impact: 87.3)
  * `common_hal_rp2pio_statemachine_background_write` **(Many-Argument Workhorses)** (Impact: 44.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 124 instances
* *State Mutation (weighted view):* 448
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 214`, Structural Keywords (return/def/void/export) `structural_boundaries: 284`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 200`, TODO / Stub Markers `planned_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 29`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.111
  * `Betweenness (structural):` 0.000326 | `Closeness (structural):` 0.058128
  * `Imports (Out-Degree: 23):` StateMachine.h, __init__.h, clocks.h, dma.h, irq.h, pio_instructions.h, platform_defs.h, iobank0.h...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `tests/run-tests.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.792)
- **Top Global Matches:** file_cluster_6: 5.792, file_cluster_4: 9.038, file_cluster_8: 16.183
- **Magnitude:** 1412.92 | **LOC:** 1356 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (78.5%), Complexity Load (formerly Cognitive Load) (47.5%), Concurrency Surface (formerly Concurrency) (45.6%), Connectivity (formerly Api Exposure) (8.5%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_tests` **(Many-Argument Workhorses)** (Impact: 259.5)
  * `run_micropython` **(Many-Argument Workhorses)** (Impact: 119.1)
  * `run_one_test` **(Compute Cores)** (Impact: 84.1)
  * `main` **(I/O & Config Routines)** (Impact: 49.2)
  * `get_test_instance` **(Many-Argument Workhorses)** (Impact: 25.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 11 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 199 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Async & Concurrency (weighted view):* 25
* *State Mutation (weighted view):* 674
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 182`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 14`, State Mutation `state_mutation: 276`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 27`, Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` argparse, glob, inspect, json, multiprocessing, multiprocessing.pool, os, platform...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `shared-module/bitmaptools/__init__.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.067)
- **Top Global Matches:** file_cluster_8: 5.067, file_cluster_6: 13.323, file_cluster_4: 22.278
- **Magnitude:** 1374.66 | **LOC:** 1119 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 0.067; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `common_hal_bitmaptools_rotozoom` **(Many-Argument Workhorses)** (Impact: 135.4)
    * *Intent:* // #define BITMAP_DEBUG(...) mp_printf(&mp_plat_print, __VA_ARGS__)
  * `common_hal_bitmaptools_alphablend` **(Many-Argument Workhorses)** (Impact: 117.4)
  * `common_hal_bitmaptools_blit` **(Many-Argument Workhorses)** (Impact: 86.3)
  * `common_hal_bitmaptools_readinto` **(Many-Argument Workhorses)** (Impact: 72.3)
  * `draw_line` **(Many-Argument Workhorses)** (Impact: 48.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 213 instances
* *State Mutation (weighted view):* 665
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 170`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 239`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 13`, Imports & Includes `import: 13`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000314
  * `Imports (Out-Degree: 19):` math.h, mperrno.h, runtime.h, stream.h, __init__.h, Bitmap.h, ColorConverter.h, Palette.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/AnimatedGIF/gif.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.986)
- **Top Global Matches:** file_cluster_4: 5.986, file_cluster_6: 8.638, file_cluster_12: 12.809
- **Magnitude:** 1315.44 | **LOC:** 1044 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 0.104; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.8%), Guard Balance (formerly Safety Score) (89.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 96.162% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GIFParseInfo` **(Many-Argument Workhorses)** (Impact: 111.4)
    * *Intent:* } /* GIFInit() */ // // Parse the GIF header, gather the size and palette info // If called with bIn...
  * `GIF_getInfo` **(Many-Argument Workhorses)** (Impact: 71.7)
    * *Intent:* } /* GIFParseInfo() */ // // Gather info about an animated GIF file //
  * `GIFMakePels` **(Many-Argument Workhorses)** (Impact: 44.7)
    * *Intent:* } /* ConvertNewPixels() */ // // GIFMakePels //
  * `DecodeLZW` **(Many-Argument Workhorses)** (Impact: 25.0)
    * *Intent:* // // Decode LZW into an image //
  * `GIF_playFrame` **(Compute Cores)** (Impact: 17.4)
    * *Intent:* } /* GIF_reset() */ // // Return value: // 1 = good decode, more frames exist // 0 = good decode, no...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 273 instances
* *State Mutation (weighted view):* 894
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 149`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 348`, Commented-Out Code `dead_code: 15`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 16`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.104
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000372
  * `Imports (Out-Degree: 2):` AnimatedGIF_circuitpy.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `supervisor/shared/web_workflow/web_workflow.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.075)
- **Top Global Matches:** file_cluster_4: 7.075, file_cluster_6: 8.463, file_cluster_16: 13.363
- **Magnitude:** 1216.54 | **LOC:** 1697 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **29**; blast radius 0.076; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_reply` **(Many-Argument Workhorses)** (Impact: 207.6)
  * `_process_request` **(Many-Argument Workhorses)** (Impact: 120.1)
  * `_write_file_and_reply` **(Many-Argument Workhorses)** (Impact: 56.6)
  * `_reply_with_file` **(Many-Argument Workhorses)** (Impact: 45.4)
  * `_base64_in_place` **(Many-Argument Workhorses)** (Impact: 36.8)
    * *Intent:* // in_len is the number of bytes to encode. out_len is the number of bytes we // have to do it.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 133 instances
* *State Mutation (weighted view):* 427
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 309`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 161`, TODO / Stub Markers `planned_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 58`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.000708 | `Closeness (structural):` 0.065008
  * `Imports (Out-Degree: 42):` __init__.h, vfs.h, vfs_fat.h, mpversion.h, mperrno.h, mpstate.h, Hash.h, __init__.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `py/parse.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.397)
- **Top Global Matches:** file_cluster_8: 8.397, file_cluster_6: 9.666, file_cluster_4: 17.885
- **Magnitude:** 1034.84 | **LOC:** 1411 | **CtrlFlow:** 26.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **14**; blast radius 0.218; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mp_parse` **(Many-Argument Workhorses)** (Impact: 176.3)
  * `fold_constants` **(Many-Argument Workhorses)** (Impact: 125.0)
  * `push_result_rule` **(Many-Argument Workhorses)** (Impact: 55.2)
  * `fold_logical_constants` **(Many-Argument Workhorses)** (Impact: 42.8)
  * `mp_parse_node_print` **(Many-Argument Workhorses)** (Impact: 36.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 109 instances
* *State Mutation (weighted view):* 356
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 252`, Structural Keywords (return/def/void/export) `structural_boundaries: 168`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 138`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.218
  * `Betweenness (structural):` 0.000182 | `Closeness (structural):` 0.101743
  * `Imports (Out-Degree: 23):` assert.h, builtin.h, grammar.h, lexer.h, objint.h, objstr.h, parse.h, parsenum.h...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `devices/ble_hci/common-hal/_bleio/att.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.225)
- **Top Global Matches:** file_cluster_4: 5.225, file_cluster_16: 10.541, file_cluster_6: 10.639
- **Magnitude:** 1007.38 | **LOC:** 1802 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 0.064; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Dead Code Surface (formerly Dead Code) (85.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `att_process_data` **(Many-Argument Workhorses)** (Impact: 56.6)
  * `process_read_or_read_blob_req` **(Many-Argument Workhorses)** (Impact: 54.9)
  * `process_read_type_req` **(Many-Argument Workhorses)** (Impact: 54.2)
  * `process_write_req_or_cmd` **(Many-Argument Workhorses)** (Impact: 40.1)
    * *Intent:* // Handles BT_ATT_OP_WRITE_REQ or BT_ATT_OP_WRITE_
  * `process_find_info_req` **(Many-Argument Workhorses)** (Impact: 38.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 106 instances
* *State Mutation (weighted view):* 382
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 197`, Structural Keywords (return/def/void/export) `structural_boundaries: 311`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 63`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 170`, Commented-Out Code `dead_code: 95`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 13`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.064
  * `Betweenness (structural):` 0.000157 | `Closeness (structural):` 0.045914
  * `Imports (Out-Degree: 24):` att.h, Adapter.h, Attribute.h, hci.h, att_internal.h, l2cap_internal.h, obj.h, Characteristic.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `ports/raspberrypi/common-hal/socketpool/Socket.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.406)
- **Top Global Matches:** file_cluster_4: 6.406, file_cluster_6: 10.727, file_cluster_12: 11.498
- **Magnitude:** 975.44 | **LOC:** 1329 | **CtrlFlow:** 20.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **25**; blast radius 0.065; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.2%), Complexity Load (formerly Cognitive Load) (68.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `common_hal_socketpool_socket_connect` **(Many-Argument Workhorses)** (Impact: 51.1)
  * `lwip_tcp_receive` **(Many-Argument Workhorses)** (Impact: 44.0)
    * *Intent:* // Helper function for recv/recvfrom to handle TCP packets
  * `socketpool_socket_accept` **(Many-Argument Workhorses)** (Impact: 42.4)
  * `lwip_tcp_send` **(Many-Argument Workhorses)** (Impact: 40.0)
    * *Intent:* // Helper function for send/sendto to handle TCP packets
  * `socketpool_socket` **(Many-Argument Workhorses)** (Impact: 35.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 114 instances
* *State Mutation (weighted view):* 367
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 191`, Structural Keywords (return/def/void/export) `structural_boundaries: 201`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 139`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.065
  * `Betweenness (structural):` 6.5e-05 | `Closeness (structural):` 0.040255
  * `Imports (Out-Degree: 29):` __init__.h, dns.h, err.h, igmp.h, init.h, netdb.h, tcp_priv.h, raw.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `ports/zephyr-cp/cptools/zephyr2cp.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 8.947)
- **Top Global Matches:** file_cluster_3: 8.947, file_cluster_8: 21.513, file_cluster_6: 34.019
- **Magnitude:** 967.5 | **LOC:** 897 | **CtrlFlow:** 20.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 0.095; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.2%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (77.0%)
- **Documentation Coverage:** 42.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `zephyr_dts_to_cp_board` **(Many-Argument Workhorses)** (Impact: 226.9)
  * `find_flash_devices` **(Compute Cores)** (Impact: 30.7)
    * *Intent:* """ Find all flash devices from a device tree. Args: device_tree: Parsed device tree (dtlib.DT objec...
  * `find_ram_regions` **(Compute Cores)** (Impact: 24.5)
    * *Intent:* """ Find all RAM regions from a device tree. Includes the zephyr,sram node and any zephyr,memory-reg...
  * `_label_to_end` **(Encapsulated Accessors)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 209 instances
* *State Mutation (weighted view):* 667
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 125`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, State Mutation `state_mutation: 249`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 3`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.095
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000279
  * `Imports (Out-Degree: 1):` compat2driver, cpbuild, devicetree, logging, pathlib, yaml
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `py/runtime.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.122)
- **Top Global Matches:** file_cluster_4: 6.122, file_cluster_15: 7.517, file_cluster_16: 8.445
- **Magnitude:** 939.78 | **LOC:** 1978 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **551** in-repo importer(s); it depends on **22**; blast radius 6.288; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (89.6%), Complexity Load (formerly Cognitive Load) (88.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mp_unary_op` **(Compute Cores)** (Impact: 57.7)
  * `mp_convert_member_lookup` **(Many-Argument Workhorses)** (Impact: 57.4)
    * *Intent:* // Given a member that was extracted from an instance, convert it correctly // and put the result in...
  * `mp_resume` **(Many-Argument Workhorses)** (Impact: 42.3)
  * `mp_store_attr` **(Many-Argument Workhorses)** (Impact: 30.6)
  * `mp_load_method_maybe` **(Many-Argument Workhorses)** (Impact: 22.9)
    * *Intent:* // no attribute found, returns: dest[0] == MP_OBJ_NULL, dest[1] == MP_OBJ_NULL // normal attribute f...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 128 instances
* *State Mutation (weighted view):* 407
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 278`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 128`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 151`, TODO / Stub Markers `planned_debt: 12`, Unreferenced Definitions `unreferenced_by_name: 38`
* *Architecture:* Public / Exported Surface `api: 72`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Immutability (const/readonly/final) `immutability_locks: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.288
  * `Betweenness (structural):` 0.008946 | `Closeness (structural):` 0.137298
  * `Imports (Out-Degree: 41):` assert.h, vfs.h, builtin.h, compile.h, cstack.h, gc.h, mperrno.h, objgenerator.h...
  * `Imported By (In-Degree: 551):` (Excluded from Brief to save tokens)

### `py/profile.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 4.862)
- **Top Global Matches:** file_cluster_4: 4.862, file_cluster_6: 10.218, file_cluster_15: 10.624
- **Magnitude:** 922.06 | **LOC:** 846 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 0.078; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.8%), Guard Balance (formerly Safety Score) (85.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mp_prof_opcode_decode` **(Many-Argument Workhorses)** (Impact: 196.9)
  * `frame_attr` **(Stateful Encapsulated Methods)** (Impact: 19.4)
  * `mp_prof_instr_tick` **(Many-Argument Workhorses)** (Impact: 16.6)
  * `mp_prof_frame_enter` **(Compute Cores)** (Impact: 11.9)
  * `mp_prof_print_instr` **(Compute Cores)** (Impact: 10.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 193 instances
* *State Mutation (weighted view):* 615
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 116`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 229`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.078
  * `Betweenness (structural):` 1.4e-05 | `Closeness (structural):` 0.067262
  * `Imports (Out-Degree: 15):` bc0.h, gc.h, objfun.h, profile.h, runtime0.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tests/perf_bench/bm_hexiom.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.009)
- **Top Global Matches:** file_cluster_4: 6.009, file_cluster_15: 8.136, file_cluster_12: 8.976
- **Magnitude:** 914.46 | **LOC:** 658 | **CtrlFlow:** 33.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.059; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (90.7%), Complexity Load (formerly Cognitive Load) (39.5%), Connectivity (formerly Api Exposure) (11.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constraint_pass` **(Compute Cores)** (Impact: 73.1)
    * *Intent:* ##################################
  * `solved` **(Compute Cores)** (Impact: 33.9)
  * `solve_step` **(Many-Argument Workhorses)** (Impact: 28.3)
  * `print_pos` **(Compute Cores)** (Impact: 20.4)
  * `read_file` **(Compute Cores)** (Impact: 19.3)
    * *Intent:* # TODO Write an 'iterator' to go over all x,y positions
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 163 instances
* *State Mutation (weighted view):* 518
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 140`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 192`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 1`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` io
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `py/maketranslationdata.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.631)
- **Top Global Matches:** file_cluster_12: 7.631, file_cluster_4: 8.155, file_cluster_15: 9.272
- **Magnitude:** 890.68 | **LOC:** 659 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.6%), Complexity Load (formerly Cognitive Load) (89.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compute_huffman_coding` **(Many-Argument Workhorses)** (Impact: 149.6)
    * *Intent:* # possible future improvement: some languages are better when consider len(k) > 2. try both? qstrs =...
  * `decompress` **(Many-Argument Workhorses)** (Impact: 24.3)
  * `compress` **(Many-Argument Workhorses)** (Impact: 21.8)
  * `compute_unicode_offset` **(Compute Cores)** (Impact: 13.7)
  * `output_translation_data` **(Many-Argument Workhorses)** (Impact: 11.9)
    * *Intent:* # print out the starter of the generated C file out.write("// This file was automatically generated ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 163 instances
* *State Mutation (weighted view):* 536
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 108`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 210`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 35`, Public / Exported Surface `api: 27`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, argparse, bisect, collections, dataclasses, gettext, html.entities, huffman...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `py/objtype.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.148)
- **Top Global Matches:** file_cluster_6: 5.148, file_cluster_4: 10.903, file_cluster_8: 13.999
- **Magnitude:** 886.04 | **LOC:** 1562 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); it depends on **6**; blast radius 1.438; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.5%), Complexity Load (formerly Cognitive Load) (44.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mp_obj_class_lookup` **(Many-Argument Workhorses)** (Impact: 51.8)
  * `mp_obj_instance_store_attr` **(Many-Argument Workhorses)** (Impact: 50.2)
  * `mp_obj_new_type` **(Many-Argument Workhorses)** (Impact: 48.3)
  * `type_attr` **(Many-Argument Workhorses)** (Impact: 44.5)
  * `super_attr` **(Many-Argument Workhorses)** (Impact: 40.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 88 instances
* *State Mutation (weighted view):* 274
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 213`, Structural Keywords (return/def/void/export) `structural_boundaries: 163`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 98`, TODO / Stub Markers `planned_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Immutability (const/readonly/final) `immutability_locks: 55`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.438
  * `Betweenness (structural):` 6.4e-05 | `Closeness (structural):` 0.122173
  * `Imports (Out-Degree: 17):` assert.h, objtype.h, runtime.h, stddef.h, stdio.h, string.h
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

### `shared-module/displayio/TileGrid.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.291)
- **Top Global Matches:** file_cluster_4: 7.291, file_cluster_12: 8.571, file_cluster_15: 10.177
- **Magnitude:** 859.68 | **LOC:** 735 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **8**; blast radius 0.08; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.8%), Complexity Load (formerly Cognitive Load) (92.2%), Guard Balance (formerly Safety Score) (81.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `displayio_tilegrid_fill_area` **(Many-Argument Workhorses)** (Impact: 109.6)
  * `common_hal_displayio_tilegrid_construct` **(Many-Argument Workhorses)** (Impact: 57.6)
  * `displayio_tilegrid_get_refresh_areas` **(Many-Argument Workhorses)** (Impact: 49.8)
  * `displayio_tilegrid_finish_refresh` **(Compute Cores)** (Impact: 19.7)
  * `common_hal_displayio_tilegrid_set_all_tiles` **(Type Conversions)** (Impact: 18.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 126 instances
* *State Mutation (weighted view):* 416
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 164`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 33`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 8`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.08
  * `Betweenness (structural):` 0.000335 | `Closeness (structural):` 0.05814
  * `Imports (Out-Degree: 19):` runtime.h, Bitmap.h, ColorConverter.h, OnDiskBitmap.h, Palette.h, TileGrid.h, TilePaletteMapper.h, serial.h
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `py/emitinlinethumb.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.505)
- **Top Global Matches:** file_cluster_4: 6.505, file_cluster_16: 8.093, file_cluster_15: 9.891
- **Magnitude:** 838.52 | **LOC:** 866 | **CtrlFlow:** 29.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emit_inline_thumb_op` **(Many-Argument Workhorses)** (Impact: 405.2)
  * `get_arg_reglist` **(Many-Argument Workhorses)** (Impact: 24.6)
  * `get_arg_reg` **(Stateful Encapsulated Methods)** (Impact: 21.3)
  * `get_arg_vfpreg` **(Stateful Encapsulated Methods)** (Impact: 17.3)
  * `emit_inline_thumb_count_params` **(Stateful Encapsulated Methods)** (Impact: 14.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 83 instances
* *State Mutation (weighted view):* 261
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 186`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 95`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` assert.h, asmthumb.h, emit.h, grammar.h, stdarg.h, stdint.h, stdio.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `tests/basics/builtin_override.py` (EMBEDDED_PYTHON) | Magnitude: 11.24 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Space Indentation (indent_spaces: 9), Imports & Includes (import: 8), State Mutation (state_mutation: 7)
- `supervisor/shared/web_workflow/static/serial.js` (JAVASCRIPT) | Magnitude: 88.52 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), State Mutation (state_mutation: 21), Branches & Conditionals (branch: 20), Variable Declarations (core_var_decl: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/basics/async_with_break.py` (EMBEDDED_PYTHON) | Magnitude: 31.42 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Print / Console Output (debug_prints: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Defensive Checks (assert/try/guards) (safety: 9)
- `ports/espressif/common-hal/_bleio/ble_events.c` (C) | Magnitude: 69.7 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Pointers & Addressing (pointers: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 18), State Mutation (state_mutation: 12)
- `ports/espressif/boards/makerfabs_tft7/board.c` (C) | Magnitude: 51.44 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Pointers & Addressing (pointers: 34), State Mutation (state_mutation: 14), Variable Declarations (core_var_decl: 11)
- `ports/espressif/common-hal/alarm/SleepMemory.c` (C) | Magnitude: 16.98 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Space Indentation (indent_spaces: 10), Imports & Includes (import: 5), Pointers & Addressing (pointers: 5)
- `ports/nordic/common-hal/rtc/RTC.c` (C) | Magnitude: 21.4 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Calls & Signatures With Arguments (args: 8), Imports & Includes (import: 8), Pointers & Addressing (pointers: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tools/diff_nm_sizes.py` (PYTHON) | Magnitude: 0.06 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), State Mutation (state_mutation: 16), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13)
- `tests/basics/memoryview1.py` (EMBEDDED_PYTHON) | Magnitude: 28.2 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 33), Manual Memory Allocation (memory_alloc: 28), State Mutation (state_mutation: 12), Space Indentation (indent_spaces: 12)
- `tests/thread/thread_sleep2.py` (EMBEDDED_PYTHON) | Magnitude: 46.24 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Print / Console Output (debug_prints: 6), Async & Concurrency (concurrency: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `lib/cmsis/inc/core_sc300.h` (C) | Magnitude: 194.52 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 594), Space Indentation (indent_spaces: 374), Bitwise Operations (bitwise_ops: 254), Explicit Casts & Conversions (explicit_casts: 76)
- `py/objtuple.h` (C) | Magnitude: 26.64 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Public / Exported Surface (api: 11), Space Indentation (indent_spaces: 11), Pointers & Addressing (pointers: 10), Calls & Signatures With Arguments (args: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/micropython/viper_unop.py` (EMBEDDED_PYTHON) | Magnitude: 7.86 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `tests/micropython/viper_binop_arith_uint.py` (EMBEDDED_PYTHON) | Magnitude: 8.78 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 4), Comprehensions & Collection Pipelines (comprehensions: 4)
- `tests/micropython/viper_ptr16_load.py` (EMBEDDED_PYTHON) | Magnitude: 35.4 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 5)
- `tests/micropython/viper_ptr8_load.py` (EMBEDDED_PYTHON) | Magnitude: 35.4 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 5)
- `tests/micropython/viper_ptr32_load.py` (EMBEDDED_PYTHON) | Magnitude: 35.4 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `tests/basics/struct2.py` (EMBEDDED_PYTHON) | Magnitude: 16.14 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 23), Space Indentation (indent_spaces: 23), Math & Scientific Calls (scientific: 13), Defensive Checks (assert/try/guards) (safety: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `shared-module/usb_hid/__init__.c` (C) | Magnitude: 185.7 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 168), Pointers & Addressing (pointers: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 43), State Mutation (state_mutation: 39)
- `py/asmrv32.c` (C) | Magnitude: 297.56 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 286), Pointers & Addressing (pointers: 100), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Bitwise Operations (bitwise_ops: 55)
- `ports/atmel-samd/common-hal/alarm/SleepMemory.c` (C) | Magnitude: 16.78 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 11), Imports & Includes (import: 5), Pointers & Addressing (pointers: 5)
- `tests/basics/try_finally_return.py` (EMBEDDED_PYTHON) | Magnitude: 27.62 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Print / Console Output (debug_prints: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Branches & Conditionals (branch: 11)
- `tests/unicode/file2.py` (PYTHON) | Magnitude: 18.42 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), File & Network I/O (io: 8), Print / Console Output (debug_prints: 6), Branches & Conditionals (branch: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `py/asmthumb.c` (C) | Magnitude: 394.32 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 296), Bitwise Operations (bitwise_ops: 133), Branches & Conditionals (branch: 78), Pointers & Addressing (pointers: 64)
- `ports/zephyr-cp/common-hal/wifi/ScannedNetworks.c` (C) | Magnitude: 60.9 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Pointers & Addressing (pointers: 58), Branches & Conditionals (branch: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 15)
- `ports/nordic/common-hal/pulseio/PulseIn.c` (C) | Magnitude: 191.62 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 174), Pointers & Addressing (pointers: 107), Structural Keywords (return/def/void/export) (structural_boundaries: 43), State Mutation (state_mutation: 38)
- `py/objcode.h` (C) | Magnitude: 18.12 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 30), Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Immutability (const/readonly/final) (immutability_locks: 11)
- `shared-bindings/supervisor/StatusBar.c` (C) | Magnitude: 9.22 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Preprocessor Directives & Macros (macros: 12), Calls & Signatures With Arguments (args: 10), Pointers & Addressing (pointers: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `ports/atmel-samd/boards/dynossat_edu_eps/pins.c` (C) | Magnitude: 15.78 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Calls & Signatures With Arguments (args: 34), Pointers & Addressing (pointers: 34), Global State (globals: 1)
- `ports/atmel-samd/boards/metro_m4_express/pins.c` (C) | Magnitude: 15.78 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Calls & Signatures With Arguments (args: 34), Pointers & Addressing (pointers: 34), Global State (globals: 1)
- `ports/atmel-samd/boards/pyruler/pins.c` (C) | Magnitude: 15.78 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Calls & Signatures With Arguments (args: 34), Pointers & Addressing (pointers: 34), Global State (globals: 1)
- `ports/nordic/boards/challenger_840/pins.c` (C) | Magnitude: 15.78 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Calls & Signatures With Arguments (args: 34), Pointers & Addressing (pointers: 34), Global State (globals: 1)
- `ports/nordic/boards/itsybitsy_nrf52840_express/pins.c` (C) | Magnitude: 15.78 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Calls & Signatures With Arguments (args: 34), Pointers & Addressing (pointers: 34), Global State (globals: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/micropython/viper_binop_bitwise_uint.py` (EMBEDDED_PYTHON) | Magnitude: 14.74 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 22), Bitwise Operations (bitwise_ops: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 5)
- `ports/atmel-samd/boards/cp32-m4/pins.c` (C) | Magnitude: 15.8 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Calls & Signatures With Arguments (args: 35), Pointers & Addressing (pointers: 35), Global State (globals: 1)
- `ports/atmel-samd/boards/escornabot_makech/pins.c` (C) | Magnitude: 15.8 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Calls & Signatures With Arguments (args: 35), Pointers & Addressing (pointers: 35), Global State (globals: 1)
- `ports/atmel-samd/boards/feather_m0_adalogger/pins.c` (C) | Magnitude: 15.8 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Calls & Signatures With Arguments (args: 35), Pointers & Addressing (pointers: 35), Global State (globals: 1)
- `ports/atmel-samd/boards/pewpew10/pins.c` (C) | Magnitude: 15.8 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Calls & Signatures With Arguments (args: 35), Pointers & Addressing (pointers: 35), Global State (globals: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `shared-module/usb/core/Device.c` (C) | Magnitude: 358.88 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 396), Pointers & Addressing (pointers: 131), Structural Keywords (return/def/void/export) (structural_boundaries: 111), Branches & Conditionals (branch: 90)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `lib/sdmmc/sdmmc_mmc.c` (C) | Magnitude: 241.16 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 176), Pointers & Addressing (pointers: 72), State Mutation (state_mutation: 47), Branches & Conditionals (branch: 40)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `ports/espressif/tools/decode_backtrace.py` (PYTHON) | Magnitude: 0.05 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Branches & Conditionals (branch: 11), State Mutation (state_mutation: 11), Variable Declarations (core_var_decl: 11)
- `ports/nordic/common-hal/memorymap/AddressRange.c` (C) | Magnitude: 88.6 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Pointers & Addressing (pointers: 32), Explicit Casts & Conversions (explicit_casts: 22), Branches & Conditionals (branch: 19)
- `ports/zephyr-cp/cptools/get_west_shield_args.py` (PYTHON) | Magnitude: 58.04 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), State Mutation (state_mutation: 17), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 15)
- `ports/atmel-samd/common-hal/microcontroller/Processor.c` (C) | Magnitude: 48.74 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 135), Pointers & Addressing (pointers: 34), Bitwise Operations (bitwise_ops: 34), Variable Declarations (core_var_decl: 33)
- `tests/basics/slice_indices.py` (EMBEDDED_PYTHON) | Magnitude: 2.28 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 15), Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Defensive Checks (assert/try/guards) (safety: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `shared-module/sdcardio/__init__.c` (C) | Magnitude: 66.58 | Delta: **0.166** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), Pointers & Addressing (pointers: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 23), State Mutation (state_mutation: 22)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `shared-module/busdisplay/BusDisplay.c` -> Churn: **100.0%** | Cog Load: 68.3813% | Debt: 79.5231%
- `ports/espressif/common-hal/qspibus/QSPIBus.c` -> Churn: **93.55%** | Cog Load: 66.7472% | Debt: 46.6448%
- `ports/zephyr-cp/supervisor/port.c` -> Churn: **91.28%** | Cog Load: 49.2057% | Debt: 99.1513%
- `shared-module/displayio/bus_core.c` -> Churn: **79.03%** | Cog Load: 67.6087% | Debt: 46.4682%
- `ports/zephyr-cp/cptools/build_circuitpython.py` -> Churn: **77.68%** | Cog Load: 98.1229% | Debt: 9.0074%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `py/mpz.c` -> **Scott Shawcroft** (100.0% isolated ownership) | Magnitude: 1798.46
- `ports/raspberrypi/common-hal/socketpool/Socket.c` -> **Scott Shawcroft** (100.0% isolated ownership) | Magnitude: 975.44
- `ports/zephyr-cp/cptools/zephyr2cp.py` -> **Scott Shawcroft** (100.0% isolated ownership) | Magnitude: 967.5
- `shared-module/displayio/TileGrid.c` -> **P. Patrick Socha** (100.0% isolated ownership) | Magnitude: 859.68
- `ports/atmel-samd/sd_mmc/sd_mmc.c` -> **Scott Shawcroft** (100.0% isolated ownership) | Magnitude: 811.72

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `main.c` -> **Severity: 2.148** (Bridge: 0.0215 * Flux: 99.9363%)
- `py/gc.c` -> **Severity: 2.016** (Bridge: 0.0202 * Flux: 99.9995%)
- `py/objexcept.c` -> **Severity: 1.657** (Bridge: 0.0166 * Flux: 100.0%)
- `py/runtime.c` -> **Severity: 0.894** (Bridge: 0.0089 * Flux: 99.9815%)
- `shared-module/displayio/__init__.c` -> **Severity: 0.859** (Bridge: 0.0086 * Flux: 99.3527%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `py/obj.h` -> **Severity: 11.929** (Embedded: 0.2266 * Error Risk: 52.6346%)
- `py/objexcept.c` -> **Severity: 10.861** (Embedded: 0.1521 * Error Risk: 71.3876%)
- `shared/libc/string0.c` -> **Severity: 10.859** (Embedded: 0.1297 * Error Risk: 83.7264%)
- `py/mpprint.c` -> **Severity: 10.281** (Embedded: 0.1282 * Error Risk: 80.1936%)
- `py/obj.c` -> **Severity: 9.768** (Embedded: 0.1615 * Error Risk: 60.4824%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `py/obj.h` -> **Severity: 7751.4** (Blast Radius: 77.514 * Doc Risk: 100.0%)
- `py/misc.h` -> **Severity: 3026.2** (Blast Radius: 30.262 * Doc Risk: 100.0%)
- `py/obj.c` -> **Severity: 1437.0** (Blast Radius: 14.37 * Doc Risk: 100.0%)
- `supervisor/shared/translate/translate_impl.h` -> **Severity: 1203.0** (Blast Radius: 12.03 * Doc Risk: 100.0%)
- `py/objexcept.c` -> **Severity: 1184.5** (Blast Radius: 11.845 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 9588 literal sites + 153 sites through wrappers = 9741
- **`memory_alloc`:** 403 literal sites + 76 sites through wrappers = 479
- **`panics_and_aborts`:** 996 literal sites + 84 sites through wrappers = 1080

- `port_malloc` (macro, memory_alloc, primitive): 46 call sites in 30 files -- `shared-module/bitmapfilter/__init__.c`
- `reset_into_safe_mode` (function, panics_and_aborts, primitive): 46 call sites in 24 files -- `supervisor/stub/safe_mode.c`
- `skip` (function, debug_prints, primitive): 10 call sites in 1 files -- `tests/testlib/skip_if.py`
- `skip` (function, panics_and_aborts, primitive): 10 call sites in 1 files -- `tests/testlib/skip_if.py`
- `lfs2_malloc` (function, memory_alloc, primitive): 7 call sites in 1 files -- `lib/littlefs/lfs2_util.h`
- `task` (function, debug_prints, primitive): 7 call sites in 1 files -- `tests/extmod/asyncio_gather.py`
- `sub` (function, debug_prints, primitive): 6 call sites in 5 files -- `tests/micropython/viper_binop_arith.py`
- `task` (function, debug_prints, primitive): 6 call sites in 1 files -- `tests/extmod/asyncio_event.py`
- `invalid_args` (function, debug_prints, primitive): 5 call sites in 1 files -- `ports/unix/main.c`
- `lfs1_malloc` (function, memory_alloc, primitive): 5 call sites in 1 files -- `lib/littlefs/lfs1_util.h`
- `task` (function, debug_prints, primitive): 5 call sites in 1 files -- `tests/extmod/asyncio_wait_for.py`
- `bar` (function, debug_prints, primitive): 4 call sites in 1 files -- `tests/basics/closure_defargs.py`
*(+87 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 55010 call pairs -- scoped 40.3%, unique 8.7%, ambiguous 5.3%, external 45.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 41569 | 46.4% | 11.5% | 3.3% | 38.8% |
| python | 7139 | 21.0% | 0.0% | 13.5% | 65.5% |
| embedded_python | 5941 | 21.3% | 0.0% | 10.4% | 68.3% |
| shell | 209 | 26.3% | 0.0% | 0.0% | 73.7% |
| javascript | 102 | 16.7% | 0.0% | 0.0% | 83.3% |
| html | 22 | 0.0% | 0.0% | 0.0% | 100.0% |
| cpp | 19 | 10.5% | 10.5% | 0.0% | 78.9% |
| csharp | 5 | 0.0% | 0.0% | 0.0% | 100.0% |
| assembly | 2 | 0.0% | 50.0% | 50.0% | 0.0% |
| makefile | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2194 source files by call graph, 2051 headers by include count, 2904 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `py/runtime.c` | 551 | 1291 | 2585 |
| `py/obj.c` | 322 | 754 | 1089 |
| `shared/libc/string0.c` | 284 | 691 | 950 |
| `py/argcheck.c` | 253 | 438 | 504 |
| `py/mpprint.c` | 154 | 341 | 704 |

| Header | Files that include it |
|---|---|
| `py/runtime.h` | 865 |
| `py/obj.h` | 764 |
| `shared-bindings/board/__init__.h` | 700 |
| `supervisor/board.h` | 675 |
| `shared-bindings/microcontroller/Pin.h` | 389 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| lib | 36 | 48 | 0 |
| _thread | 33 | 33 | 0 |
| mbedtls | 17 | 186 | 51 |
| ulab | 17 | 18 | 0 |
| pytest | 15 | 15 | 0 |
| adafruit_wave | 8 | 8 | 0 |
| click | 5 | 5 | 0 |
| ffi | 5 | 5 | 0 |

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
