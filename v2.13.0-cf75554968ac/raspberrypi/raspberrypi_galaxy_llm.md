# ARCHITECTURAL_BRIEF: raspberrypi
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/dwelch67/raspberrypi.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 557 analyzed artifact(s), 35949 LOC.
- **Load-bearing artifact:** `twain/zutil.h` -- 7 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `jtagproxy/ft232rl/parport.c` -- pulls in 12 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `tas/tas.c` at magnitude 4047.12 (structural weight, not risk).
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
| Total Artifacts | 930 |
| Analyzed Artifacts (Scanned) | 557 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 373 |
| Total LOC | 35949 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 59.9% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.9589 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.1017 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.6575 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 33 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 217 | 27542 | 39.0% |
| MARKDOWN | 118 | 0 | 21.2% |
| ASSEMBLY | 116 | 4981 | 20.8% |
| MAKEFILE | 99 | 3426 | 17.8% |
| PLAINTEXT | 7 | 0 | 1.3% |

## 4.1 SOURCE ENCODINGS
All 557 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules 31%, Data / Markup / Trivial 26%, Parameter Forwarders Files 21%, Interface Declarations Files 8%, Large Core Modules (3) 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 432 | 77.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 125 | 22.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 373*

**Composition by Extension & Reason:**
- `no_extension`: 107x Unsupported Format (.undeterminable), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.o`: 58x Excluded (Explicitly Denied Extension: '.o')
- `.h`: 24x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (Embedded Hex Payload: 4352 hex tokens in 2822 LOC), 2x Excluded (Embedded Hex Payload: 4402 hex tokens in 2906 LOC)
- `.elf`: 28x Excluded (Unsupported Extension: '.elf')
- `.list`: 28x Excluded (Unsupported Extension: '.list')
- `.hex`: 26x Excluded (Unsupported Extension: '.hex')
- `.c`: 25x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cfg`: 20x Excluded (Unsupported Extension: '.cfg')
- `.img`: 15x Excluded (Unsupported Extension: '.img')
- `.bin`: 14x Excluded (Unsupported Extension: '.bin')
- `.s`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Statistical Anomaly (Z-Score: -5.26 < -4.55), 1x Excluded (Monolithic Amalgamation: 1048579 LOC exceeds the 150000 LOC backstop)
- `.ps`: 6x Excluded (Unsupported Extension: '.ps')
- `.bc`: 2x Excluded (Unsupported Extension: '.bc')
- `.txt`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.a`: 1x Excluded (Explicitly Denied Extension: '.a')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 96.1 | 21.9 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 92.3 | 28.2 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 45.5 | 37.8 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 8.7 | 2.4 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 77.8 | 10.8 | 8.2 | 8.2 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 39.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.9 | 6.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 91.4 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 154 | 27 | 0 | `twain/inflate.c` |
| cleanup | 745 | 107 | 8 | `spi01/Makefile` |
| guards | 320 | 36 | 0 | `twain/zlib.h` |
| danger | 51 | 14 | 0 | `twain/deflate.c` |
| concurrency | 60 | 10 | 0 | `boards/pi2/SVC/blinker01/vectors.s` |
| connectivity | 3044 | 416 | 15 | `twain/zlib.h` |
| io | 195 | 109 | 2 | `tas/tas.c` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 39 | 9 | 0 | `boards/piaplus/mmu/novectors.s` |
| tests | 0 | 0 | 0 | - |
| docs | 1 | 1 | 0 | `gps_clock/notmain.c` |
| debt | 150 | 12 | 0 | `tas/tas.c` |
| mutation | 8431 | 280 | 26 | `tas/tas.c` |
| dead_code | 1733 | 321 | 8 | `tas/tas.c` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 528 | 76 | 1 | `twain/Makefile` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tas/tas.c` (Hits: 8)
- `spi01/blinker02.s` (Hits: 6)
- `bootloader07/Makefile` (Hits: 5)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **zutil.h** (`twain/zutil.h`) — 7 inbound connections
2. **zlib.h** (`twain/zlib.h`) — 5 inbound connections
3. **inftrees.h** (`twain/inftrees.h`) — 3 inbound connections
4. **twain.c** (`twain/twain.c`) — 3 inbound connections
5. **BCM2835.h** (`bootloader07/BCM2835.h`) — 2 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **parport.c** (`jtagproxy/ft232rl/parport.c`) — 12 outbound dependencies
2. **parport_fast.c** (`jtagproxy/ft232rl/parport_fast.c`) — 12 outbound dependencies
3. **parport.c** (`jtagproxy/msplaunchpad/parport.c`) — 11 outbound dependencies
4. **syscalls.c** (`newlib0/syscalls.c`) — 10 outbound dependencies
5. **ser.c** (`bootloader01/ser.c`) — 8 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `assemble` **(Many-Argument Workhorses)** (@ `tas/tas.c`) -> Impact: **762.1** | LOC: 1722
  * *Intent:* //-------------------------------------------------------------------
