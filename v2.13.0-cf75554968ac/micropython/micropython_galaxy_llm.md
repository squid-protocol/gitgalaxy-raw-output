# ARCHITECTURAL_BRIEF: micropython
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/micropython/micropython` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 5265 analyzed artifact(s), 430075 LOC.
- **Load-bearing artifact:** `py/runtime.h` -- 478 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `ports/stm32/boards/stm32u5xx_hal_conf_base.h` -- pulls in 64 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lib/oofatfs/ff.c` at magnitude 8736.32 (structural weight, not risk).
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
| Total Artifacts | 6478 |
| Analyzed Artifacts (Scanned) | 5265 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1213 |
| Total LOC | 430075 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 81.3% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5188 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1237 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 6.4333 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 195 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 2230 | 323603 | 42.4% |
| EMBEDDED_PYTHON | 1209 | 39233 | 23.0% |
| PYTHON | 673 | 27701 | 12.8% |
| CSV | 262 | 20030 | 5.0% |
| MAKEFILE | 243 | 7476 | 4.6% |
| JSON | 214 | 4425 | 4.1% |
| PLAINTEXT | 141 | 0 | 2.7% |
| MARKDOWN | 136 | 0 | 2.6% |
| JAVASCRIPT | 46 | 1718 | 0.9% |
| YAML | 38 | 1612 | 0.7% |
| SHELL | 22 | 1657 | 0.4% |
| ASSEMBLY | 19 | 723 | 0.4% |
| CPP | 16 | 1164 | 0.3% |
| XML | 9 | 0 | 0.2% |
| HTML | 3 | 185 | 0.1% |
| CSS | 2 | 9 | 0.0% |
| BATCH | 1 | 213 | 0.0% |
| PROTO | 1 | 326 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 2 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 5262 |
| cp1252 | cp1252-fallback | 2 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 32%, Declarative / Non-Code 30%, Parameter Forwarders Files 8%, Large Core Modules (3) 7%, Encapsulated Accessors Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 4987 | 94.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 277 | 5.3% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1213*

