# ARCHITECTURAL_BRIEF: ldb-ecm-raspberry-pi
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/LdB-ECM/Raspberry-Pi.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 215 analyzed artifact(s), 68369 LOC.
- **Load-bearing artifact:** `FreeRTOSv10.1.1/FreeRTOS/Source/include/task.h` -- 15 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `FreeRTOSv10.1.1/FreeRTOS/Source/include/deprecated_definitions.h` -- pulls in 44 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `Arm32_64_USB/rpi-usb.c` at magnitude 2243.72 (structural weight, not risk).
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
| Total Artifacts | 377 |
| Analyzed Artifacts (Scanned) | 215 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 162 |
| Total LOC | 68369 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 57.0% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.8562 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.1227 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.8057 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 24 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 138 | 55015 | 64.2% |
| ASSEMBLY | 27 | 11450 | 12.6% |
| BATCH | 16 | 384 | 7.4% |
| MARKDOWN | 15 | 0 | 7.0% |
| MAKEFILE | 10 | 663 | 4.7% |
| PLAINTEXT | 6 | 0 | 2.8% |
| CPP | 3 | 857 | 1.4% |

## 4.1 SOURCE ENCODINGS
> 5 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 198 |
| utf-8 | bom | 12 |
| cp1252 | cp1252-fallback | 5 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 40%, Large Core Modules (3) 21%, Parameter Forwarders Files 16%, Data / Markup / Trivial 10%, State Mutators Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 194 | 90.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 21 | 9.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 162*