- `inflate` **(Many-Argument Workhorses)** (@ `twain/inflate.c`) -> Impact: **390.9** | LOC: 648
  * *Intent:* */
- `dissassemble` **(Many-Argument Workhorses)** (@ `tas/tas.c`) -> Impact: **295.9** | LOC: 597
  * *Intent:* //-------------------------------------------------------------------
- `deflate` **(Many-Argument Workhorses)** (@ `twain/deflate.c`) -> Impact: **206.1** | LOC: 312
  * *Intent:* /* ========================================================================= */
- `inflate_table` **(Many-Argument Workhorses)** (@ `twain/inftrees.c`) -> Impact: **140.7** | LOC: 275
  * *Intent:* */
- `_tr_flush_block` **(Many-Argument Workhorses)** (@ `twain/trees.c`) -> Impact: **125.5** | LOC: 318
  * *Intent:* /* =========================================================================== * Determine the best encoding for the current block: dynamic trees, sta...
- `inflate_fast` **(Many-Argument Workhorses)** (@ `twain/inffast.c`) -> Impact: **120.2** | LOC: 257
  * *Intent:* */
- `main` **(Many-Argument Workhorses)** (@ `tas/tas.c`) -> Impact: **95.3** | LOC: 278
  * *Intent:* //-------------------------------------------------------------------
- `deflateInit2_` **(Many-Argument Workhorses)** (@ `twain/deflate.c`) -> Impact: **86.4** | LOC: 108
  * *Intent:* /* ========================================================================= */