**Composition by Extension & Reason:**
- `.exp`: 623x Excluded (Unsupported Extension: '.exp'), 9x Unsupported Format (.exp)
- `.rst`: 241x Excluded (Unsupported Extension: '.rst')
- `.ld`: 115x Excluded (Unsupported Extension: '.ld')
- `.conf`: 28x Excluded (Unsupported Extension: '.conf')
- `.board`: 26x Excluded (Unsupported Extension: '.board')
- `no_extension`: 15x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 6x Unsupported Format (.undeterminable), 1x Excluded (Unsupported Extension: '.p4_wifi_common')
- `.py`: 11x Excluded (ignored directory: coverage), 1x Excluded (Machine-Generated Source Code Signature: 318 LOC), 1x Excluded (Saturation: Line 4 exceeds 500 chars)
- `.h`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 118 LOC), 1x Excluded (Machine-Generated Source Code Signature: 46 LOC)
- `.jpg`: 14x Excluded (Explicitly Denied Extension: '.jpg')
- `.png`: 12x Excluded (Explicitly Denied Extension: '.png')
- `.overlay`: 8x Excluded (Unsupported Extension: '.overlay')
- `.props`: 7x Excluded (Unsupported Extension: '.props')
- `.c`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.der`: 6x Excluded (Explicitly Denied Extension: '.der')
- `.cfg`: 4x Excluded (Unsupported Extension: '.cfg'), 1x Unsupported Format (.cfg)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 12.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.0 | 29.0 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 9.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 8.9 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 9.2 | 0.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 19.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.6 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 36.9 | 0.3 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.3 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 37.0 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 7886 | 1210 | 3 | `lib/cmsis/inc/core_starmc1.h` |
| cleanup | 766 | 281 | 0 | `tests/run-tests.py` |
| guards | 26318 | 2374 | 14 | `lib/littlefs/lfs2.c` |
| danger | 5709 | 1467 | 2 | `tools/ci.sh` |
| concurrency | 1876 | 240 | 0 | `tests/extmod/asyncio_gather.py` |
| connectivity | 18120 | 2547 | 9 | `py/obj.h` |
| io | 2388 | 386 | 0 | `tests/ports/cc3200/pin.py` |
| crypto | 54 | 54 | 0 | `examples/network/https_client.py` |
| ipc | 782 | 68 | 0 | `extmod/modlwip.c` |
| time | 78 | 29 | 0 | `tests/run-multitests.py` |
| serialization | 138 | 29 | 0 | `tests/extmod/json_loads.py` |
| regex | 220 | 62 | 0 | `ports/stm32/Makefile` |
| events | 469 | 127 | 0 | `tests/ports/cc3200/uart_irq.py` |
| tests | 280 | 52 | 0 | `tests/extmod_hardware/machine_i2c_target.py` |
| docs | 7463 | 422 | 0 | `ports/stm32/timer.c` |
| debt | 13474 | 1889 | 7 | `tools/mpy-tool.py` |
| mutation | 83586 | 2744 | 40 | `lib/oofatfs/ff.c` |
| dead_code | 5745 | 1239 | 3 | `tools/ci.sh` |
| credential | 5 | 5 | 0 | `ports/stm32/boards/NUCLEO_WB55/rfcore_makefirmware.py` |
| threat | 125 | 52 | 0 | `tests/extmod/deflate_decompress.py` |
| ml_ai | 476 | 140 | 0 | `py/emitinlinerv32.c` |
| ui | 363 | 32 | 0 | `tests/extmod/framebuf_bounds.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/ports/cc3200/pin.py` (Hits: 110)
- `tools/mpremote/mpremote/transport_serial.py` (Hits: 52)
- `tests/extmod/machine_i2s_rate.py` (Hits: 49)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **runtime.h** (`py/runtime.h`) — 478 inbound connections
2. **mphal.h** (`py/mphal.h`) — 410 inbound connections
3. **runtime.c** (`py/runtime.c`) — 389 inbound connections
4. **obj.h** (`py/obj.h`) — 382 inbound connections
5. **obj.c** (`py/obj.c`) — 342 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **stm32u5xx_hal_conf_base.h** (`ports/stm32/boards/stm32u5xx_hal_conf_base.h`) — 64 outbound dependencies
2. **stm32n6xx_hal_conf_base.h** (`ports/stm32/boards/stm32n6xx_hal_conf_base.h`) — 59 outbound dependencies
3. **main.c** (`ports/stm32/main.c`) — 56 outbound dependencies
4. **deprecated_definitions.h** (`ports/cc3200/FreeRTOS/Source/include/deprecated_definitions.h`) — 44 outbound dependencies
5. **mptask.c** (`ports/cc3200/mptask.c`) — 44 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `dir_alloc` **(Many-Argument Workhorses)** (@ `lib/oofatfs/ff.c`) -> Impact: **1046.6** | LOC: 1949
  * *Intent:* /*-----------------------------------------------------------------------*/ /* Directory handling - Reserve a block of directory entries */ /*--------...
- `lfs2_file_opencfg_` **(Many-Argument Workhorses)** (@ `lib/littlefs/lfs2.c`) -> Impact: **837.7** | LOC: 1862
  * *Intent:* /// Top level file operations ///
- `f_mkfs` **(Many-Argument Workhorses)** (@ `lib/oofatfs/ff.c`) -> Impact: **453.8** | LOC: 454
  * *Intent:* /*-----------------------------------------------------------------------*/ /* Create an FAT/exFAT volume */ /*---------------------------------------...
- `emit_inline_thumb_op` **(Many-Argument Workhorses)** (@ `py/emitinlinethumb.c`) -> Impact: **405.2** | LOC: 411
- `mp_obj_str_format_helper` **(Many-Argument Workhorses)** (@ `py/objstr.c`) -> Impact: **347.7** | LOC: 446
- `run_tests` **(Many-Argument Workhorses)** (@ `tests/run-tests.py`) -> Impact: **291.4** | LOC: 440
- `parse_string_literal` **(Many-Argument Workhorses)** (@ `py/lexer.c`) -> Impact: **271.2** | LOC: 371
- `mp_bytecode_print_str` **(Many-Argument Workhorses)** (@ `py/showbc.c`) -> Impact: **235.0** | LOC: 388
- `lfs2_dir_fetchmatch` **(Many-Argument Workhorses)** (@ `lib/littlefs/lfs2.c`) -> Impact: **208.9** | LOC: 279
- `mp_prof_opcode_decode` **(Many-Argument Workhorses)** (@ `py/profile.c`) -> Impact: **196.9** | LOC: 459

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `py` | 210 | 37660.82 | 30.8% | 21.0% |
| `ports/stm32` | 161 | 22883.1 | 22.77% | 26.89% |
| `extmod` | 93 | 15466.86 | 31.97% | 9.53% |
| `tests/basics` | 570 | 10121.64 | 4.2% | 0.0% |
| `lib/oofatfs` | 5 | 9269.06 | 29.63% | 6.87% |
| `tests/extmod` | 200 | 8722.58 | 14.73% | 0.0% |
| `lib/littlefs` | 9 | 8040.86 | 33.93% | 11.75% |
| `ports/esp32` | 76 | 7703.16 | 19.52% | 24.51% |
| `lib/cmsis/inc` | 30 | 6671.2 | 6.2% | 12.34% |
| `ports/mimxrt` | 68 | 6063.3 | 22.17% | 36.02% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/workflows/ports_unix.yml` -> **100.0%** Exposure
- `ports/pic16bit/pic16bit_mphal.c` -> **100.0%** Exposure
- `ports/renesas-ra/ra/ra_utils.c` -> **100.0%** Exposure
- `ports/stm32/usbhost/Core/Src/usbh_conf_template.c` -> **100.0%** Exposure
- `py/asmarm.c` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `extmod/btstack/btstack.mk` -> **100.0%** Exposure
- `mpy-cross/Makefile` -> **100.0%** Exposure
- `ports/bare-arm/Makefile` -> **100.0%** Exposure
- `ports/mimxrt/Makefile` -> **100.0%** Exposure
- `ports/minimal/Makefile` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tools/ci.sh` -> **103** Orphaned Functions | **0** Duplicates
- `ports/stm32/stm32_it.c` -> **78** Orphaned Functions | **2** Duplicates
- `ports/cc3200/FreeRTOS/Source/tasks.c` -> **54** Orphaned Functions | **0** Duplicates
- `ports/cc3200/hal/i2c.c` -> **51** Orphaned Functions | **0** Duplicates
- `ports/cc3200/hal/prcm.c` -> **48** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `4` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `10552` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lib/oofatfs/ff.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.074)
- **Top Global Matches:** file_cluster_8: 10.074, file_cluster_3: 16.362, file_cluster_6: 21.576
- **Magnitude:** 8736.32 | **LOC:** 5948 | **CtrlFlow:** 31.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **3**; blast radius 0.156; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.4%), Complexity Load (formerly Cognitive Load) (80.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dir_alloc` **(Many-Argument Workhorses)** (Impact: 1046.6)
    * *Intent:* /*-----------------------------------------------------------------------*/ /* Directory handling - ...
  * `f_mkfs` **(Many-Argument Workhorses)** (Impact: 453.8)
    * *Intent:* /*-----------------------------------------------------------------------*/ /* Create an FAT/exFAT v...
  * `create_name` **(Many-Argument Workhorses)** (Impact: 167.1)
    * *Intent:* /*-----------------------------------------------------------------------*/ /* Pick a top segment an...
  * `find_volume` **(Many-Argument Workhorses)** (Impact: 147.8)
    * *Intent:* /*-----------------------------------------------------------------------*/ /* Determine logical dri...
  * `f_open` **(Many-Argument Workhorses)** (Impact: 127.6)
    * *Intent:* /*-----------------------------------------------------------------------*/ /* Open or Create a File...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1427 instances
* *State Mutation (weighted view):* 4397
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1227`, Structural Keywords (return/def/void/export) `structural_boundaries: 391`, Calls & Signatures With Arguments `args: 137`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 1543`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 80`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.156
  * `Betweenness (structural):` 0.000357 | `Closeness (structural):` 0.017486
  * `Imports (Out-Degree: 6):` diskio.h, ff.h, string.h
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `lib/littlefs/lfs2.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.538)
- **Top Global Matches:** file_cluster_4: 8.538, file_cluster_6: 11.265, file_cluster_16: 13.753
- **Magnitude:** 5499.54 | **LOC:** 6550 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.1; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.9%)
- **Documentation Coverage:** 68.6432% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lfs2_file_opencfg_` **(Many-Argument Workhorses)** (Impact: 837.7)
    * *Intent:* /// Top level file operations ///
  * `lfs2_dir_fetchmatch` **(Many-Argument Workhorses)** (Impact: 208.9)
  * `lfs2_dir_relocatingcommit` **(Many-Argument Workhorses)** (Impact: 132.9)
  * `lfs2_dir_traverse` **(Many-Argument Workhorses)** (Impact: 106.9)
  * `lfs2_dir_orphaningcommit` **(Many-Argument Workhorses)** (Impact: 92.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 550 instances
* *State Mutation (weighted view):* 1882
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 781`, Structural Keywords (return/def/void/export) `structural_boundaries: 964`, Calls & Signatures With Arguments `args: 279`, Function Declarations `func_start: 187`, Class / Struct Declarations `class_start: 47`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 74`, State Mutation `state_mutation: 782`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 52`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 20`, Immutability (const/readonly/final) `immutability_locks: 134`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.1
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` lfs2.h, lfs2_util.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `py/compile.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.535)
- **Top Global Matches:** file_cluster_6: 7.535, file_cluster_4: 12.511, file_cluster_8: 14.822
- **Magnitude:** 2501.62 | **LOC:** 3699 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **14**; blast radius 0.382; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.3%), Complexity Load (formerly Cognitive Load) (64.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compile_scope_inline_asm` **(Many-Argument Workhorses)** (Impact: 100.8)
    * *Intent:* // requires 3 passes: SCOPE, CODE_SIZE, EMIT
  * `mp_compile_to_raw_code` **(Many-Argument Workhorses)** (Impact: 95.7)
  * `compile_expr_stmt` **(Many-Argument Workhorses)** (Impact: 68.1)
  * `compile_scope` **(Many-Argument Workhorses)** (Impact: 66.1)
  * `c_assign` **(Many-Argument Workhorses)** (Impact: 58.3)
    * *Intent:* // assigns top of stack to pn
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 241 instances
* *State Mutation (weighted view):* 764
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 608`, Structural Keywords (return/def/void/export) `structural_boundaries: 272`, Calls & Signatures With Arguments `args: 167`, Function Declarations `func_start: 100`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 89`, State Mutation `state_mutation: 282`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.382
  * `Betweenness (structural):` 0.000504 | `Closeness (structural):` 0.063396
  * `Imports (Out-Degree: 27):` assert.h, asmbase.h, compile.h, emit.h, grammar.h, nativeglue.h, persistentcode.h, runtime.h...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `lib/littlefs/lfs1.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.874)
- **Top Global Matches:** file_cluster_4: 5.874, file_cluster_6: 8.004, file_cluster_16: 12.63
- **Magnitude:** 2254.7 | **LOC:** 2584 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.1; role: Pure Consumer (Orchestrator)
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
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.1
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` inttypes.h, lfs1.h, lfs1_util.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `py/objstr.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.637)
- **Top Global Matches:** file_cluster_4: 5.637, file_cluster_6: 10.717, file_cluster_16: 11.05
- **Magnitude:** 2120.22 | **LOC:** 2471 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **134** in-repo importer(s); it depends on **8**; blast radius 2.237; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mp_obj_str_format_helper` **(Many-Argument Workhorses)** (Impact: 347.7)
  * `str_modulo_format` **(Many-Argument Workhorses)** (Impact: 155.5)
  * `mp_obj_str_binary_op` **(Many-Argument Workhorses)** (Impact: 59.6)
    * *Intent:* // Note: this function is used to check if an object is a str or bytes, which // works because both ...
  * `mp_str_print_quoted` **(Many-Argument Workhorses)** (Impact: 55.6)
    * *Intent:* /******************************************************************************/ /* str */...
  * `mp_obj_str_split` **(Compute Cores)** (Impact: 47.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 240 instances
* *State Mutation (weighted view):* 745
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 425`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 165`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 265`, TODO / Stub Markers `planned_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Immutability (const/readonly/final) `immutability_locks: 147`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.237
  * `Betweenness (structural):` 0.000247 | `Closeness (structural):` 0.073486
  * `Imports (Out-Degree: 22):` assert.h, cstack.h, objlist.h, objstr.h, objtuple.h, runtime.h, unicode.h, string.h
  * `Imported By (In-Degree: 134):` (Excluded from Brief to save tokens)

### `ports/cc3200/FreeRTOS/Source/tasks.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.204)
- **Top Global Matches:** file_cluster_4: 6.204, file_cluster_15: 9.14, file_cluster_16: 9.469
- **Magnitude:** 1855.8 | **LOC:** 4808 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **8**; blast radius 0.343; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.5%), Debt Markers (formerly Tech Debt) (59.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `xTaskGenericNotifyFromISR` **(Many-Argument Workhorses)** (Impact: 47.5)
  * `vTaskPrioritySet` **(Many-Argument Workhorses)** (Impact: 46.0)
  * `prvInitialiseNewTask` **(Many-Argument Workhorses)** (Impact: 42.7)
    * *Intent:* /*-----------------------------------------------------------*/
  * `xTaskGenericNotify` **(Many-Argument Workhorses)** (Impact: 36.3)
  * `prvAddCurrentTaskToDelayedList` **(Many-Argument Workhorses)** (Impact: 29.7)
    * *Intent:* /*-----------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 261 instances
* *State Mutation (weighted view):* 847
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 379`, Structural Keywords (return/def/void/export) `structural_boundaries: 182`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 325`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 54`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 77`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.343
  * `Betweenness (structural):` 0.001736 | `Closeness (structural):` 0.028146
  * `Imports (Out-Degree: 14):` FreeRTOS.h, StackMacros.h, stdio.h, stdlib.h, string.h, task.h, tasks_test_access_functions.h, timers.h
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `py/mpz.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.484)
- **Top Global Matches:** file_cluster_4: 5.484, file_cluster_16: 8.637, file_cluster_15: 9.266
- **Magnitude:** 1801.4 | **LOC:** 1759 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 0.192; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mpz_as_str_inpl` **(Many-Argument Workhorses)** (Impact: 54.5)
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
* *Structure:* Branches & Conditionals `branch: 196`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 50`
* *Risk/State:* State Mutation `state_mutation: 387`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Immutability (const/readonly/final) `immutability_locks: 70`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.192
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.051474
  * `Imports (Out-Degree: 2):` assert.h, mpz.h, string.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `py/emitnative.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.795)
- **Top Global Matches:** file_cluster_16: 6.795, file_cluster_4: 7.215, file_cluster_15: 9.347
- **Magnitude:** 1457.16 | **LOC:** 3123 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **7**; blast radius 0.401; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.2%), Complexity Load (formerly Cognitive Load) (42.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emit_native_binary_op` **(Many-Argument Workhorses)** (Impact: 127.2)
  * `emit_native_start_pass` **(Many-Argument Workhorses)** (Impact: 104.6)
  * `emit_native_store_subscr` **(Compute Cores)** (Impact: 49.0)
  * `emit_native_call_function` **(Many-Argument Workhorses)** (Impact: 45.2)
  * `emit_native_load_subscr` **(Compute Cores)** (Impact: 39.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 96 instances
* *State Mutation (weighted view):* 335
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 350`, Structural Keywords (return/def/void/export) `structural_boundaries: 239`, Calls & Signatures With Arguments `args: 168`, Function Declarations `func_start: 115`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 143`, TODO / Stub Markers `planned_debt: 13`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.401
  * `Betweenness (structural):` 8.2e-05 | `Closeness (structural):` 0.001519
  * `Imports (Out-Degree: 23):` assert.h, emit.h, nativeglue.h, objfun.h, objstr.h, stdio.h, string.h
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `tests/run-tests.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.239)
- **Top Global Matches:** file_cluster_6: 6.239, file_cluster_8: 12.017, file_cluster_4: 13.17
- **Magnitude:** 1454.46 | **LOC:** 1366 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 36.4%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.1; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Guard Balance (formerly Safety Score) (79.8%), Complexity Load (formerly Cognitive Load) (46.5%), Concurrency Surface (formerly Concurrency) (20.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_tests` **(Many-Argument Workhorses)** (Impact: 291.4)
  * `run_micropython` **(Many-Argument Workhorses)** (Impact: 116.7)
  * `run_one_test` **(Compute Cores)** (Impact: 94.7)
  * `main` **(I/O & Config Routines)** (Impact: 57.2)
  * `detect_test_platform` **(Many-Argument Workhorses)** (Impact: 28.3)
    * *Intent:* # Run a script to detect various bits of information about the target test instance. output = run_fe...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 7 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 220 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *Async & Concurrency (weighted view):* 10
* *State Mutation (weighted view):* 727
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 197`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 287`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 26`, Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.1
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` argparse, glob, json, multiprocessing, multiprocessing.pool, os, platform, pty...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ports/stm32/usbhost/Class/AUDIO/Src/usbh_audio.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.756)
- **Top Global Matches:** file_cluster_4: 5.756, file_cluster_16: 9.39, file_cluster_12: 9.652
- **Magnitude:** 1445.78 | **LOC:** 1995 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.1; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (41.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `USBH_AUDIO_ClassRequest` **(Compute Cores)** (Impact: 38.4)
    * *Intent:* /** * @brief USBH_AUDIO_ClassRequest * The function is responsible for handling Standard requests * ...
  * `ParseCSDescriptors` **(Many-Argument Workhorses)** (Impact: 34.6)
    * *Intent:* /** * @brief Parse AC interfaces * @param phost: Host handle * @retval USBH Status */
  * `USBH_AUDIO_CSRequest` **(Many-Argument Workhorses)** (Impact: 29.9)
    * *Intent:* /** * @brief USBH_AUDIO_CSRequest * The function is responsible for handling AC Specific requests fo...
  * `USBH_AUDIO_InterfaceInit` **(I/O & Config Routines)** (Impact: 28.2)
    * *Intent:* /** * @} */ /** @defgroup USBH_AUDIO_CORE_Private_Functions * @{ */ /** * @brief USBH_AUDIO_Interfac...
  * `USBH_AUDIO_SetFrequency` **(Many-Argument Workhorses)** (Impact: 25.2)
    * *Intent:* /** * @brief USBH_AUDIO_SetFrequency * Set Audio sampling parameters * @param phost: Host handle * @...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 270 instances
* *State Mutation (weighted view):* 910
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 201`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 72`, Function Declarations `func_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 370`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 57`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.1
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` usbh_audio.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ports/stm32/usbhost/Class/MTP/Src/usbh_mtp_ptp.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.216)
- **Top Global Matches:** file_cluster_4: 7.216, file_cluster_9: 8.008, file_cluster_16: 8.146
- **Magnitude:** 1281.9 | **LOC:** 1770 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.111; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (36.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `USBH_PTP_Process` **(Compute Cores)** (Impact: 77.1)
    * *Intent:* /** * @brief USBH_PTP_Process * The function handle the BOT protocol. * @param phost: Host handle * ...
  * `PTP_GetDevicePropValue` **(Many-Argument Workhorses)** (Impact: 37.3)
    * *Intent:* /** * @brief PTP_GetDevicePropValue * Gets objectInfo and fills object_info structure. * @param phos...
  * `USBH_PTP_GetPartialObject` **(Many-Argument Workhorses)** (Impact: 21.7)
    * *Intent:* /** * @brief USBH_PTP_GetPartialObject * Gets object partially * @param phost: Host handle * @param ...
  * `USBH_PTP_GetObjectHandles` **(Many-Argument Workhorses)** (Impact: 17.4)
    * *Intent:* /** * @brief USBH_PTP_GetObjectHandles * Gets device info dataset and fills deviceinfo structure. * ...
  * `USBH_PTP_GetNumObjects` **(Many-Argument Workhorses)** (Impact: 17.1)
    * *Intent:* /** * @brief USBH_PTP_GetNumObjects * Gets device info dataset and fills deviceinfo structure. * @pa...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 210 instances
* *State Mutation (weighted view):* 821
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 152`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 401`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 53`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.111
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00019
  * `Imports (Out-Degree: 5):` usbh_mtp.h, usbh_mtp_ptp.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `extmod/modlwip.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.043)
- **Top Global Matches:** file_cluster_4: 7.043, file_cluster_6: 8.844, file_cluster_16: 13.252
- **Magnitude:** 1255.96 | **LOC:** 1961 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 55.6%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 0.1; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.4%), Complexity Load (formerly Cognitive Load) (62.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lwip_socket_ioctl` **(Many-Argument Workhorses)** (Impact: 104.6)
  * `lwip_tcp_receive` **(Many-Argument Workhorses)** (Impact: 63.0)
    * *Intent:* // Helper function for recv/recvfrom to handle TCP packets
  * `lwip_getaddrinfo` **(Many-Argument Workhorses)** (Impact: 43.9)
    * *Intent:* // lwip.getaddrinfo
  * `lwip_socket_make_new` **(Many-Argument Workhorses)** (Impact: 40.1)
    * *Intent:* // FIXME: Only supports two arguments at present
  * `lwip_socket_setsockopt` **(Many-Argument Workhorses)** (Impact: 36.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 148 instances
* *State Mutation (weighted view):* 489
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 251`, Structural Keywords (return/def/void/export) `structural_boundaries: 225`, Calls & Signatures With Arguments `args: 151`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 193`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 14`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 35`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.1
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 21):` dns.h, igmp.h, init.h, tcp_priv.h, raw.h, sio.h, tcp.h, tcp_impl.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extmod/nimble/modbluetooth_nimble.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.594)
- **Top Global Matches:** file_cluster_16: 6.594, file_cluster_4: 7.298, file_cluster_15: 7.627
- **Magnitude:** 1204.38 | **LOC:** 2051 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **17**; blast radius 0.116; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Debt Markers (formerly Tech Debt) (89.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `l2cap_channel_event` **(Many-Argument Workhorses)** (Impact: 38.9)
  * `mp_bluetooth_gatts_register_service` **(Many-Argument Workhorses)** (Impact: 33.5)
  * `central_gap_event_cb` **(Many-Argument Workhorses)** (Impact: 31.6)
  * `characteristic_access_cb` **(Many-Argument Workhorses)** (Impact: 29.4)
  * `mp_bluetooth_l2cap_send` **(Many-Argument Workhorses)** (Impact: 27.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 109 instances
* *State Mutation (weighted view):* 374
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 276`, Structural Keywords (return/def/void/export) `structural_boundaries: 389`, Calls & Signatures With Arguments `args: 161`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 156`, TODO / Stub Markers `planned_debt: 17`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* Public / Exported Surface `api: 51`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Immutability (const/readonly/final) `immutability_locks: 64`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.116
  * `Betweenness (structural):` 1.5e-05 | `Closeness (structural):` 0.007128
  * `Imports (Out-Degree: 13):` modbluetooth.h, mpbthci.h, modbluetooth_nimble.h, ble_hs.h, util.h, ble.h, ble_hs_hci_priv.h, ble_hs_priv.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `extmod/modbluetooth.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.424)
- **Top Global Matches:** file_cluster_16: 6.424, file_cluster_15: 7.693, file_cluster_4: 8.079
- **Magnitude:** 1139.2 | **LOC:** 1774 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 0.124; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.0%), Guard Balance (formerly Safety Score) (62.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bluetooth_ble_config` **(Many-Argument Workhorses)** (Impact: 56.2)
  * `bluetooth_ble_invoke_irq` **(Compute Cores)** (Impact: 54.7)
  * `invoke_irq_handler_run` **(Many-Argument Workhorses)** (Impact: 51.5)
  * `ringbuf_extract` **(Many-Argument Workhorses)** (Impact: 38.0)
  * `bluetooth_uuid_make_new` **(Many-Argument Workhorses)** (Impact: 36.3)
    * *Intent:* // ---------------------------------------------------------------------------- // UUID object // --...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 109 instances
* *State Mutation (weighted view):* 360
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 196`, Structural Keywords (return/def/void/export) `structural_boundaries: 180`, Calls & Signatures With Arguments `args: 218`, Function Declarations `func_start: 88`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 142`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 43`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Immutability (const/readonly/final) `immutability_locks: 65`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.124
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.006551
  * `Imports (Out-Degree: 26):` modbluetooth.h, binary.h, gc.h, misc.h, mperrno.h, mphal.h, obj.h, objarray.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `ports/cc3200/FreeRTOS/Source/queue.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.965)
- **Top Global Matches:** file_cluster_4: 5.965, file_cluster_6: 8.535, file_cluster_15: 12.646
- **Magnitude:** 1115.1 | **LOC:** 2567 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **6**; blast radius 0.178; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.9%), Debt Markers (formerly Tech Debt) (60.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `xQueueGenericSend` **(Many-Argument Workhorses)** (Impact: 83.6)
    * *Intent:* /*-----------------------------------------------------------*/
  * `xQueueGenericReceive` **(Many-Argument Workhorses)** (Impact: 81.3)
    * *Intent:* /*-----------------------------------------------------------*/
  * `xQueueGenericSendFromISR` **(Many-Argument Workhorses)** (Impact: 65.6)
    * *Intent:* /*-----------------------------------------------------------*/
  * `xQueueGiveFromISR` **(Many-Argument Workhorses)** (Impact: 49.7)
    * *Intent:* /*-----------------------------------------------------------*/
  * `prvCopyDataToQueue` **(Many-Argument Workhorses)** (Impact: 33.9)
    * *Intent:* /*-----------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 118 instances
* *State Mutation (weighted view):* 370
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 252`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 134`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 92`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.178
  * `Betweenness (structural):` 0.000122 | `Closeness (structural):` 0.02768
  * `Imports (Out-Degree: 11):` FreeRTOS.h, croutine.h, queue.h, stdlib.h, string.h, task.h
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `ports/stm32/uart.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.349)
- **Top Global Matches:** file_cluster_6: 8.349, file_cluster_8: 8.744, file_cluster_4: 16.453
- **Magnitude:** 1070.74 | **LOC:** 1387 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **12**; blast radius 0.181; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.1%), Complexity Load (formerly Cognitive Load) (68.5%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `uart_init` **(Many-Argument Workhorses)** (Impact: 168.7)
    * *Intent:* // assumes Init parameters have been set up correctly
  * `uart_get_source_freq` **(Compute Cores)** (Impact: 60.2)
  * `uart_deinit` **(Compute Cores)** (Impact: 55.0)
  * `uart_irq_handler` **(Compute Cores)** (Impact: 34.3)
    * *Intent:* // This IRQ handler is set up to handle RXNE, IDLE and ORE interrupts only. // Notes: // - ORE (over...
  * `uart_exists` **(Compute Cores)** (Impact: 26.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 164 instances
* *State Mutation (weighted view):* 566
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 186`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 350`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 238`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 12`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.181
  * `Betweenness (structural):` 0.000302 | `Closeness (structural):` 0.013576
  * `Imports (Out-Degree: 14):` irq.h, pendsv.h, mperrno.h, mphal.h, runtime.h, stream.h, interrupt_char.h, mpirq.h...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `py/lexer.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.799)
- **Top Global Matches:** file_cluster_4: 6.799, file_cluster_6: 8.13, file_cluster_16: 13.038
- **Magnitude:** 1031.32 | **LOC:** 1162 | **CtrlFlow:** 32.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **6**; blast radius 0.267; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_string_literal` **(Many-Argument Workhorses)** (Impact: 271.2)
  * `mp_lexer_to_next` **(Compute Cores)** (Impact: 165.1)
  * `is_string_or_bytes` **(Stateful Encapsulated Methods)** (Impact: 26.3)
  * `next_char` **(Compute Cores)** (Impact: 25.8)
  * `skip_whitespace` **(Stateful Encapsulated Methods)** (Impact: 25.5)
    * *Intent:* // This function returns whether it has crossed a newline or not. // It therefore always return true...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 122 instances
* *State Mutation (weighted view):* 388
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 206`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 33`
* *Risk/State:* State Mutation `state_mutation: 144`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.267
  * `Betweenness (structural):` 0.002192 | `Closeness (structural):` 0.049438
  * `Imports (Out-Degree: 10):` assert.h, lexer.h, reader.h, runtime.h, stdio.h, string.h
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `py/runtime.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 4.69)
- **Top Global Matches:** file_cluster_4: 4.69, file_cluster_15: 9.782, file_cluster_16: 10.292
- **Magnitude:** 1008.68 | **LOC:** 1787 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **389** in-repo importer(s); it depends on **20**; blast radius 11.585; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.1%), Debt Markers (formerly Tech Debt) (82.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mp_call_prepare_args_n_kw_var` **(Many-Argument Workhorses)** (Impact: 86.0)
  * `mp_unary_op` **(Compute Cores)** (Impact: 57.7)
  * `mp_convert_member_lookup` **(Many-Argument Workhorses)** (Impact: 42.9)
    * *Intent:* // Given a member that was extracted from an instance, convert it correctly // and put the result in...
  * `mp_resume` **(Many-Argument Workhorses)** (Impact: 39.8)
  * `mp_unpack_ex` **(Many-Argument Workhorses)** (Impact: 26.9)
    * *Intent:* // unpacked items are stored in reverse order into the array pointed to by items
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 129 instances
* *State Mutation (weighted view):* 410
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 270`, Structural Keywords (return/def/void/export) `structural_boundaries: 151`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 152`, TODO / Stub Markers `planned_debt: 10`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Public / Exported Surface `api: 54`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Immutability (const/readonly/final) `immutability_locks: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.585
  * `Betweenness (structural):` 0.006671 | `Closeness (structural):` 0.091747
  * `Imports (Out-Degree: 40):` assert.h, vfs.h, builtin.h, compile.h, cstack.h, gc.h, objgenerator.h, objlist.h...
  * `Imported By (In-Degree: 389):` (Excluded from Brief to save tokens)

### `ports/stm32/mboot/main.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.632)
- **Top Global Matches:** file_cluster_4: 7.632, file_cluster_12: 8.209, file_cluster_16: 8.985
- **Magnitude:** 1005.86 | **LOC:** 1807 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **17**; blast radius 0.584; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.5%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `i2c_slave_process_rx_end` **(Compute Cores)** (Impact: 69.9)
  * `dfu_handle_tx` **(Many-Argument Workhorses)** (Impact: 38.8)
  * `stm32_main` **(Compute Cores)** (Impact: 35.5)
  * `pyb_usbdd_StrDescriptor` **(Many-Argument Workhorses)** (Impact: 30.1)
  * `hw_read` **(Compute Cores)** (Impact: 27.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 123 instances
* *State Mutation (weighted view):* 434
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 179`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 227`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 188`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Public / Exported Surface `api: 48`, Imports & Includes `import: 17`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.584
  * `Betweenness (structural):` 0.001709 | `Closeness (structural):` 0.014348
  * `Imports (Out-Degree: 27):` boardctrl.h, dfu.h, flash.h, i2cslave.h, irq.h, sha256.c, mboot.h, mpu.h...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `py/parse.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.445)
- **Top Global Matches:** file_cluster_6: 8.445, file_cluster_8: 9.61, file_cluster_4: 16.347
- **Magnitude:** 997.7 | **LOC:** 1408 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **14**; blast radius 0.436; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mp_parse` **(Many-Argument Workhorses)** (Impact: 161.4)
  * `fold_constants` **(Many-Argument Workhorses)** (Impact: 114.3)
  * `push_result_rule` **(Many-Argument Workhorses)** (Impact: 55.2)
  * `fold_logical_constants` **(Many-Argument Workhorses)** (Impact: 42.8)
  * `mp_parse_node_print` **(Many-Argument Workhorses)** (Impact: 36.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 98 instances
* *State Mutation (weighted view):* 329
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 244`, Structural Keywords (return/def/void/export) `structural_boundaries: 173`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 133`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.436
  * `Betweenness (structural):` 0.001157 | `Closeness (structural):` 0.063755
  * `Imports (Out-Degree: 24):` assert.h, builtin.h, grammar.h, lexer.h, objint.h, objstr.h, parse.h, parsenum.h...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `extmod/btstack/modbluetooth_btstack.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.886)
- **Top Global Matches:** file_cluster_4: 6.886, file_cluster_16: 7.563, file_cluster_15: 8.06
- **Magnitude:** 990.84 | **LOC:** 1552 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.1; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Debt Markers (formerly Tech Debt) (86.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `btstack_packet_handler_generic` **(Many-Argument Workhorses)** (Impact: 138.6)
  * `mp_bluetooth_gatts_register_service` **(Many-Argument Workhorses)** (Impact: 54.5)
  * `mp_bluetooth_gatts_notify_indicate` **(Many-Argument Workhorses)** (Impact: 35.2)
  * `mp_bluetooth_gatts_write` **(Many-Argument Workhorses)** (Impact: 31.5)
  * `btstack_packet_handler_att_server` **(Stateful Encapsulated Methods)** (Impact: 30.8)
    * *Intent:* // This needs to be separate to btstack_packet_handler otherwise we get // dual-delivery of the HCI_...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 243
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 233`, Structural Keywords (return/def/void/export) `structural_boundaries: 208`, Calls & Signatures With Arguments `args: 103`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 97`, TODO / Stub Markers `planned_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.1
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` modbluetooth_btstack.h, modbluetooth.h, btstack.h, mperrno.h, mphal.h, runtime.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ports/stm32/timer.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.391)
- **Top Global Matches:** file_cluster_6: 6.391, file_cluster_4: 8.106, file_cluster_16: 15.475
- **Magnitude:** 974.78 | **LOC:** 1775 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **9**; blast radius 0.141; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (37.5%)
- **Documentation Coverage:** 36.1702% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pyb_timer_channel` **(Many-Argument Workhorses)** (Impact: 116.8)
    * *Intent:* /// /// Notes for Timer.ENC modes: /// /// - Requires 2 pins, so one or both pins will need to be co...
  * `pyb_timer_init_helper` **(Many-Argument Workhorses)** (Impact: 49.4)
    * *Intent:* /// measures ticks of `source_freq` divided by `div` clock ticks. /// `deadtime` is only available o...
  * `timer_clock_enable` **(Compute Cores)** (Impact: 39.6)
  * `pyb_timer_channel_callback` **(Compute Cores)** (Impact: 35.3)
    * *Intent:* /// \method callback(fun) /// Set the function to be called when the timer channel triggers. /// `fu...
  * `timer_get_source_freq` **(Compute Cores)** (Impact: 33.6)
    * *Intent:* // Get the frequency (in Hz) of the source clock for the given timer. // On STM32F405/407/415/417 th...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 114 instances
* *State Mutation (weighted view):* 386
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 216`, Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 293`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 158`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 207`, Immutability (const/readonly/final) `immutability_locks: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.141
  * `Betweenness (structural):` 2.5e-05 | `Closeness (structural):` 0.006335
  * `Imports (Out-Degree: 20):` irq.h, pin.h, gc.h, runtime.h, servo.h, mpirq.h, stdint.h, string.h...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `py/profile.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 4.853)
- **Top Global Matches:** file_cluster_4: 4.853, file_cluster_6: 10.214, file_cluster_15: 10.625
- **Magnitude:** 922.06 | **LOC:** 846 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 0.13; role: Pure Consumer (Orchestrator)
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
* *Structure:* Branches & Conditionals `branch: 116`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 229`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.13
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.039875
  * `Imports (Out-Degree: 14):` bc0.h, gc.h, objfun.h, profile.h, runtime0.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tests/perf_bench/bm_hexiom.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.009)
- **Top Global Matches:** file_cluster_4: 6.009, file_cluster_15: 8.136, file_cluster_12: 8.976
- **Magnitude:** 914.46 | **LOC:** 658 | **CtrlFlow:** 33.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.1; role: Isolated/Orphan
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.1
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` io
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extmod/modframebuf.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.155)
- **Top Global Matches:** file_cluster_4: 8.155, file_cluster_12: 10.291, file_cluster_16: 10.942
- **Magnitude:** 908.64 | **LOC:** 930 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.128; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `framebuf_poly` **(Many-Argument Workhorses)** (Impact: 54.0)
  * `line` **(Many-Argument Workhorses)** (Impact: 53.1)
  * `framebuf_make_new_helper` **(Many-Argument Workhorses)** (Impact: 45.7)
  * `framebuf_scroll` **(Many-Argument Workhorses)** (Impact: 24.1)
  * `framebuf_blit` **(Many-Argument Workhorses)** (Impact: 23.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 139 instances
* *State Mutation (weighted view):* 429
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 118`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 151`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 49`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.128
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00019
  * `Imports (Out-Degree: 10):` font_petme128_8x8.h, binary.h, runtime.h, stdio.h, string.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `tests/ports/webassembly/asyncio_top_level_await.mjs` (JAVASCRIPT) | Magnitude: 15.82 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Print / Console Output (debug_prints: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 8)
- `tests/basics/builtin_override.py` (EMBEDDED_PYTHON) | Magnitude: 11.24 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Space Indentation (indent_spaces: 9), Imports & Includes (import: 8), State Mutation (state_mutation: 7)
- `tests/basics/weakref_finalize_basic.py` (EMBEDDED_PYTHON) | Magnitude: 13.4 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 20), Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 10), State Mutation (state_mutation: 7)
- `tests/basics/fun_code.py` (EMBEDDED_PYTHON) | Magnitude: 7.6 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Print / Console Output (debug_prints: 7), Defensive Checks (assert/try/guards) (safety: 6), State Mutation (state_mutation: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `ports/cc3200/misc/mperror.c` (C) | Magnitude: 86.14 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Calls & Signatures With Arguments (args: 31), Imports & Includes (import: 22)
- `tests/basics/async_await2.py` (EMBEDDED_PYTHON) | Magnitude: 25.22 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 7), State Mutation (state_mutation: 5), Print / Console Output (debug_prints: 5)
- `tests/basics/async_with_break.py` (EMBEDDED_PYTHON) | Magnitude: 31.42 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Print / Console Output (debug_prints: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Defensive Checks (assert/try/guards) (safety: 9)
- `ports/mimxrt/modos.c` (C) | Magnitude: 24.32 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Calls & Signatures With Arguments (args: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Pointers & Addressing (pointers: 10)
- `tests/micropython/viper_ptr8_store_boundary.py` (EMBEDDED_PYTHON) | Magnitude: 55.34 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), State Mutation (state_mutation: 18), Variable Declarations (core_var_decl: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `lib/cmsis/inc/core_sc300.h` (C) | Magnitude: 194.68 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 597), Space Indentation (indent_spaces: 377), Bitwise Operations (bitwise_ops: 256), Explicit Casts & Conversions (explicit_casts: 76)
- `drivers/ninaw10/nina_wifi_bsp.c` (C) | Magnitude: 39.94 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Calls & Signatures With Arguments (args: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Preprocessor Directives & Macros (macros: 13)
- `examples/natmod/re/re.c` (C) | Magnitude: 31.98 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 34), Space Indentation (indent_spaces: 30), Preprocessor Directives & Macros (macros: 19), Calls & Signatures With Arguments (args: 18)
- `examples/bluetooth/ble_simple_peripheral.py` (EMBEDDED_PYTHON) | Magnitude: 84.16 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), State Mutation (state_mutation: 26), Variable Declarations (core_var_decl: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 18)
- `tests/basics/memoryview1.py` (EMBEDDED_PYTHON) | Magnitude: 28.2 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 33), Manual Memory Allocation (memory_alloc: 28), State Mutation (state_mutation: 12), Space Indentation (indent_spaces: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/micropython/viper_types.py` (EMBEDDED_PYTHON) | Magnitude: 7.86 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Print / Console Output (debug_prints: 5), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `tests/micropython/viper_unop.py` (EMBEDDED_PYTHON) | Magnitude: 7.86 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `tests/micropython/viper_binop_arith_uint.py` (EMBEDDED_PYTHON) | Magnitude: 8.78 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 4), Comprehensions & Collection Pipelines (comprehensions: 4)
- `tests/micropython/viper_ptr16_load.py` (EMBEDDED_PYTHON) | Magnitude: 35.4 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 5)
- `tests/micropython/viper_ptr8_load.py` (EMBEDDED_PYTHON) | Magnitude: 35.4 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `tests/basics/struct2.py` (EMBEDDED_PYTHON) | Magnitude: 16.14 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 23), Space Indentation (indent_spaces: 23), Math & Scientific Calls (scientific: 13), Defensive Checks (assert/try/guards) (safety: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `ports/mimxrt/hal/resethandler_MIMXRT10xx.S` (ASSEMBLY) | Magnitude: 22.4 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 106), Space Indentation (indent_spaces: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Pointers & Addressing (pointers: 22)
- `tests/basics/try_finally_return.py` (EMBEDDED_PYTHON) | Magnitude: 27.62 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Print / Console Output (debug_prints: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Branches & Conditionals (branch: 11)
- `tests/unicode/file2.py` (PYTHON) | Magnitude: 18.42 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), File & Network I/O (io: 8), Print / Console Output (debug_prints: 6), Branches & Conditionals (branch: 4)
- `shared/tinyusb/mp_usbd_descriptor.c` (C) | Magnitude: 71.2 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Preprocessor Directives & Macros (macros: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Branches & Conditionals (branch: 13)
- `tests/perf_bench/core_locals.py` (PYTHON) | Magnitude: 26.96 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 166), Structural Keywords (return/def/void/export) (structural_boundaries: 10), State Mutation (state_mutation: 7), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `ports/stm32/qspi.h` (C) | Magnitude: 9.28 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 6), Calls & Signatures With Arguments (args: 5), Preprocessor Directives & Macros (macros: 4)
- `tests/extmod/cryptolib_aes128_ctr.py` (EMBEDDED_PYTHON) | Magnitude: 10.22 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Print / Console Output (debug_prints: 5), Defensive Checks (assert/try/guards) (safety: 4)
- `ports/webassembly/proxy_c.h` (C) | Magnitude: 17.8 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Public / Exported Surface (api: 14), Calls & Signatures With Arguments (args: 11), Pointers & Addressing (pointers: 8)
- `ports/stm32/mboot/fwupdate.py` (EMBEDDED_PYTHON) | Magnitude: 393.78 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 218), State Mutation (state_mutation: 97), Variable Declarations (core_var_decl: 67), snake_case Names (design_snake_case: 56)
- `ports/mimxrt/hal/phy/fsl_phy.h` (C) | Magnitude: 37.78 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 54), Documentation Blocks (doc: 43), Preprocessor Directives & Macros (macros: 36), Space Indentation (indent_spaces: 36)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `ports/renesas-ra/usbd.c` (C) | Magnitude: 2.92 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 5), Imports & Includes (import: 4), Space Indentation (indent_spaces: 3), Preprocessor Directives & Macros (macros: 2)
- `ports/cc3200/hal/utils.c` (C) | Magnitude: 4.28 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Preprocessor Directives & Macros (macros: 6), Calls & Signatures With Arguments (args: 3), Inline Assembly (inline_asm: 3)
- `lib/cmsis/inc/core_cm3.h` (C) | Magnitude: 195.02 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 614), Space Indentation (indent_spaces: 376), Bitwise Operations (bitwise_ops: 259), Explicit Casts & Conversions (explicit_casts: 76)
- `ports/renesas-ra/boards/EK_RA6M2/ra_gen/pin_data.c` (C) | Magnitude: 21.02 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Explicit Casts & Conversions (explicit_casts: 56), Preprocessor Directives & Macros (macros: 8), Bitwise Operations (bitwise_ops: 7)
- `ports/qemu/mcu/riscv/ticks.c` (C) | Magnitude: 9.24 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Preprocessor Directives & Macros (macros: 5), Pointers & Addressing (pointers: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/micropython/viper_binop_bitwise_uint.py` (EMBEDDED_PYTHON) | Magnitude: 14.74 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 22), Bitwise Operations (bitwise_ops: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 5)
- `tests/float/string_format.py` (PYTHON) | Magnitude: 3.38 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 3), Explicit Casts & Conversions (explicit_casts: 3), Space Indentation (indent_spaces: 3), Defensive Checks (assert/try/guards) (safety: 2)
- `tests/micropython/viper_subscr_multi.py` (EMBEDDED_PYTHON) | Magnitude: 12.12 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Bitwise Operations (bitwise_ops: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), State Mutation (state_mutation: 4), Calls & Signatures With Arguments (args: 3)
- `tests/inlineasm/rv32/asmloadstore.py` (PYTHON) | Magnitude: 8.26 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `ports/renesas-ra/gccollect.h` (C) | Magnitude: 27.3 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Public / Exported Surface (api: 12), Global State (globals: 12), Preprocessor Directives & Macros (macros: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `ports/rp2/rp2_pio.c` (C) | Magnitude: 599.38 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 628), Pointers & Addressing (pointers: 340), Branches & Conditionals (branch: 101), Calls & Signatures With Arguments (args: 100)
- `ports/renesas-ra/ra/ra_rtc.c` (C) | Magnitude: 326.54 | Delta: **0.127** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 232), Pointers & Addressing (pointers: 118), State Mutation (state_mutation: 77), Structural Keywords (return/def/void/export) (structural_boundaries: 55)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `ports/esp8266/network_wlan.c` (C) | Magnitude: 513.44 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 560), Pointers & Addressing (pointers: 181), Branches & Conditionals (branch: 143), Structural Keywords (return/def/void/export) (structural_boundaries: 104)
- `ports/mimxrt/hal/phy/device/phydp83867/fsl_phydp83867.c` (C) | Magnitude: 267.84 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 167), Pointers & Addressing (pointers: 77), State Mutation (state_mutation: 46), Branches & Conditionals (branch: 45)
- `ports/alif/machine_spi.c` (C) | Magnitude: 276.28 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 248), Pointers & Addressing (pointers: 97), Branches & Conditionals (branch: 52), State Mutation (state_mutation: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tests/multi_wlan/getaddrinfo.py` (PYTHON) | Magnitude: 4.7 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Defensive Checks (assert/try/guards) (safety: 6), Print / Console Output (debug_prints: 3)
- `tests/multi_bluetooth/ble_gap_advertise.py` (EMBEDDED_PYTHON) | Magnitude: 60.98 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Variable Declarations (core_var_decl: 16), State Mutation (state_mutation: 14), snake_case Names (design_snake_case: 13)
- `ports/stm32/usbhost/Class/HID/Src/usbh_hid_mouse.c` (C) | Magnitude: 47.32 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Pointers & Addressing (pointers: 29), Documentation Blocks (doc: 24), State Mutation (state_mutation: 13)
- `tests/stress/recursive_iternext.py` (PYTHON) | Magnitude: 12.12 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Branches & Conditionals (branch: 3), Calls & Signatures With Arguments (args: 3), Defensive Checks (assert/try/guards) (safety: 3)
- `tests/thread/thread_sleep2.py` (EMBEDDED_PYTHON) | Magnitude: 46.24 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Print / Console Output (debug_prints: 6), Async & Concurrency (concurrency: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `ports/mimxrt/machine_spi.c` (C) | Magnitude: 150.02 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 151), Pointers & Addressing (pointers: 106), State Mutation (state_mutation: 29), Branches & Conditionals (branch: 20)
- `ports/nrf/boards/PCA10059/modules/recover_uicr_regout0.c` (C) | Magnitude: 20.94 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Pointers & Addressing (pointers: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Branches & Conditionals (branch: 6)
- `ports/nrf/examples/ubluepy_temp.py` (EMBEDDED_PYTHON) | Magnitude: 67.54 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), State Mutation (state_mutation: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 13)
- `tests/ports/unix/time_mktime_localtime.py` (EMBEDDED_PYTHON) | Magnitude: 48.64 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), State Mutation (state_mutation: 13), Branches & Conditionals (branch: 9), Variable Declarations (core_var_decl: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `tools/ci.sh` -> Churn: **75.28%** | Cog Load: 27.1293% | Debt: 100.0%
- `ports/stm32/pyb_can.c` -> Churn: **57.68%** | Cog Load: 75.8759% | Debt: 10.8891%
- `ports/stm32/fdcan.c` -> Churn: **57.01%** | Cog Load: 66.3364% | Debt: 94.6641%
- `ports/stm32/can.c` -> Churn: **51.17%** | Cog Load: 66.2184% | Debt: 99.6052%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `py/compile.c` -> **Alessandro Gatti** (100.0% isolated ownership) | Magnitude: 2501.62
- `py/emitnative.c` -> **Alessandro Gatti** (100.0% isolated ownership) | Magnitude: 1457.16
- `extmod/nimble/modbluetooth_nimble.c` -> **Alessandro Gatti** (100.0% isolated ownership) | Magnitude: 1204.38
- `ports/stm32/uart.c` -> **Damien George** (100.0% isolated ownership) | Magnitude: 1070.74
- `py/lexer.c` -> **Damien George** (100.0% isolated ownership) | Magnitude: 1031.32

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `py/runtime.c` -> **Severity: 0.667** (Bridge: 0.0067 * Flux: 99.9929%)
- `drivers/cc3100/src/socket.c` -> **Severity: 0.49** (Bridge: 0.0049 * Flux: 100.0%)
- `drivers/cc3100/src/driver.c` -> **Severity: 0.45** (Bridge: 0.0045 * Flux: 99.9958%)
- `ports/cc3200/simplelink/oslib/osi_freertos.c` -> **Severity: 0.251** (Bridge: 0.003 * Flux: 83.4049%)
- `py/builtinimport.c` -> **Severity: 0.241** (Bridge: 0.0024 * Flux: 99.5629%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `py/mpprint.c` -> **Severity: 7.078** (Embedded: 0.0872 * Error Risk: 81.1857%)
- `py/runtime.c` -> **Severity: 5.957** (Embedded: 0.0917 * Error Risk: 64.9325%)
- `py/obj.h` -> **Severity: 5.559** (Embedded: 0.105 * Error Risk: 52.941%)
- `py/obj.c` -> **Severity: 5.493** (Embedded: 0.0943 * Error Risk: 58.257%)
- `py/runtime.h` -> **Severity: 5.455** (Embedded: 0.101 * Error Risk: 53.9999%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `py/obj.h` -> **Severity: 4169.3** (Blast Radius: 41.693 * Doc Risk: 100.0%)
- `py/misc.h` -> **Severity: 2256.0** (Blast Radius: 22.56 * Doc Risk: 100.0%)
- `py/vstr.c` -> **Severity: 1992.0** (Blast Radius: 19.92 * Doc Risk: 100.0%)
- `py/runtime.h` -> **Severity: 1624.0** (Blast Radius: 16.24 * Doc Risk: 100.0%)
- `py/obj.c` -> **Severity: 1430.8** (Blast Radius: 14.308 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 12714 literal sites + 322 sites through wrappers = 13036
- **`memory_alloc`:** 599 literal sites + 73 sites through wrappers = 672
- **`panics_and_aborts`:** 1460 literal sites + 32 sites through wrappers = 1492

- `list` (function, debug_prints, primitive): 69 call sites in 34 files -- `ports/nrf/examples/mountsd.py`
- `log` (function, debug_prints, primitive): 53 call sites in 1 files -- `ports/stm32/boards/NUCLEO_WB55/rfcore_firmware.py`
- `malloc` (macro, memory_alloc, via nimble_malloc): 19 call sites in 13 files -- `extmod/nimble/syscfg/syscfg.h`
- `sub` (function, debug_prints, primitive): 15 call sites in 8 files -- `tests/micropython/viper_binop_arith.py`
- `m_new_obj_maybe` (macro, memory_alloc, via m_new_maybe): 12 call sites in 9 files -- `py/misc.h`
- `m_new_maybe` (macro, memory_alloc, via m_malloc_maybe): 10 call sites in 7 files -- `py/misc.h`
- `mp_local_alloc` (macro, memory_alloc, primitive): 10 call sites in 8 files -- `py/pystack.h`
- `dump_version` (function, debug_prints, primitive): 7 call sites in 1 files -- `ports/stm32/boards/NUCLEO_WB55/rfcore_debug.py`
- `lfs2_malloc` (function, memory_alloc, primitive): 7 call sites in 1 files -- `lib/littlefs/lfs2_util.h`
- `task` (function, debug_prints, primitive): 7 call sites in 1 files -- `tests/extmod/asyncio_gather.py`
- `task` (function, debug_prints, primitive): 6 call sites in 1 files -- `tests/extmod/asyncio_event.py`
- `dump_memory_size` (function, debug_prints, primitive): 5 call sites in 1 files -- `ports/stm32/boards/NUCLEO_WB55/rfcore_debug.py`
*(+110 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 62125 call pairs -- scoped 34.2%, unique 8.1%, ambiguous 6.8%, external 50.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 43357 | 40.4% | 11.6% | 3.6% | 44.3% |
| embedded_python | 9941 | 17.3% | 0.0% | 15.2% | 67.5% |
| python | 8100 | 23.4% | 0.0% | 14.0% | 62.5% |
| shell | 358 | 24.3% | 0.0% | 0.0% | 75.7% |
| javascript | 336 | 4.8% | 0.0% | 5.4% | 89.9% |
| makefile | 24 | 0.0% | 0.0% | 0.0% | 100.0% |
| cpp | 9 | 44.4% | 0.0% | 11.1% | 44.4% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2085 source files by call graph, 1142 headers by include count, 2038 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `py/runtime.c` | 389 | 1200 | 2060 |
| `py/obj.c` | 342 | 994 | 1457 |
| `py/mpprint.c` | 295 | 648 | 1125 |
| `py/argcheck.c` | 161 | 255 | 488 |
| `py/malloc.c` | 143 | 284 | 643 |

| Header | Files that include it |
|---|---|
| `py/runtime.h` | 469 |
| `py/mphal.h` | 410 |
| `py/obj.h` | 188 |
| `py/mperrno.h` | 169 |
| `extmod/modmachine.h` | 93 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| _thread | 38 | 38 | 0 |
| lwip | 31 | 72 | 0 |
| mbedtls | 12 | 191 | 76 |
| tls | 10 | 10 | 0 |
| ffi | 6 | 6 | 0 |
| Crypto | 5 | 5 | 0 |
| hwconfig | 5 | 5 | 0 |
| serial | 4 | 6 | 0 |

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