**Composition by Extension & Reason:**
- `.img`: 53x Excluded (Unsupported Extension: '.img')
- `.ld`: 28x Excluded (Unsupported Extension: '.ld')
- `.elf`: 18x Excluded (Unsupported Extension: '.elf')
- `.bin`: 14x Excluded (Unsupported Extension: '.bin')
- `.dat`: 14x Excluded (Unsupported Extension: '.dat')
- `.md`: 6x Excluded (ignored directory: Build), 1x Excluded (ignored directory: build)
- `.jpg`: 6x Excluded (Explicitly Denied Extension: '.JPG'), 1x Excluded (Explicitly Denied Extension: '.jpg')
- `no_extension`: 3x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mtl`: 4x Excluded (Unsupported Extension: '.mtl')
- `.map`: 1x Excluded (Embedded Hex Payload: 660 hex tokens in 589 LOC), 1x Excluded (Embedded Hex Payload: 1442 hex tokens in 1069 LOC), 1x Excluded (Embedded Hex Payload: 665 hex tokens in 572 LOC)
- `.o`: 4x Excluded (Explicitly Denied Extension: '.o')
- `.obj`: 2x Excluded (Explicitly Denied Extension: '.obj')
- `.readme`: 1x Excluded (Unsupported Extension: '.readme')
- `.url`: 1x Excluded (Unsupported Extension: '.url')
- `.bmp`: 1x Excluded (Explicitly Denied Extension: '.bmp')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 96.8 | 22.4 | 5.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 89.5 | 35.2 | 50.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.9 | 30.6 | 19.9 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 32.4 | 2.4 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 25.1 | 8.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 33.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 93.4 | 3.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 45.5 | 52.9 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1253 | 70 | 22 | `GLES2_Model/SDCard.c` |
| cleanup | 14 | 12 | 0 | `arduino/wstring.cpp` |
| guards | 2935 | 143 | 58 | `FreeRTOSv10.1.1/FreeRTOS/Source/queue.c` |
| danger | 194 | 62 | 2 | `FreeRTOSv10.1.1/FreeRTOS/Source/portable/GCC/RaspberryPi/portmacro.h` |
| concurrency | 94 | 23 | 1 | `10_virtualmemory/SmartStart64.S` |
| connectivity | 3803 | 172 | 57 | `FreeRTOSv10.1.1/FreeRTOS/Source/include/mpu_prototypes.h` |
| io | 53 | 21 | 0 | `GLES2_Model/rpi-GLES.c` |
| crypto | 0 | 0 | 0 | - |
| ipc | 55 | 2 | 0 | `Arm32_64_USB/rpi-usb.c` |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 27 | 10 | 0 | `FreeRTOSv10.1.1/Makefile` |
| events | 0 | 0 | 0 | - |
| tests | 0 | 0 | 0 | - |
| docs | 225 | 21 | 0 | `FreeRTOSv10.1.1/FreeRTOS/Source/include/task.h` |
| debt | 411 | 128 | 5 | `GLES2_Model/rpi-GLES.c` |
| mutation | 17116 | 115 | 277 | `Arm32_64_USB/rpi-usb.c` |
| dead_code | 1191 | 99 | 22 | `FreeRTOSv10.1.1/FreeRTOS/Source/tasks.c` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 15 | 6 | 0 | `PlayGround/main.c` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **3.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `GLES2_Model/rpi-GLES.c` (Hits: 10)
- `PlayGround/Makefile` (Hits: 6)
- `SimpleSched/Makefile` (Hits: 4)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **task.h** (`FreeRTOSv10.1.1/FreeRTOS/Source/include/task.h`) — 15 inbound connections
2. **FreeRTOS.h** (`FreeRTOSv10.1.1/FreeRTOS/Source/include/FreeRTOS.h`) — 14 inbound connections
3. **tasks.c** (`FreeRTOSv10.1.1/FreeRTOS/Source/tasks.c`) — 12 inbound connections
4. **rpi-smartstart.h** (`GLES2_Model/rpi-smartstart.h`) — 6 inbound connections
5. **list.c** (`FreeRTOSv10.1.1/FreeRTOS/Source/list.c`) — 5 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **deprecated_definitions.h** (`FreeRTOSv10.1.1/FreeRTOS/Source/include/deprecated_definitions.h`) — 44 outbound dependencies
2. **emb-stdio.c** (`PlayGround/emb-stdio.c`) — 12 outbound dependencies
3. **emb-stdio.c** (`SimpleSched/emb-stdio.c`) — 12 outbound dependencies
4. **rpi-SmartStart.c** (`GLES2_Model/rpi-SmartStart.c`) — 11 outbound dependencies
5. **rpi-SmartStart.c** (`GLES2_Rotate/rpi-SmartStart.c`) — 10 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `vsscanf` **(Many-Argument Workhorses)** (@ `PlayGround/emb-stdio.c`) -> Impact: **397.9** | LOC: 518
  * *Intent:* {--------------------------------------------------------------------------*/
- `vsscanf` **(Many-Argument Workhorses)** (@ `SimpleSched/emb-stdio.c`) -> Impact: **397.9** | LOC: 518
  * *Intent:* {--------------------------------------------------------------------------*/
- `vsscanf` **(Many-Argument Workhorses)** (@ `GLES2_Model/emb-stdio.c`) -> Impact: **397.6** | LOC: 512
  * *Intent:* {--------------------------------------------------------------------------*/
- `vsscanf` **(Many-Argument Workhorses)** (@ `Multicore/emb-stdio.c`) -> Impact: **397.6** | LOC: 512
  * *Intent:* {--------------------------------------------------------------------------*/
- `Process_Out` **(Many-Argument Workhorses)** (@ `PlayGround/emb-stdio.c`) -> Impact: **257.0** | LOC: 354
  * *Intent:* .--------------------------------------------------------------------------*/
- `Process_Out` **(Many-Argument Workhorses)** (@ `SimpleSched/emb-stdio.c`) -> Impact: **257.0** | LOC: 354
  * *Intent:* .--------------------------------------------------------------------------*/
- `ParseWaveFrontMesh` **(Many-Argument Workhorses)** (@ `GLES2_Model/rpi-GLES.c`) -> Impact: **216.3** | LOC: 345
- `_doprnt` **(Many-Argument Workhorses)** (@ `10_virtualmemory/emb-stdio.c`) -> Impact: **199.2** | LOC: 452
  * *Intent:* * @param fmt * Format string. * @param ap * Variable-length list of values that will be formatted. * @param putc_func * Character output function. It ...
- `_doprnt` **(Many-Argument Workhorses)** (@ `FreeRTOSv10.1.1/Demo/emb-stdio.c`) -> Impact: **199.2** | LOC: 452
  * *Intent:* * @param fmt * Format string. * @param ap * Variable-length list of values that will be formatted. * @param putc_func * Character output function. It ...
- `_doprnt` **(Many-Argument Workhorses)** (@ `Arm32_64_USB/emb-stdio.c`) -> Impact: **187.4** | LOC: 439
  * *Intent:* * @param fmt * Format string. * @param ap * Variable-length list of values that will be formatted. * @param putc_func * Character output function. It ...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `GLES2_Model` | 15 | 6367.66 | 24.84% | 27.29% |
| `Arm32_64_USB` | 12 | 5041.22 | 23.72% | 29.21% |
| `FreeRTOSv10.1.1/FreeRTOS/Source` | 8 | 4708.38 | 47.26% | 47.23% |
| `SD_FAT32` | 16 | 4563.94 | 16.82% | 22.08% |
| `PlayGround` | 10 | 4316.26 | 26.97% | 34.34% |
| `SimpleSched` | 11 | 3983.1 | 22.58% | 37.49% |
| `Multicore` | 14 | 3408.08 | 18.7% | 23.12% |
| `GL_GUI_STEP1` | 12 | 3209.3 | 19.75% | 31.32% |
| `10_virtualmemory` | 14 | 3169.34 | 21.54% | 26.43% |
| `GLES2` | 12 | 3007.18 | 17.09% | 33.76% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `SimpleSched/Makefile` -> **99.9447%** Exposure
- `Arm32_64_USB/SmartStart32.S` -> **99.5286%** Exposure
- `Core3Interrupt/SmartStart32.S` -> **99.5286%** Exposure
- `GLES2/SmartStart32.S` -> **99.5286%** Exposure
- `GL_GUI_STEP1/SmartStart32.S` -> **99.5286%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `10_virtualmemory/emb-stdio.c` -> **100.0%** Exposure
- `10_virtualmemory/mmu.c` -> **100.0%** Exposure
- `10_virtualmemory/windows.c` -> **100.0%** Exposure
- `Arm32_64_USB/emb-stdio.c` -> **100.0%** Exposure
- `Arm32_64_USB/rpi-SmartStart.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `FreeRTOSv10.1.1/FreeRTOS/Source/tasks.c` -> **58** Orphaned Functions | **0** Duplicates
- `FreeRTOSv10.1.1/FreeRTOS/Source/queue.c` -> **33** Orphaned Functions | **0** Duplicates
- `PlayGround/rpi-SmartStart.c` -> **33** Orphaned Functions | **0** Duplicates
- `SimpleSched/rpi-SmartStart.c` -> **32** Orphaned Functions | **0** Duplicates
- `Arm32_64_USB/rpi-SmartStart.c` -> **31** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `19` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `575` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `Arm32_64_USB/rpi-usb.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.186)
- **Top Global Matches:** file_cluster_6: 5.186, file_cluster_4: 10.866, file_cluster_8: 13.882
- **Magnitude:** 2243.72 | **LOC:** 3393 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 3.536; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.3%), Complexity Load (formerly Cognitive Load) (66.8%)
- **Documentation Coverage:** 86.944% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HcdProcessRootHubMessage` **(Many-Argument Workhorses)** (Impact: 164.7)
    * *Intent:* {==========================================================================*/
  * `EnumerateDevice` **(Many-Argument Workhorses)** (Impact: 85.3)
    * *Intent:* --------------------------------------------------------------------------*/
  * `UsbGetDescription` **(Compute Cores)** (Impact: 85.2)
    * *Intent:* --------------------------------------------------------------------------*/
  * `HCDChannelTransfer` **(Many-Argument Workhorses)** (Impact: 66.7)
    * *Intent:* --------------------------------------------------------------------------*/
  * `HCDReadStringDescriptor` **(Many-Argument Workhorses)** (Impact: 48.9)
    * *Intent:* --------------------------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 324 instances
* *State Mutation (weighted view):* 1073
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 400`, Structural Keywords (return/def/void/export) `structural_boundaries: 810`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 133`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 425`, Commented-Out Code `dead_code: 10`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 82`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 74`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.536
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004673
  * `Imports (Out-Degree: 4):` assert.h, rpi-smartstart.h, rpi-usb.h, stdbool.h, stdint.h, stdlib.h, string.h, wchar.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `FreeRTOSv10.1.1/FreeRTOS/Source/tasks.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.278)