- `longest_match` **(Many-Argument Workhorses)** (@ `twain/deflate.c`) -> Impact: **66.0** | LOC: 142
  * *Intent:* /* For 80x86 and 680x0, an optimized version will be provided in match.asm or * match.S. The code will be functionally equivalent. */

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `twain` | 27 | 7074.64 | 32.94% | 22.59% |
| `tas` | 7 | 4102.2 | 20.95% | 29.02% |
| `bootloader01` | 9 | 822.8 | 27.4% | 40.01% |
| `boards/pizero/float02` | 7 | 775.52 | 28.5% | 30.78% |
| `float02` | 7 | 775.16 | 28.54% | 30.85% |
| `boards/piaplus/float02` | 7 | 771.42 | 28.69% | 30.11% |
| `bootloader07` | 11 | 692.58 | 28.77% | 36.17% |
| `spi01` | 8 | 547.38 | 18.79% | 29.95% |
| `boards/pizero/asmdelay` | 5 | 518.06 | 25.3% | 42.05% |
| `boards/pi2/bootloader07` | 5 | 405.84 | 24.85% | 42.11% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `atags/vectors.s` -> **100.0%** Exposure
- `boards/pi1/bootloader07/vectors.s` -> **100.0%** Exposure
- `boards/pi2/bootloader07/vectors.s` -> **100.0%** Exposure
- `boards/pi3/aarch32/bootloader07/vectors.s` -> **100.0%** Exposure
- `boards/pi3/imgtest/bs32.s` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `armjtag/armjtag.c` -> **100.0%** Exposure
- `armjtag/rpi2/armjtag.c` -> **100.0%** Exposure
- `bench02/uart.c` -> **100.0%** Exposure
- `blinker07/blinker07.c` -> **100.0%** Exposure
- `blinker08/blinker08.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `boards/pizero/asmdelay/start.s` -> **16** Orphaned Functions | **0** Duplicates
- `bench02/novectors.s` -> **15** Orphaned Functions | **0** Duplicates
- `boards/pi2/SVC_BOOT/uart01/vectors.s` -> **14** Orphaned Functions | **0** Duplicates
- `boards/pi2/SVC_BOOT/uart02/vectors.s` -> **14** Orphaned Functions | **0** Duplicates
- `boards/pi2/bootloader07/vectors.s` -> **11** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `86` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `133` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `tas/tas.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.492)
- **Top Global Matches:** file_cluster_8: 5.492, file_cluster_6: 14.9, file_cluster_3: 22.063
- **Magnitude:** 4047.12 | **LOC:** 2936 | **CtrlFlow:** 28.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 1.377; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.1%), Guard Balance (formerly Safety Score) (89.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assemble` **(Many-Argument Workhorses)** (Impact: 762.1)
    * *Intent:* //-------------------------------------------------------------------
  * `dissassemble` **(Many-Argument Workhorses)** (Impact: 295.9)
    * *Intent:* //-------------------------------------------------------------------
  * `main` **(Many-Argument Workhorses)** (Impact: 95.3)
    * *Intent:* //-------------------------------------------------------------------
  * `parse_immed` **(Compute Cores)** (Impact: 32.4)
    * *Intent:* //-------------------------------------------------------------------
  * `parse_low_reg` **(Compute Cores)** (Impact: 19.8)
    * *Intent:* //-------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 885 instances
* *State Mutation (weighted view):* 2700
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 718`, Structural Keywords (return/def/void/export) `structural_boundaries: 495`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 930`, Commented-Out Code `dead_code: 95`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 13`, Imports & Includes `import: 3`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.377
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `twain/deflate.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.429)
- **Top Global Matches:** file_cluster_8: 6.429, file_cluster_6: 17.21, file_cluster_3: 19.76
- **Magnitude:** 1933.24 | **LOC:** 1966 | **CtrlFlow:** 30.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 2.104; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deflate` **(Many-Argument Workhorses)** (Impact: 206.1)
    * *Intent:* /* ========================================================================= */
  * `deflateInit2_` **(Many-Argument Workhorses)** (Impact: 86.4)
    * *Intent:* /* ========================================================================= */
  * `longest_match` **(Many-Argument Workhorses)** (Impact: 66.0)
    * *Intent:* /* For 80x86 and 680x0, an optimized version will be provided in match.asm or * match.S. The code wi...
  * `deflate_slow` **(Many-Argument Workhorses)** (Impact: 56.4)
    * *Intent:* /* =========================================================================== * Same as above, but ...
  * `deflate_rle` **(Many-Argument Workhorses)** (Impact: 50.2)
    * *Intent:* /* =========================================================================== * For Z_RLE, simply l...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 310 instances
* *State Mutation (weighted view):* 1009
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 275`, Structural Keywords (return/def/void/export) `structural_boundaries: 107`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 389`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 43`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.104
  * `Betweenness (structural):` 0.000119 | `Closeness (structural):` 0.00344
  * `Imports (Out-Degree: 6):` deflate.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `twain/inflate.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.786)
- **Top Global Matches:** file_cluster_4: 6.786, file_cluster_9: 8.794, file_cluster_15: 10.299
- **Magnitude:** 1647.8 | **LOC:** 1497 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 2.104; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.1%), Guard Balance (formerly Safety Score) (85.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inflate` **(Many-Argument Workhorses)** (Impact: 390.9)
    * *Intent:* */
  * `inflateCopy` **(Compute Cores)** (Impact: 23.1)
  * `inflateInit2_` **(Many-Argument Workhorses)** (Impact: 22.2)
  * `updatewindow` **(Many-Argument Workhorses)** (Impact: 21.5)
    * *Intent:* */
  * `inflateReset2` **(Compute Cores)** (Impact: 20.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 311 instances
* *State Mutation (weighted view):* 992
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 250`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 370`, Commented-Out Code `dead_code: 11`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.104
  * `Betweenness (structural):` 0.00016 | `Closeness (structural):` 0.00344
  * `Imports (Out-Degree: 11):` inffast.h, inffixed.h, inflate.h, inftrees.h, zutil.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `twain/trees.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.245)
- **Top Global Matches:** file_cluster_6: 7.245, file_cluster_4: 7.437, file_cluster_12: 14.715
- **Magnitude:** 1203.2 | **LOC:** 1225 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 1.675; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_tr_flush_block` **(Many-Argument Workhorses)** (Impact: 125.5)
    * *Intent:* /* =========================================================================== * Determine the best ...
  * `send_tree` **(Many-Argument Workhorses)** (Impact: 42.3)
    * *Intent:* /* =========================================================================== * Send a literal or d...
  * `scan_tree` **(Many-Argument Workhorses)** (Impact: 36.0)
    * *Intent:* /* =========================================================================== * Scan a literal or d...
  * `gen_bitlen` **(Many-Argument Workhorses)** (Impact: 29.9)
    * *Intent:* /* =========================================================================== * Compute the optimal...
  * `build_tree` **(Many-Argument Workhorses)** (Impact: 24.9)
    * *Intent:* /* =========================================================================== * Construct one Huffm...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 227 instances
* *State Mutation (weighted view):* 710
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 130`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 256`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 43`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.675
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.00339
  * `Imports (Out-Degree: 2):` deflate.h, stdio.h, trees.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `boards/piaplus/float02/slowfloat.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.444)
- **Top Global Matches:** file_cluster_6: 6.444, file_cluster_4: 8.417, file_cluster_16: 15.442
- **Magnitude:** 526.92 | **LOC:** 665 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.67; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.6%), Guard Balance (formerly Safety Score) (76.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `floatXAdd` **(Many-Argument Workhorses)** (Impact: 52.0)
  * `floatXToFloat32` **(Compute Cores)** (Impact: 45.0)
  * `roundFloatXTo24` **(Stateful Encapsulated Methods)** (Impact: 25.9)
    * *Intent:* //static flag le64( bits64X a, bits64X b ) //{ //return ( a.a0 < b.a0 ) || ( ( a.a0 == b.a0 ) && ( a...
  * `roundFloatXTo53` **(Stateful Encapsulated Methods)** (Impact: 25.9)
  * `floatXToInt32` **(Stateful Encapsulated Methods)** (Impact: 21.6)
    * *Intent:* //ax.isZero = TRUE; //return ax; //} //ax.isZero = FALSE; //ax.sig = shortShift64Left( ax.sig, 23 );...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 90 instances
* *State Mutation (weighted view):* 287
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 107`, Commented-Out Code `dead_code: 16`
* *Architecture:* Public / Exported Surface `api: 22`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.67
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001789
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `boards/pizero/float02/slowfloat.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.444)
- **Top Global Matches:** file_cluster_6: 6.444, file_cluster_4: 8.417, file_cluster_16: 15.442
- **Magnitude:** 526.92 | **LOC:** 665 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.67; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.6%), Guard Balance (formerly Safety Score) (76.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `floatXAdd` **(Many-Argument Workhorses)** (Impact: 52.0)
  * `floatXToFloat32` **(Compute Cores)** (Impact: 45.0)
  * `roundFloatXTo24` **(Stateful Encapsulated Methods)** (Impact: 25.9)
    * *Intent:* //static flag le64( bits64X a, bits64X b ) //{ //return ( a.a0 < b.a0 ) || ( ( a.a0 == b.a0 ) && ( a...
  * `roundFloatXTo53` **(Stateful Encapsulated Methods)** (Impact: 25.9)
  * `floatXToInt32` **(Stateful Encapsulated Methods)** (Impact: 21.6)
    * *Intent:* //ax.isZero = TRUE; //return ax; //} //ax.isZero = FALSE; //ax.sig = shortShift64Left( ax.sig, 23 );...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 90 instances
* *State Mutation (weighted view):* 287
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 107`, Commented-Out Code `dead_code: 16`
* *Architecture:* Public / Exported Surface `api: 22`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.67
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001789
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `float02/slowfloat.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.444)
- **Top Global Matches:** file_cluster_6: 6.444, file_cluster_4: 8.417, file_cluster_16: 15.442
- **Magnitude:** 526.92 | **LOC:** 665 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.67; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.6%), Guard Balance (formerly Safety Score) (76.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `floatXAdd` **(Many-Argument Workhorses)** (Impact: 52.0)
  * `floatXToFloat32` **(Compute Cores)** (Impact: 45.0)
  * `roundFloatXTo24` **(Stateful Encapsulated Methods)** (Impact: 25.9)
    * *Intent:* //static flag le64( bits64X a, bits64X b ) //{ //return ( a.a0 < b.a0 ) || ( ( a.a0 == b.a0 ) && ( a...
  * `roundFloatXTo53` **(Stateful Encapsulated Methods)** (Impact: 25.9)
  * `floatXToInt32` **(Stateful Encapsulated Methods)** (Impact: 21.6)
    * *Intent:* //ax.isZero = TRUE; //return ax; //} //ax.isZero = FALSE; //ax.sig = shortShift64Left( ax.sig, 23 );...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 90 instances
* *State Mutation (weighted view):* 287
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 107`, Commented-Out Code `dead_code: 16`
* *Architecture:* Public / Exported Surface `api: 22`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.67
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001789
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `twain/inftrees.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.197)
- **Top Global Matches:** file_cluster_1: 5.197, file_cluster_3: 48.169, file_cluster_8: 70.014
- **Magnitude:** 388.22 | **LOC:** 307 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.54; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inflate_table` **(Many-Argument Workhorses)** (Impact: 140.7)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 79 instances
* *State Mutation (weighted view):* 243
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 85`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.54
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00339
  * `Imports (Out-Degree: 2):` inftrees.h, zutil.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `twain/crc32.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.15)
- **Top Global Matches:** file_cluster_15: 7.15, file_cluster_9: 7.594, file_cluster_16: 8.427
- **Magnitude:** 384.3 | **LOC:** 426 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 1.838; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `crc32` **(Many-Argument Workhorses)** (Impact: 21.6)
    * *Intent:* /* ========================================================================= */
  * `crc32_combine_` **(Many-Argument Workhorses)** (Impact: 18.7)
    * *Intent:* /* ========================================================================= */
  * `crc32_big` **(Many-Argument Workhorses)** (Impact: 17.7)
    * *Intent:* /* ========================================================================= */
  * `crc32_little` **(Many-Argument Workhorses)** (Impact: 17.6)
    * *Intent:* /* ========================================================================= */
  * `make_crc_table` **(I/O & Config Routines)** (Impact: 15.8)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 82 instances
* *State Mutation (weighted view):* 246
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 82`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 15`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.838
  * `Betweenness (structural):` 2.1e-05 | `Closeness (structural):` 0.004954
  * `Imports (Out-Degree: 2):` crc32.h, stdio.h, zutil.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `twain/inffast.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 4.735)
- **Top Global Matches:** file_cluster_1: 4.735, file_cluster_3: 48.135, file_cluster_8: 69.996
- **Magnitude:** 380.32 | **LOC:** 340 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 1.54; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inflate_fast` **(Many-Argument Workhorses)** (Impact: 120.2)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 78 instances
* *State Mutation (weighted view):* 254
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 98`, Commented-Out Code `dead_code: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.54
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00339
  * `Imports (Out-Degree: 4):` inffast.h, inflate.h, inftrees.h, zutil.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `bootloader01/prograspi.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.137)
- **Top Global Matches:** file_cluster_8: 9.137, file_cluster_6: 11.522, file_cluster_4: 19.502
- **Magnitude:** 376.96 | **LOC:** 331 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.377; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.1%), Test Surface (formerly Verification) (80.0%), Dead Code Surface (formerly Dead Code) (79.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readhex` **(Compute Cores)** (Impact: 36.5)
    * *Intent:* //-----------------------------------------------------------------------------
  * `main` **(Many-Argument Workhorses)** (Impact: 15.5)
    * *Intent:* //-----------------------------------------------------------------------------
  * `raspload` **(Many-Argument Workhorses)** (Impact: 13.4)
    * *Intent:* //-----------------------------------------------------------------------------
  * `check_packet` **(Compute Cores)** (Impact: 8.9)
    * *Intent:* //-----------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 92 instances
* *State Mutation (weighted view):* 294
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 110`, Commented-Out Code `dead_code: 16`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.377
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ser.h, stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `gps_clock/notmain.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.01)
- **Top Global Matches:** file_cluster_4: 7.01, file_cluster_15: 10.388, file_cluster_11: 11.372
- **Magnitude:** 353.88 | **LOC:** 494 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.377; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Dead Code Surface (formerly Dead Code) (98.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_nmea` **(I/O & Config Routines)** (Impact: 42.4)
    * *Intent:* //------------------------------------------------------------------------
  * `show_time` **(I/O & Config Routines)** (Impact: 12.9)
    * *Intent:* //rc=0; //for(ra=0;ra<11;ra++) //{ //if(s[ra]==0) break; //for(rb=0;rb<8;rb++) //{ //rd=s[ra]; //spi...
  * `hexstrings` **(Compute Cores)** (Impact: 7.9)
    * *Intent:* //------------------------------------------------------------------------
  * `spi_one_byte` **(Compute Cores)** (Impact: 7.7)
    * *Intent:* //------------------------------------------------------------------------
  * `notmain` **(I/O & Config Routines)** (Impact: 6.9)
    * *Intent:* //------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 70 instances
* *State Mutation (weighted view):* 234
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 94`, Commented-Out Code `dead_code: 39`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.377
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` fontdata.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `spi03/spi03.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.017)
- **Top Global Matches:** file_cluster_4: 7.017, file_cluster_6: 10.431, file_cluster_15: 11.431
- **Magnitude:** 352.12 | **LOC:** 394 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.377; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.1%), Guard Balance (formerly Safety Score) (82.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `notmain` **(I/O & Config Routines)** (Impact: 46.0)
    * *Intent:* //------------------------------------------------------------------------
  * `show_string` **(Compute Cores)** (Impact: 9.8)
    * *Intent:* //------------------------------------------------------------------------
  * `hexstrings` **(Compute Cores)** (Impact: 7.9)
    * *Intent:* //------------------------------------------------------------------------
  * `spi_one_byte` **(Compute Cores)** (Impact: 7.7)
    * *Intent:* //------------------------------------------------------------------------
  * `uart_putc` **(Compute Cores)** (Impact: 4.6)
    * *Intent:* //------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 76 instances
* *State Mutation (weighted view):* 245
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 93`, Commented-Out Code `dead_code: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.377
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` fontdata.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `boards/pizero/asmdelay/asmdelay.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.746)
- **Top Global Matches:** file_cluster_3: 6.746, file_cluster_8: 20.527, file_cluster_6: 33.37
- **Magnitude:** 344.74 | **LOC:** 290 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_it` **(Compute Cores)** (Impact: 51.7)
  * `notmain` **(I/O & Config Routines)** (Impact: 8.3)
    * *Intent:* //-------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 87 instances
* *State Mutation (weighted view):* 264
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 90`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 16`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.377
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `spi01/spi01.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.831)
- **Top Global Matches:** file_cluster_15: 5.831, file_cluster_16: 7.686, file_cluster_2: 7.811
- **Magnitude:** 310.54 | **LOC:** 338 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.377; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pdi_command` **(Compute Cores)** (Impact: 19.8)
    * *Intent:* //------------------------------------------------------------------------
  * `prog_avr` **(I/O & Config Routines)** (Impact: 17.8)
    * *Intent:* //------------------------------------------------------------------------
  * `hexstrings` **(Compute Cores)** (Impact: 7.9)
    * *Intent:* //------------------------------------------------------------------------
  * `uart_putc` **(Compute Cores)** (Impact: 4.6)
    * *Intent:* //------------------------------------------------------------------------
  * `uart_init` **(I/O & Config Routines)** (Impact: 4.5)
    * *Intent:* //GPIO14 TXD0 and TXD1 //GPIO15 RXD0 and RXD1 //alt function 5 for uart1 //alt function 0 for uart0 ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 71 instances
* *State Mutation (weighted view):* 232
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 90`, Commented-Out Code `dead_code: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.377
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` blinker.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `boards/piaplus/swd/swd.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.819)
- **Top Global Matches:** file_cluster_4: 5.819, file_cluster_16: 9.682, file_cluster_15: 10.804
- **Magnitude:** 277.44 | **LOC:** 396 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `swd_write` **(Many-Argument Workhorses)** (Impact: 25.9)
    * *Intent:* //-------------------------------------------------------------------
  * `notmain` **(Compute Cores)** (Impact: 25.9)
    * *Intent:* //address bank //0x00 0x00 CSW Control/Status Word Register //0x04 0x00 TAR Transfer Address Registe...
  * `swd_read` **(Many-Argument Workhorses)** (Impact: 24.2)
    * *Intent:* //-------------------------------------------------------------------
  * `swd_delay` **(Encapsulated Accessors)** (Impact: 3.5)
    * *Intent:* //625 ticks of a 250Mhz clock is the minimum count for 400khz basically. //2.5us * 250mhz = 625 does...
  * `sda_read` **(Encapsulated Accessors)** (Impact: 1.4)
    * *Intent:* //-------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 160
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 60`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 22`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.377
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bootloader01/bootloader01.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.93)
- **Top Global Matches:** file_cluster_15: 5.93, file_cluster_11: 7.145, file_cluster_16: 7.885
- **Magnitude:** 270.82 | **LOC:** 271 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.5%), Complexity Load (formerly Cognitive Load) (63.6%), Debt Markers (formerly Tech Debt) (11.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `notmain` **(I/O & Config Routines)** (Impact: 17.0)
    * *Intent:* //------------------------------------------------------------------------
  * `recv_packet` **(I/O & Config Routines)** (Impact: 9.8)
    * *Intent:* //------------------------------------------------------------------------
  * `hexstrings` **(Compute Cores)** (Impact: 7.9)
    * *Intent:* //------------------------------------------------------------------------
  * `send_result` **(Compute Cores)** (Impact: 5.4)
    * *Intent:* //------------------------------------------------------------------------
  * `uart_send` **(Compute Cores)** (Impact: 4.6)
    * *Intent:* //------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 205
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 85`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 12`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.377
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `boards/pi2/bootloader07/bootloader07.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.958)
- **Top Global Matches:** file_cluster_1: 5.958, file_cluster_3: 48.274, file_cluster_8: 70.087
- **Magnitude:** 261.8 | **LOC:** 245 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `notmain` **(I/O & Config Routines)** (Impact: 53.6)
    * *Intent:* //------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 59 instances