- **Top Global Matches:** file_cluster_4: 6.278, file_cluster_15: 9.0, file_cluster_16: 9.153
- **Magnitude:** 1966.66 | **LOC:** 5111 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **9**; blast radius 10.822; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.1%), Debt Markers (formerly Tech Debt) (59.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `xTaskGenericNotifyFromISR` **(Many-Argument Workhorses)** (Impact: 47.8)
  * `vTaskPrioritySet` **(Many-Argument Workhorses)** (Impact: 46.0)
  * `prvInitialiseNewTask` **(Many-Argument Workhorses)** (Impact: 43.2)
    * *Intent:* /*-----------------------------------------------------------*/
  * `xTaskGenericNotify` **(Many-Argument Workhorses)** (Impact: 38.9)
  * `xTaskIncrementTick` **(I/O & Config Routines)** (Impact: 33.2)
    * *Intent:* /*----------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 270 instances
* *State Mutation (weighted view):* 891
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 403`, Structural Keywords (return/def/void/export) `structural_boundaries: 192`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 351`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 58`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 88`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.822
  * `Betweenness (structural):` 0.002819 | `Closeness (structural):` 0.056075
  * `Imports (Out-Degree: 8):` FreeRTOS.h, freertos_tasks_c_additions.h, stack_macros.h, stdio.h, stdlib.h, string.h, task.h, tasks_test_access_functions.h...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `GLES2_Model/SDCard.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.439)
- **Top Global Matches:** file_cluster_6: 7.439, file_cluster_8: 9.84, file_cluster_4: 15.385
- **Magnitude:** 1811.9 | **LOC:** 2497 | **CtrlFlow:** 20.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 3.842; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.7%), Complexity Load (formerly Cognitive Load) (69.9%)
- **Documentation Coverage:** 78.937% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LocateFATEntry` **(Many-Argument Workhorses)** (Impact: 98.2)
  * `sdTransferBlocks` **(Many-Argument Workhorses)** (Impact: 81.2)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `sdInitCard` **(Many-Argument Workhorses)** (Impact: 52.9)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `sdReadFile` **(Many-Argument Workhorses)** (Impact: 47.0)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `sdCreateFile` **(Many-Argument Workhorses)** (Impact: 46.1)
    * *Intent:* .--------------------------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 299 instances
* *State Mutation (weighted view):* 951
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 295`, Structural Keywords (return/def/void/export) `structural_boundaries: 354`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 79`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 353`, Commented-Out Code `dead_code: 11`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Immutability (const/readonly/final) `immutability_locks: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.842
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.009346
  * `Imports (Out-Degree: 4):` SDCard.h, assert.h, ctype.h, emb-stdio.h, rpi-smartstart.h, stdbool.h, stdint.h, string.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `SD_FAT32/SDCard.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.439)
- **Top Global Matches:** file_cluster_6: 7.439, file_cluster_8: 9.84, file_cluster_4: 15.385
- **Magnitude:** 1811.9 | **LOC:** 2497 | **CtrlFlow:** 20.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 3.536; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.7%), Complexity Load (formerly Cognitive Load) (69.9%)
- **Documentation Coverage:** 66.646% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LocateFATEntry` **(Many-Argument Workhorses)** (Impact: 98.2)
  * `sdTransferBlocks` **(Many-Argument Workhorses)** (Impact: 81.2)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `sdInitCard` **(Many-Argument Workhorses)** (Impact: 52.9)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `sdReadFile` **(Many-Argument Workhorses)** (Impact: 47.0)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `sdCreateFile` **(Many-Argument Workhorses)** (Impact: 46.1)
    * *Intent:* .--------------------------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 299 instances
* *State Mutation (weighted view):* 951
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 295`, Structural Keywords (return/def/void/export) `structural_boundaries: 354`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 79`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 353`, Commented-Out Code `dead_code: 11`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Immutability (const/readonly/final) `immutability_locks: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.536
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004673
  * `Imports (Out-Degree: 4):` SDCard.h, assert.h, ctype.h, emb-stdio.h, rpi-smartstart.h, stdbool.h, stdint.h, string.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `PlayGround/emb-stdio.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.259)
- **Top Global Matches:** file_cluster_6: 6.259, file_cluster_8: 10.855, file_cluster_4: 13.769
- **Magnitude:** 1782.3 | **LOC:** 1579 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 3.755; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.1%)
- **Documentation Coverage:** 88.78% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `vsscanf` **(Many-Argument Workhorses)** (Impact: 397.9)
    * *Intent:* {--------------------------------------------------------------------------*/
  * `Process_Out` **(Many-Argument Workhorses)** (Impact: 257.0)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `cvt_int` **(Many-Argument Workhorses)** (Impact: 67.3)
    * *Intent:* /* we are called with base 2, 8, 10 or 16 */ static const char digits[16] = "0123456789ABCDEF"; /* "...
  * `number` **(Many-Argument Workhorses)** (Impact: 65.7)
  * `cvt` **(Many-Argument Workhorses)** (Impact: 34.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 279 instances
* *State Mutation (weighted view):* 849
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 336`, Structural Keywords (return/def/void/export) `structural_boundaries: 173`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 291`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 12`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Immutability (const/readonly/final) `immutability_locks: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.755
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004673
  * `Imports (Out-Degree: 2):` ctype.h, emb-stdio.h, float.h, math.h, rpi-SmartStart.h, stdarg.h, stdbool.h, stddef.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `SimpleSched/emb-stdio.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.259)
- **Top Global Matches:** file_cluster_6: 6.259, file_cluster_8: 10.855, file_cluster_4: 13.769
- **Magnitude:** 1782.3 | **LOC:** 1579 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 3.536; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.1%)
- **Documentation Coverage:** 78.019% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `vsscanf` **(Many-Argument Workhorses)** (Impact: 397.9)
    * *Intent:* {--------------------------------------------------------------------------*/
  * `Process_Out` **(Many-Argument Workhorses)** (Impact: 257.0)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `cvt_int` **(Many-Argument Workhorses)** (Impact: 67.3)
    * *Intent:* /* we are called with base 2, 8, 10 or 16 */ static const char digits[16] = "0123456789ABCDEF"; /* "...
  * `number` **(Many-Argument Workhorses)** (Impact: 65.7)
  * `cvt` **(Many-Argument Workhorses)** (Impact: 34.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 279 instances
* *State Mutation (weighted view):* 849
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 336`, Structural Keywords (return/def/void/export) `structural_boundaries: 173`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 291`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 12`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Immutability (const/readonly/final) `immutability_locks: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.536
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004673
  * `Imports (Out-Degree: 2):` ctype.h, emb-stdio.h, float.h, math.h, rpi-SmartStart.h, stdarg.h, stdbool.h, stddef.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `FreeRTOSv10.1.1/loader/RaspberryPi/rpi-SmartStart.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.248)
- **Top Global Matches:** file_cluster_4: 6.248, file_cluster_15: 7.674, file_cluster_16: 8.238
- **Magnitude:** 1743.26 | **LOC:** 2510 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 4.088; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.9%), Complexity Load (formerly Cognitive Load) (64.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SelectObject` **(Many-Argument Workhorses)** (Impact: 44.7)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `PiConsole_Init` **(Many-Argument Workhorses)** (Impact: 39.5)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `Rectangle` **(Many-Argument Workhorses)** (Impact: 34.1)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `console_uart_init` **(Compute Cores)** (Impact: 25.0)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `set_Activity_LED` **(Compute Cores)** (Impact: 24.6)
    * *Intent:* .--------------------------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 293 instances
* *State Mutation (weighted view):* 944
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 233`, Structural Keywords (return/def/void/export) `structural_boundaries: 334`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 91`, Class / Struct Declarations `class_start: 72`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 358`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Public / Exported Surface `api: 92`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Immutability (const/readonly/final) `immutability_locks: 40`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.088
  * `Betweenness (structural):` 0.000285 | `Closeness (structural):` 0.026324
  * `Imports (Out-Degree: 2):` Font8x16.h, assert.h, rpi-SmartStart.h, stdarg.h, stdbool.h, stdint.h, string.h, types.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `PlayGround/rpi-SmartStart.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.139)
- **Top Global Matches:** file_cluster_4: 6.139, file_cluster_16: 7.748, file_cluster_15: 8.005
- **Magnitude:** 1688.82 | **LOC:** 1953 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 3.755; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.7%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (76.7%)
- **Documentation Coverage:** 88.78% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CvtBmpLine` **(Many-Argument Workhorses)** (Impact: 55.5)
  * `PiConsole_Init` **(Many-Argument Workhorses)** (Impact: 39.4)
  * `set_Activity_LED` **(Compute Cores)** (Impact: 24.5)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `LineTo` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `gpio_edgeDetect` **(Compute Cores)** (Impact: 16.9)
    * *Intent:* .-------------------------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 327 instances
* *State Mutation (weighted view):* 1038
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 192`, Structural Keywords (return/def/void/export) `structural_boundaries: 272`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 41`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 384`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 33`
* *Architecture:* Public / Exported Surface `api: 69`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Immutability (const/readonly/final) `immutability_locks: 44`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.755
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.004673
  * `Imports (Out-Degree: 2):` Font8x16.h, assert.h, rpi-SmartStart.h, stdarg.h, stdbool.h, stdint.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `SimpleSched/rpi-SmartStart.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.037)
- **Top Global Matches:** file_cluster_4: 7.037, file_cluster_15: 7.248, file_cluster_16: 7.503
- **Magnitude:** 1618.18 | **LOC:** 1878 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 4.537; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.5%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (77.3%)
- **Documentation Coverage:** 78.019% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CvtBmpLine` **(Many-Argument Workhorses)** (Impact: 55.5)
  * `PiConsole_Init` **(Many-Argument Workhorses)** (Impact: 39.3)
  * `LineTo` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `gpio_edgeDetect` **(Compute Cores)** (Impact: 16.9)
    * *Intent:* .-------------------------------------------------------------------------*/
  * `set_Activity_LED` **(Compute Cores)** (Impact: 15.6)
    * *Intent:* .--------------------------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 317 instances
* *State Mutation (weighted view):* 996
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 187`, Structural Keywords (return/def/void/export) `structural_boundaries: 261`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 41`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 362`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* Public / Exported Surface `api: 67`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Immutability (const/readonly/final) `immutability_locks: 41`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.537
  * `Betweenness (structural):` 8.8e-05 | `Closeness (structural):` 0.009346
  * `Imports (Out-Degree: 3):` Font8x16.h, assert.h, rpi-SmartStart.h, stdarg.h, stdbool.h, stdint.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Arm32_64_USB/rpi-SmartStart.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.75)
- **Top Global Matches:** file_cluster_4: 5.75, file_cluster_15: 8.431, file_cluster_16: 8.491
- **Magnitude:** 1588.66 | **LOC:** 1603 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 4.287; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (85.5%), Guard Balance (formerly Safety Score) (85.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 86.944% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CvtBmpLine` **(Many-Argument Workhorses)** (Impact: 55.5)
  * `PiConsole_Init` **(Many-Argument Workhorses)** (Impact: 39.3)
  * `set_Activity_LED` **(Compute Cores)** (Impact: 24.5)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `LineTo` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `gpio_edgeDetect` **(Compute Cores)** (Impact: 16.9)
    * *Intent:* .-------------------------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 315 instances
* *State Mutation (weighted view):* 988
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 185`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 358`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Public / Exported Surface `api: 51`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 35`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.287
  * `Betweenness (structural):` 4.4e-05 | `Closeness (structural):` 0.009346
  * `Imports (Out-Degree: 1):` Font8x16.h, assert.h, rpi-SmartStart.h, stdarg.h, stdbool.h, stdint.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Core3Interrupt/rpi-SmartStart.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.746)
- **Top Global Matches:** file_cluster_4: 5.746, file_cluster_15: 8.426, file_cluster_16: 8.487
- **Magnitude:** 1588.66 | **LOC:** 1603 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 3.755; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (85.5%), Guard Balance (formerly Safety Score) (85.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 77.356% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CvtBmpLine` **(Many-Argument Workhorses)** (Impact: 55.5)
  * `PiConsole_Init` **(Many-Argument Workhorses)** (Impact: 39.3)
  * `set_Activity_LED` **(Compute Cores)** (Impact: 24.5)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `LineTo` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `gpio_edgeDetect` **(Compute Cores)** (Impact: 16.9)
    * *Intent:* .-------------------------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 315 instances
* *State Mutation (weighted view):* 988
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 185`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 358`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Public / Exported Surface `api: 51`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 35`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.755
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.004673
  * `Imports (Out-Degree: 2):` Font8x16.h, assert.h, rpi-SmartStart.h, stdarg.h, stdbool.h, stdint.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `GLES2/rpi-SmartStart.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.75)
- **Top Global Matches:** file_cluster_4: 5.75, file_cluster_15: 8.431, file_cluster_16: 8.491
- **Magnitude:** 1588.66 | **LOC:** 1603 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 4.537; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (85.5%), Guard Balance (formerly Safety Score) (85.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 79.192% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CvtBmpLine` **(Many-Argument Workhorses)** (Impact: 55.5)
  * `PiConsole_Init` **(Many-Argument Workhorses)** (Impact: 39.3)
  * `set_Activity_LED` **(Compute Cores)** (Impact: 24.5)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `LineTo` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `gpio_edgeDetect` **(Compute Cores)** (Impact: 16.9)
    * *Intent:* .-------------------------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 315 instances
* *State Mutation (weighted view):* 988
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 185`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 358`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Public / Exported Surface `api: 51`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 35`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.537
  * `Betweenness (structural):` 4.4e-05 | `Closeness (structural):` 0.009346
  * `Imports (Out-Degree: 1):` Font8x16.h, assert.h, rpi-SmartStart.h, stdarg.h, stdbool.h, stdint.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `GL_GUI_STEP1/rpi-SmartStart.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.75)
- **Top Global Matches:** file_cluster_4: 5.75, file_cluster_15: 8.431, file_cluster_16: 8.491
- **Magnitude:** 1588.66 | **LOC:** 1603 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 4.537; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (85.5%), Guard Balance (formerly Safety Score) (85.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 91.483% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CvtBmpLine` **(Many-Argument Workhorses)** (Impact: 55.5)
  * `PiConsole_Init` **(Many-Argument Workhorses)** (Impact: 39.3)
  * `set_Activity_LED` **(Compute Cores)** (Impact: 24.5)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `LineTo` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `gpio_edgeDetect` **(Compute Cores)** (Impact: 16.9)
    * *Intent:* .-------------------------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 315 instances
* *State Mutation (weighted view):* 988
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 185`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 358`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Public / Exported Surface `api: 51`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 35`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.537
  * `Betweenness (structural):` 4.4e-05 | `Closeness (structural):` 0.009346
  * `Imports (Out-Degree: 1):` Font8x16.h, assert.h, rpi-SmartStart.h, stdarg.h, stdbool.h, stdint.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `myBlinker/rpi-SmartStart.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.748)