* *State Mutation (weighted view):* 181
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 63`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 23`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.377
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `boards/pi3/aarch32/bootloader07/bootloader07.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.958)
- **Top Global Matches:** file_cluster_1: 5.958, file_cluster_3: 48.274, file_cluster_8: 70.087
- **Magnitude:** 261.8 | **LOC:** 245 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `notmain` **(I/O & Config Routines)** (Impact: 53.6)
    * *Intent:* //------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 59 instances
* *State Mutation (weighted view):* 181
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 63`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 23`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.377
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `spi02/spi02.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.425)
- **Top Global Matches:** file_cluster_15: 5.425, file_cluster_11: 7.031, file_cluster_17: 7.723
- **Magnitude:** 243.06 | **LOC:** 356 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.377; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.5%), Complexity Load (formerly Cognitive Load) (60.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `notmain` **(I/O & Config Routines)** (Impact: 9.9)
    * *Intent:* //------------------------------------------------------------------------
  * `show_text_hex` **(Compute Cores)** (Impact: 9.5)
    * *Intent:* //------------------------------------------------------------------------
  * `hexstrings` **(Compute Cores)** (Impact: 7.9)
    * *Intent:* //------------------------------------------------------------------------
  * `spi_one_byte` **(Compute Cores)** (Impact: 7.7)
    * *Intent:* //------------------------------------------------------------------------
  * `show_text` **(Type Conversions)** (Impact: 5.8)
    * *Intent:* //------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 64`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.377
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` fontdata.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `boards/piaplus/bootloader07/bootloader07.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.931)
- **Top Global Matches:** file_cluster_1: 5.931, file_cluster_3: 48.272, file_cluster_8: 70.085
- **Magnitude:** 238.08 | **LOC:** 233 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `notmain` **(I/O & Config Routines)** (Impact: 52.1)
    * *Intent:* //------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 55`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 21`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.377
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `boards/pizero/bootloader07/bootloader07.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.931)
- **Top Global Matches:** file_cluster_1: 5.931, file_cluster_3: 48.272, file_cluster_8: 70.085
- **Magnitude:** 238.08 | **LOC:** 233 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `notmain` **(I/O & Config Routines)** (Impact: 52.1)
    * *Intent:* //------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 55`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 21`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.377
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `boards/pi1/bootloader07/bootloader07.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.921)
- **Top Global Matches:** file_cluster_1: 5.921, file_cluster_3: 48.271, file_cluster_8: 70.085
- **Magnitude:** 236.94 | **LOC:** 230 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `notmain` **(I/O & Config Routines)** (Impact: 52.0)
    * *Intent:* //------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 55`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 20`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.377
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bootloader07/bootloader07.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.921)
- **Top Global Matches:** file_cluster_1: 5.921, file_cluster_3: 48.271, file_cluster_8: 70.085
- **Magnitude:** 236.94 | **LOC:** 230 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `notmain` **(I/O & Config Routines)** (Impact: 52.0)
    * *Intent:* //------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 55`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 20`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.377
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `boards/pi3/aarch64/bootloader07/bootloader07.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.902)
- **Top Global Matches:** file_cluster_1: 5.902, file_cluster_3: 48.269, file_cluster_8: 70.084
- **Magnitude:** 234.9 | **LOC:** 227 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `notmain` **(I/O & Config Routines)** (Impact: 52.0)
    * *Intent:* //------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 55`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 18`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.377
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `boards/pi3/imgtest/bs32.s` (ASSEMBLY) | Magnitude: 25.44 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 15), Function Declarations (func_start: 9)
- `atags/vectors.s` (ASSEMBLY) | Magnitude: 25.32 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 14), Function Declarations (func_start: 9)
- `bootloader04/vectors.s` (ASSEMBLY) | Magnitude: 25.32 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 14), Function Declarations (func_start: 9)
- `boards/pi2/SVC/blinker05/vectors.s` (ASSEMBLY) | Magnitude: 34.04 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 96), Space Indentation (indent_spaces: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Function Declarations (func_start: 10)
- `twain/vectors.s` (ASSEMBLY) | Magnitude: 24.48 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 38), Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Function Declarations (func_start: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `boards/piaplus/mmu/novectors.s` (ASSEMBLY) | Magnitude: 47.32 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 107), Space Indentation (indent_spaces: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Function Declarations (func_start: 18)
- `boards/pizero/mmu/novectors.s` (ASSEMBLY) | Magnitude: 47.32 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 107), Space Indentation (indent_spaces: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Function Declarations (func_start: 18)
- `mmu/novectors.s` (ASSEMBLY) | Magnitude: 47.32 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 107), Space Indentation (indent_spaces: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Function Declarations (func_start: 18)
- `boards/pi3/aarch64/uart02/uart02.c` (C) | Magnitude: 89.94 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Calls & Signatures With Arguments (args: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Preprocessor Directives & Macros (macros: 17)
- `boards/pi3/aarch32/SVC/uart05/start.s` (ASSEMBLY) | Magnitude: 41.04 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 73), Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Function Declarations (func_start: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `boards/pi2/HYP/blinker01/blinker01.c` (C) | Magnitude: 37.88 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Calls & Signatures With Arguments (args: 12), Bitwise Operations (bitwise_ops: 12), State Mutation (state_mutation: 10)
- `boards/piaplus/blinker01/blinker01.c` (C) | Magnitude: 37.88 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Calls & Signatures With Arguments (args: 12), Bitwise Operations (bitwise_ops: 12), State Mutation (state_mutation: 10)
- `blinker01/blinker01.c` (C) | Magnitude: 30.34 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Calls & Signatures With Arguments (args: 8), State Mutation (state_mutation: 7), Bitwise Operations (bitwise_ops: 6)
- `boards/pi1/blinker01/blinker01.c` (C) | Magnitude: 30.34 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Calls & Signatures With Arguments (args: 8), State Mutation (state_mutation: 7), Bitwise Operations (bitwise_ops: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `bootloader01/ser.h` (C) | Magnitude: 22.16 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 8), Public / Exported Surface (api: 8), Pointers & Addressing (pointers: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `twain/adler32.c` (C) | Magnitude: 164.24 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), State Mutation (state_mutation: 47), Bitwise Operations (bitwise_ops: 32), Branches & Conditionals (branch: 18)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `twain/twain.c` -> **Severity: 0.02** (Bridge: 0.0002 * Flux: 100.0%)
- `twain/inflate.c` -> **Severity: 0.016** (Bridge: 0.0002 * Flux: 100.0%)
- `twain/deflate.c` -> **Severity: 0.012** (Bridge: 0.0001 * Flux: 100.0%)
- `twain/uncompr.c` -> **Severity: 0.011** (Bridge: 0.0001 * Flux: 100.0%)
- `twain/compress.c` -> **Severity: 0.006** (Bridge: 0.0001 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `twain/zlib.h` -> **Severity: 0.746** (Embedded: 0.0146 * Error Risk: 51.0451%)
- `twain/twain.c` -> **Severity: 0.457** (Embedded: 0.0064 * Error Risk: 71.5669%)
- `twain/crc32.c` -> **Severity: 0.413** (Embedded: 0.005 * Error Risk: 83.3843%)
- `twain/adler32.c` -> **Severity: 0.394** (Embedded: 0.005 * Error Risk: 79.6256%)
- `twain/zutil.c` -> **Severity: 0.337** (Embedded: 0.005 * Error Risk: 67.8736%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `blinker06/vectors.s` -> **Severity: 421.6** (Blast Radius: 4.216 * Doc Risk: 100.0%)
- `boards/pi1/blinker06/vectors.s` -> **Severity: 421.6** (Blast Radius: 4.216 * Doc Risk: 100.0%)
- `boards/pi2/HYP/blinker06/vectors.s` -> **Severity: 421.6** (Blast Radius: 4.216 * Doc Risk: 100.0%)
- `boards/piaplus/blinker06/vectors.s` -> **Severity: 421.6** (Blast Radius: 4.216 * Doc Risk: 100.0%)
- `boards/pizero/blinker06/vectors.s` -> **Severity: 421.6** (Blast Radius: 4.216 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 143 literal sites + 1740 sites through wrappers = 1883
- **`panics_and_aborts`:** 3 literal sites + 1 sites through wrappers = 4

- `PUT32` (function, debug_prints, primitive): 1739 call sites in 138 files -- `bootloader07/ihex.c`
- `z_error` (function, debug_prints, primitive): 1 call sites in 1 files -- `twain/zutil.c`
- `z_error` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `twain/zutil.c`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2049 call pairs -- scoped 32.4%, unique 48.8%, ambiguous 5.1%, external 13.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 2048 | 32.4% | 48.8% | 5.1% | 13.7% |
| assembly | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 395 source files by call graph, 37 headers by include count, 125 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `twain/twain.c` | 3 | 12 | 16 |
| `twain/adler32.c` | 2 | 6 | 5 |
| `twain/crc32.c` | 2 | 4 | 14 |
| `twain/zutil.c` | 2 | 11 | 14 |
| `boards/cpuid/vectors.s` | 1 (+21 possible) | 1 | 0 |

| Header | Files that include it |
|---|---|
| `twain/zutil.h` | 7 |
| `twain/zlib.h` | 5 |
| `twain/inftrees.h` | 3 |
| `bootloader07/BCM2835.h` | 2 |
| `bootloader07/BCM2836.h` | 2 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| zlib | 5 | 7 | 2 |
| openssl | 1 | 1 | 1 |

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