- **Top Global Matches:** file_cluster_4: 5.748, file_cluster_15: 8.428, file_cluster_16: 8.486
- **Magnitude:** 1588.32 | **LOC:** 1605 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 3.974; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.0%), Debt Markers (formerly Tech Debt) (83.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 86.077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CvtBmpLine` **(Many-Argument Workhorses)** (Impact: 55.5)
  * `PiConsole_Init` **(Many-Argument Workhorses)** (Impact: 39.3)
  * `set_Activity_LED` **(Compute Cores)** (Impact: 24.5)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `LineTo` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `gpio_edgeDetect` **(Compute Cores)** (Impact: 16.9)
    * *Intent:* .-------------------------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 315 instances
* *State Mutation (weighted view):* 988
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 184`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 358`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Public / Exported Surface `api: 52`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 35`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.974
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.004673
  * `Imports (Out-Degree: 1):` Font8x16.h, assert.h, rpi-SmartStart.h, stdarg.h, stdbool.h, stdint.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `GLES2_Model/rpi-SmartStart.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.668)
- **Top Global Matches:** file_cluster_4: 6.668, file_cluster_15: 7.55, file_cluster_16: 7.643
- **Magnitude:** 1544.18 | **LOC:** 1603 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 5.747; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.6%), Debt Markers (formerly Tech Debt) (83.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 78.937% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CvtBmpLine` **(Many-Argument Workhorses)** (Impact: 55.5)
  * `PiConsole_Init` **(Many-Argument Workhorses)** (Impact: 39.0)
  * `LineTo` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `gpio_edgeDetect` **(Compute Cores)** (Impact: 16.6)
    * *Intent:* .-------------------------------------------------------------------------*/
  * `set_Activity_LED` **(Compute Cores)** (Impact: 15.6)
    * *Intent:* .--------------------------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 308 instances
* *State Mutation (weighted view):* 959
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 176`, Structural Keywords (return/def/void/export) `structural_boundaries: 222`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 343`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* Public / Exported Surface `api: 58`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 30`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.747
  * `Betweenness (structural):` 8.8e-05 | `Closeness (structural):` 0.018692
  * `Imports (Out-Degree: 1):` Font8x16.h, assert.h, errno.h, rpi-SmartStart.h, stdarg.h, stdbool.h, stdint.h, stdlib.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `Multicore/rpi-SmartStart.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.764)
- **Top Global Matches:** file_cluster_4: 6.764, file_cluster_15: 7.579, file_cluster_16: 7.655
- **Magnitude:** 1543.36 | **LOC:** 1558 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 5.351; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.0%), Debt Markers (formerly Tech Debt) (83.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 73.735% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CvtBmpLine` **(Many-Argument Workhorses)** (Impact: 55.5)
  * `PiConsole_Init` **(Many-Argument Workhorses)** (Impact: 39.0)
  * `LineTo` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `gpio_edgeDetect` **(Compute Cores)** (Impact: 16.6)
    * *Intent:* .-------------------------------------------------------------------------*/
  * `set_Activity_LED` **(Compute Cores)** (Impact: 15.6)
    * *Intent:* .--------------------------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 307 instances
* *State Mutation (weighted view):* 957
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 181`, Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 343`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* Public / Exported Surface `api: 50`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 35`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.351
  * `Betweenness (structural):` 4.4e-05 | `Closeness (structural):` 0.009346
  * `Imports (Out-Degree: 1):` Font8x16.h, assert.h, rpi-SmartStart.h, stdarg.h, stdbool.h, stdint.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `SD_FAT32/rpi-SmartStart.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.389)
- **Top Global Matches:** file_cluster_4: 6.389, file_cluster_15: 7.761, file_cluster_16: 7.873
- **Magnitude:** 1408.82 | **LOC:** 1478 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 5.289; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (84.4%), Guard Balance (formerly Safety Score) (84.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 66.646% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CvtBmpLine` **(Many-Argument Workhorses)** (Impact: 55.5)
  * `PiConsole_Init` **(Many-Argument Workhorses)** (Impact: 38.9)
  * `LineTo` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `gpio_edgeDetect` **(Compute Cores)** (Impact: 16.6)
    * *Intent:* .-------------------------------------------------------------------------*/
  * `set_Activity_LED` **(Compute Cores)** (Impact: 15.6)
    * *Intent:* .--------------------------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 282 instances
* *State Mutation (weighted view):* 866
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 162`, Structural Keywords (return/def/void/export) `structural_boundaries: 213`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 302`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Public / Exported Surface `api: 56`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 29`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.289
  * `Betweenness (structural):` 6.6e-05 | `Closeness (structural):` 0.014019
  * `Imports (Out-Degree: 1):` Font8x16.h, assert.h, errno.h, rpi-SmartStart.h, stdarg.h, stdbool.h, stdint.h, string.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `FreeRTOSv10.1.1/FreeRTOS/Source/queue.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.475)
- **Top Global Matches:** file_cluster_6: 6.475, file_cluster_4: 7.868, file_cluster_15: 15.467
- **Magnitude:** 1256.72 | **LOC:** 2942 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 3.846; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.3%), Debt Markers (formerly Tech Debt) (54.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `xQueueGenericSend` **(Many-Argument Workhorses)** (Impact: 90.9)
    * *Intent:* /*-----------------------------------------------------------*/
  * `xQueueGenericSendFromISR` **(Many-Argument Workhorses)** (Impact: 65.6)
    * *Intent:* /*-----------------------------------------------------------*/
  * `xQueueSemaphoreTake` **(Many-Argument Workhorses)** (Impact: 55.8)
    * *Intent:* /*-----------------------------------------------------------*/
  * `xQueuePeek` **(Many-Argument Workhorses)** (Impact: 51.4)
    * *Intent:* /*-----------------------------------------------------------*/
  * `xQueueReceive` **(Many-Argument Workhorses)** (Impact: 51.0)
    * *Intent:* /*-----------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 129 instances
* *State Mutation (weighted view):* 402
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 293`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 144`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 33`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 105`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.846
  * `Betweenness (structural):` 0.000527 | `Closeness (structural):` 0.02243
  * `Imports (Out-Degree: 8):` FreeRTOS.h, croutine.h, queue.h, stdlib.h, string.h, task.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `GLES2_Rotate/rpi-SmartStart.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.951)
- **Top Global Matches:** file_cluster_15: 6.951, file_cluster_16: 7.119, file_cluster_12: 7.66
- **Magnitude:** 1183.0 | **LOC:** 1363 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 5.527; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (88.2%), Guard Balance (formerly Safety Score) (81.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 88.27% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PiConsole_Init` **(Many-Argument Workhorses)** (Impact: 38.8)
  * `LineTo` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `gpio_edgeDetect` **(Compute Cores)** (Impact: 16.6)
    * *Intent:* .-------------------------------------------------------------------------*/
  * `set_Activity_LED` **(Compute Cores)** (Impact: 15.6)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `DiagLine16` **(Stateful Encapsulated Methods)** (Impact: 13.5)
    * *Intent:* .--------------------------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 227 instances
* *State Mutation (weighted view):* 699
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 144`, Structural Keywords (return/def/void/export) `structural_boundaries: 207`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 245`, TODO / Stub Markers `planned_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* Public / Exported Surface `api: 55`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 29`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.527
  * `Betweenness (structural):` 6.6e-05 | `Closeness (structural):` 0.014019
  * `Imports (Out-Degree: 1):` Font8x16.h, assert.h, errno.h, rpi-SmartStart.h, stdarg.h, stdbool.h, stdint.h, string.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `Multicore/emb-stdio.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.973)
- **Top Global Matches:** file_cluster_8: 8.973, file_cluster_3: 16.115, file_cluster_6: 20.911
- **Magnitude:** 1171.3 | **LOC:** 872 | **CtrlFlow:** 37.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 3.755; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.8%), Guard Balance (formerly Safety Score) (80.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 73.735% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `vsscanf` **(Many-Argument Workhorses)** (Impact: 397.6)
    * *Intent:* {--------------------------------------------------------------------------*/
  * `emb_vsprintf` **(Many-Argument Workhorses)** (Impact: 114.5)
  * `number` **(Many-Argument Workhorses)** (Impact: 85.7)
  * `sscanf` **(Parameter Forwarders)** (Impact: 4.5)
    * *Intent:* {--------------------------------------------------------------------------*/
  * `checkdigit` **(Encapsulated Accessors)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 177 instances
* *State Mutation (weighted view):* 534
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 234`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 180`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 6`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.755
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004673
  * `Imports (Out-Degree: 2):` ctype.h, emb-stdio.h, rpi-SmartStart.h, stdarg.h, stdbool.h, stddef.h, stdint.h, stdlib.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `GLES2_Model/emb-stdio.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.97)
- **Top Global Matches:** file_cluster_8: 8.97, file_cluster_3: 16.113, file_cluster_6: 20.909
- **Magnitude:** 1171.28 | **LOC:** 871 | **CtrlFlow:** 37.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 3.842; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.8%), Guard Balance (formerly Safety Score) (80.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 78.937% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `vsscanf` **(Many-Argument Workhorses)** (Impact: 397.6)
    * *Intent:* {--------------------------------------------------------------------------*/
  * `emb_vsprintf` **(Many-Argument Workhorses)** (Impact: 114.5)
  * `number` **(Many-Argument Workhorses)** (Impact: 85.7)
  * `sscanf` **(Parameter Forwarders)** (Impact: 4.5)
    * *Intent:* {--------------------------------------------------------------------------*/
  * `checkdigit` **(Encapsulated Accessors)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 177 instances
* *State Mutation (weighted view):* 534
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 234`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 180`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 6`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.842
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.009346
  * `Imports (Out-Degree: 3):` ctype.h, emb-stdio.h, rpi-smartstart.h, stdarg.h, stdbool.h, stdint.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `10_virtualmemory/windows.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.574)
- **Top Global Matches:** file_cluster_4: 6.574, file_cluster_12: 8.17, file_cluster_16: 8.828
- **Magnitude:** 1137.56 | **LOC:** 1056 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 3.426; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.7%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SelectObject` **(Many-Argument Workhorses)** (Impact: 44.7)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `PiConsole_Init` **(Many-Argument Workhorses)** (Impact: 39.6)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `Rectangle` **(Many-Argument Workhorses)** (Impact: 34.1)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `LineTo` **(Many-Argument Workhorses)** (Impact: 23.8)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `TextOut` **(Many-Argument Workhorses)** (Impact: 20.6)
    * *Intent:* .--------------------------------------------------------------------------*/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 213 instances
* *State Mutation (weighted view):* 674
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 146`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 248`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.426
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.004673
  * `Imports (Out-Degree: 3):` Font8x16.h, rpi-smartstart.h, stdbool.h, stdint.h, windows.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `GLES2_Model/rpi-GLES.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.119)
- **Top Global Matches:** file_cluster_15: 7.119, file_cluster_4: 7.441, file_cluster_16: 7.854
- **Magnitude:** 939.86 | **LOC:** 1339 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 3.426; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.0%)
- **Documentation Coverage:** 78.937% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ParseWaveFrontMesh` **(Many-Argument Workhorses)** (Impact: 216.3)
  * `SetupRenderer` **(Many-Argument Workhorses)** (Impact: 22.8)
  * `CreateVertexData` **(Many-Argument Workhorses)** (Impact: 21.5)
  * `TransformPoint3D` **(Many-Argument Workhorses)** (Impact: 18.1)
    * *Intent:* {--------------------------------------------------------------------------*/
  * `DoRotate` **(Type Conversions)** (Impact: 14.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 149 instances
* *State Mutation (weighted view):* 508
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 118`, Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 26`
* *Risk/State:* State Mutation `state_mutation: 210`, Commented-Out Code `dead_code: 12`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 38`, Imports & Includes `import: 9`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.426
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004673
  * `Imports (Out-Degree: 7):` SDCard.h, emb-stdio.h, float.h, math.h, rpi-GLES.h, rpi-smartstart.h, stdbool.h, stdint.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `arduino/wstring.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.055)
- **Top Global Matches:** file_cluster_15: 6.055, file_cluster_11: 7.986, file_cluster_16: 8.371
- **Magnitude:** 689.1 | **LOC:** 824 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 8.164; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.8%), Guard Balance (formerly Safety Score) (67.9%)
- **Documentation Coverage:** 87.76% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `String::replace` **(Compute Cores)** (Impact: 28.1)
  * `ltoa` **(Many-Argument Workhorses)** (Impact: 19.8)
  * `String::lastIndexOf` **(Compute Cores)** (Impact: 16.2)
  * `ultoa` **(Many-Argument Workhorses)** (Impact: 11.1)
  * `String::getBytes` **(Type Conversions)** (Impact: 10.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 78 instances
* *State Mutation (weighted view):* 255
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 111`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 87`
* *Risk/State:* State Mutation `state_mutation: 99`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 75`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 8.164
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.009346
  * `Imports (Out-Degree: 0):` WString.h, math.h, stdint.h, stdio.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `10_virtualmemory/emb-stdio.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 4.651)
- **Top Global Matches:** file_cluster_4: 4.651, file_cluster_6: 9.658, file_cluster_15: 10.846
- **Magnitude:** 683.86 | **LOC:** 888 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 3.426; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.0%), Guard Balance (formerly Safety Score) (82.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 32.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_doprnt` **(Many-Argument Workhorses)** (Impact: 199.2)
    * *Intent:* * @param fmt * Format string. * @param ap * Variable-length list of values that will be formatted. *...
  * `ulong_to_string` **(Many-Argument Workhorses)** (Impact: 27.2)
    * *Intent:* /*#define ALWAYS_USE_DIVISION*/ /** * Convert an unsigned long integer to a string. * * @param num *...
  * `printf` **(Compute Cores)** (Impact: 6.1)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `vprintf` **(Compute Cores)** (Impact: 5.9)
    * *Intent:* .--------------------------------------------------------------------------*/
  * `blockprn_to_buf` **(Stateful Encapsulated Methods)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 131 instances
* *State Mutation (weighted view):* 400
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 138`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.426
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004673
  * `Imports (Out-Degree: 1):` emb-stdio.h, limits.h, stdarg.h, stdbool.h, stddef.h, stdint.h, string.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `GLES2/Makefile` (MAKEFILE) | Magnitude: 37.8 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 34), UPPER_CASE Names (design_upper_case: 34), Function Declarations (func_start: 26), Tab Indentation (indent_tabs: 17)
- `GLES2_Model/Makefile` (MAKEFILE) | Magnitude: 37.8 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 34), UPPER_CASE Names (design_upper_case: 34), Function Declarations (func_start: 26), Tab Indentation (indent_tabs: 17)
- `GL_GUI_STEP1/Makefile` (MAKEFILE) | Magnitude: 37.8 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 34), UPPER_CASE Names (design_upper_case: 34), Function Declarations (func_start: 26), Tab Indentation (indent_tabs: 17)
- `myBlinker/Makefile` (MAKEFILE) | Magnitude: 37.8 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 34), UPPER_CASE Names (design_upper_case: 34), Function Declarations (func_start: 26), Tab Indentation (indent_tabs: 17)
- `FreeRTOSv10.1.1/FreeRTOS/Source/portable/MemMang/heap_2.c` (C) | Magnitude: 91.54 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 91), Pointers & Addressing (pointers: 46), State Mutation (state_mutation: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `GLES2_Rotate/Main.c` (C) | Magnitude: 4.42 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 12), Imports & Includes (import: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 4)
- `PlayGround/Makefile` (MAKEFILE) | Magnitude: 24.6 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 27), UPPER_CASE Names (design_upper_case: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Function Declarations (func_start: 17)
- `SimpleSched/Makefile` (MAKEFILE) | Magnitude: 26.1 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Function Declarations (func_start: 18), Variable Declarations (core_var_decl: 18), UPPER_CASE Names (design_upper_case: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 16)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `FreeRTOSv10.1.1/FreeRTOS/Source/tasks.c` -> **Severity: 0.282** (Bridge: 0.0028 * Flux: 99.9804%)
- `FreeRTOSv10.1.1/FreeRTOS/Source/portable/GCC/RaspberryPi/port.c` -> **Severity: 0.123** (Bridge: 0.0012 * Flux: 100.0%)
- `FreeRTOSv10.1.1/FreeRTOS/Source/timers.c` -> **Severity: 0.083** (Bridge: 0.0008 * Flux: 99.0713%)
- `FreeRTOSv10.1.1/FreeRTOS/Source/queue.c` -> **Severity: 0.052** (Bridge: 0.0005 * Flux: 99.2722%)
- `FreeRTOSv10.1.1/loader/RaspberryPi/rpi-SmartStart.c` -> **Severity: 0.028** (Bridge: 0.0003 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `FreeRTOSv10.1.1/FreeRTOS/Source/tasks.c` -> **Severity: 3.596** (Embedded: 0.0561 * Error Risk: 64.1242%)
- `FreeRTOSv10.1.1/Demo/emb-stdio.c` -> **Severity: 2.715** (Embedded: 0.0329 * Error Risk: 82.4997%)
- `FreeRTOSv10.1.1/FreeRTOS/Source/portable/GCC/RaspberryPi/port.c` -> **Severity: 2.675** (Embedded: 0.0354 * Error Risk: 75.5424%)
- `FreeRTOSv10.1.1/FreeRTOS/Source/list.c` -> **Severity: 2.643** (Embedded: 0.0376 * Error Risk: 70.2706%)
- `FreeRTOSv10.1.1/loader/RaspberryPi/rpi-SmartStart.c` -> **Severity: 1.971** (Embedded: 0.0263 * Error Risk: 74.8769%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `FreeRTOSv10.1.1/FreeRTOS/Source/tasks.c` -> **Severity: 1082.2** (Blast Radius: 10.822 * Doc Risk: 100.0%)
- `RayCast/rpi-BasicHardware.c` -> **Severity: 913.3** (Blast Radius: 9.133 * Doc Risk: 100.0%)
- `FreeRTOSv10.1.1/loader/RaspberryPi/rpi-SmartStart.h` -> **Severity: 745.2** (Blast Radius: 7.452 * Doc Risk: 100.0%)
- `arduino/wstring.cpp` -> **Severity: 716.473** (Blast Radius: 8.164 * Doc Risk: 87.76%)
- `RayCast/printf_64.inc` -> **Severity: 633.3** (Blast Radius: 6.333 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3025 call pairs -- scoped 32.5%, unique 14.6%, ambiguous 4.0%, external 48.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 2827 | 31.0% | 15.6% | 3.6% | 49.8% |
| cpp | 192 | 54.7% | 0.0% | 10.4% | 34.9% |
| makefile | 6 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 105 source files by call graph, 73 headers by include count, 37 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `FreeRTOSv10.1.1/FreeRTOS/Source/tasks.c` | 12 | 43 | 67 |
| `FreeRTOSv10.1.1/FreeRTOS/Source/list.c` | 5 | 39 | 65 |
| `FreeRTOSv10.1.1/FreeRTOS/Source/portable/GCC/RaspberryPi/port.c` | 5 | 45 | 50 |
| `FreeRTOSv10.1.1/FreeRTOS/Source/queue.c` | 2 | 11 | 38 |
| `FreeRTOSv10.1.1/FreeRTOS/Source/timers.c` | 2 | 3 | 8 |

| Header | Files that include it |
|---|---|
| `10_virtualmemory/rpi-SmartStart.h` | 18 |
| `FreeRTOSv10.1.1/FreeRTOS/Source/include/task.h` | 15 |
| `FreeRTOSv10.1.1/FreeRTOS/Source/include/FreeRTOS.h` | 14 |
| `GLES2_Model/rpi-smartstart.h` | 6 |
| `FreeRTOSv10.1.1/FreeRTOS/Source/include/timers.h` | 4 |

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
