# ARCHITECTURAL_BRIEF: x86-bare-metal-examples
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/cirosantilli/x86-bare-metal-examples.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 99 analyzed artifact(s), 2414 LOC.
- **Load-bearing artifact:** `c_hello_world/main.c` -- 2 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `multiboot/osdev/kernel.c` -- pulls in 3 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `multiboot/osdev/kernel.c` at magnitude 75.76 (structural weight, not risk).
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
| Total Artifacts | 116 |
| Analyzed Artifacts (Scanned) | 99 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 17 |
| Total LOC | 2414 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 85.3% |
| Dominant Lang | ASSEMBLY |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4444 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.0 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| ASSEMBLY | 67 | 1465 | 67.7% |
| MARKDOWN | 12 | 0 | 12.1% |
| MAKEFILE | 9 | 217 | 9.1% |
| SHELL | 6 | 55 | 6.1% |
| C | 5 | 677 | 5.1% |

## 4.1 SOURCE ENCODINGS
All 99 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 29%, Parameter Forwarders Files 16%, Large Core Modules 12%, Declarative / Non-Code 10%, Interface Declarations Files 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 87 | 87.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 12 | 12.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 17*

**Composition by Extension & Reason:**
- `.ld`: 4x Excluded (Unsupported Extension: '.ld')
- `.cfg`: 4x Excluded (Unsupported Extension: '.cfg')
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.adoc`: 1x Excluded (Lexical Monotony: High structural repetition detected in 2455 LOC)
- `.gdb`: 1x Excluded (Unsupported Extension: '.gdb')
- `.sym`: 1x Excluded (Unsupported Extension: '.sym')
- `.bld`: 1x Excluded (Unsupported Extension: '.bld')
- `.jpg`: 1x Excluded (Explicitly Denied Extension: '.jpg')
- `.fd`: 1x Excluded (Unsupported Extension: '.fd')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 57.9 | 4.5 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.7 | 36.4 | 55.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 42.5 | 37.8 | 37.8 |
| Test Surface (formerly Testing Exposure) | 2.3 | 2.6 | 2.4 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 9.9 | 1.3 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 26.4 | 0.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 11.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 79.3 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 15 | 3 | 0 | `intel-protected/startup.asm` |
| cleanup | 13 | 10 | 0 | `Makefile` |
| guards | 49 | 22 | 1 | `intel-protected/startup.asm` |
| danger | 107 | 49 | 3 | `configure` |
| concurrency | 44 | 43 | 1 | `smp.S` |
| connectivity | 57 | 18 | 3 | `multiboot/osdev/kernel.c` |
| io | 16 | 6 | 0 | `Makefile` |
| crypto | 0 | 0 | 0 | - |
| ipc | 2 | 2 | 0 | `grub/linux/Makefile` |
| time | 0 | 0 | 0 | - |
| serialization | 1 | 1 | 0 | `grub/linux/Makefile` |
| regex | 2 | 2 | 0 | `Makefile` |
| events | 21 | 19 | 1 | `nasm/bios_disk_load.asm` |
| tests | 2 | 2 | 0 | `nasm/run` |
| docs | 0 | 0 | 0 | - |
| debt | 35 | 17 | 2 | `common.h` |
| mutation | 139 | 20 | 2 | `multiboot/osdev/kernel.c` |
| dead_code | 88 | 59 | 2 | `multiboot/hello-world/entry.asm` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `Makefile` (Hits: 4)
- `nasm/Makefile` (Hits: 4)
- `grub/linux/Makefile` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **main.c** (`c_hello_world/main.c`) — 2 inbound connections
2. **kernel.c** (`multiboot/osdev/kernel.c`) — 1 inbound connections
3. **LICENSE.adoc** (`LICENSE.adoc`) — 0 inbound connections
4. **README.adoc** (`c_hello_world/README.adoc`) — 0 inbound connections
5. **README.adoc** (`grub/README.adoc`) — 0 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **kernel.c** (`multiboot/osdev/kernel.c`) — 3 outbound dependencies
2. **main.c** (`uefi/main.c`) — 2 outbound dependencies
3. **main.c** (`multiboot/hello-world/main.c`) — 1 outbound dependencies
4. **LICENSE.adoc** (`LICENSE.adoc`) — 0 outbound dependencies
5. **README.adoc** (`c_hello_world/README.adoc`) — 0 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `loop` **(Compute Cores)** (@ `ps2_keyboard.S`) -> Impact: **9.1** | LOC: 9
- `BEGIN` **(Many-Argument Workhorses)** (@ `serial.S`) -> Impact: **8.8** | LOC: 56
  * *Intent:* /* https://github.com/cirosantilli/x86-bare-metal-examples#serial-uart */ #include "common.h" #define PORT 0x3f8
- `update_in_progress` **(Compute Cores)** (@ `rtc.S`) -> Impact: **8.0** | LOC: 56
- `.loop` **(Compute Cores)** (@ `no_bios_hello_world.S`) -> Impact: **7.6** | LOC: 14
  * *Intent:* /* write a string on the screen */
- `.loop` **(Compute Cores)** (@ `nasm/protected_mode_so.asm`) -> Impact: **7.4** | LOC: 10
- `do_e820` **(Parameter Forwarders)** (@ `bios_detect_memory.S`) -> Impact: **6.8** | LOC: 15
  * *Intent:* /* This was copy pasted from: * http://wiki.osdev.org/Detecting_Memory_%28x86%29#Getting_an_E820_Memory_Map * * use the INT 0x15, eax= 0xE820 BIOS fun...
- `one_sec` **(Parameter Forwarders)** (@ `bios_sleep.S`) -> Impact: **6.5** | LOC: 10
- `loop` **(Compute Cores)** (@ `bios_serial.S`) -> Impact: **6.1** | LOC: 8
- `loop` **(Compute Cores)** (@ `bios_hello_world.S`) -> Impact: **6.0** | LOC: 6
- `.loop` **(Compute Cores)** (@ `nasm/bios_hello_world.asm`) -> Impact: **6.0** | LOC: 6

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Parameter Forwarders**: thin, many-argument glue that forwards to other code

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `__monolith__` | 61 | 502.1 | 2.93% | 45.67% |
| `nasm` | 8 | 102.82 | 8.49% | 48.31% |
| `multiboot/osdev` | 4 | 88.14 | 14.19% | 25.9% |
| `multiboot/hello-world` | 4 | 58.3 | 14.48% | 24.27% |
| `intel-protected` | 4 | 49.76 | 0.0% | 12.03% |
| `c_hello_world` | 5 | 18.64 | 2.65% | 15.1% |
| `uefi` | 3 | 17.44 | 2.68% | 39.84% |
| `no-linker-script` | 3 | 17.1 | 1.98% | 27.25% |
| `grub/chainloader` | 2 | 8.48 | 1.79% | 0.0% |
| `grub/linux` | 2 | 7.86 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pc_speaker.S` -> **99.9983%** Exposure
- `smp.S` -> **99.9983%** Exposure
- `pit_once.S` -> **99.3307%** Exposure
- `Makefile` -> **98.3356%** Exposure
- `nasm/Makefile` -> **98.3356%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `multiboot/hello-world/main.c` -> **99.9999%** Exposure
- `multiboot/osdev/kernel.c` -> **99.9999%** Exposure
- `configure` -> **99.9254%** Exposure
- `nasm/run` -> **99.9254%** Exposure
- `run` -> **99.9254%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `multiboot/hello-world/entry.asm` -> **3** Orphaned Functions | **0** Duplicates
- `smp.S` -> **3** Orphaned Functions | **0** Duplicates
- `test_pit_sleep_protected.S` -> **3** Orphaned Functions | **0** Duplicates
- `test_pit_sleep_ticks.S` -> **3** Orphaned Functions | **0** Duplicates
- `Makefile` -> **2** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `3` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `6` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `multiboot/osdev/kernel.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.489)
- **Top Global Matches:** file_cluster_15: 5.489, file_cluster_17: 7.326, file_cluster_16: 7.683
- **Magnitude:** 75.76 | **LOC:** 114 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 18.218; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (85.3%), Guard Balance (formerly Safety Score) (67.3%), Complexity Load (formerly Cognitive Load) (56.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `terminal_putchar` **(Compute Cores)** (Impact: 4.7)
  * `terminal_initialize` **(Type Conversions)** (Impact: 3.6)
  * `strlen` **(Parameter Forwarders)** (Impact: 3.1)
  * `terminal_writestring` **(Parameter Forwarders)** (Impact: 3.1)
  * `terminal_putentryat` **(Parameter Forwarders)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 15`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.218
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.010204
  * `Imports (Out-Degree: 0):` stdbool.h, stddef.h, stdint.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `intel-protected/startup.asm` (ASSEMBLY | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.388)
- **Top Global Matches:** file_cluster_15: 6.388, file_cluster_11: 6.847, file_cluster_2: 8.211
- **Magnitude:** 45.76 | **LOC:** 394 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.5%), Debt Markers (formerly Tech Debt) (10.4%), Connectivity (formerly Api Exposure) (4.6%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ADD` **(Many-Argument Workhorses)** (Impact: 5.5)
  * `CLEAR_LABEL` **(Many-Argument Workhorses)** (Impact: 5.2)
  * `GS` **(Type Conversions)** (Impact: 4.5)
  * `STARTUP` **(I/O & Config Routines)** (Impact: 2.7)
  * `MOV` **(Parameter Forwarders)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 3`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `multiboot/hello-world/main.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.213)
- **Top Global Matches:** file_cluster_15: 5.213, file_cluster_16: 7.77, file_cluster_11: 7.824
- **Magnitude:** 39.76 | **LOC:** 37 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 9.847; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.6%), Complexity Load (formerly Cognitive Load) (57.9%), Connectivity (formerly Api Exposure) (9.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `puts` **(Parameter Forwarders)** (Impact: 5.1)
  * `clear` **(Compute Cores)** (Impact: 4.5)
  * `putc` **(Parameter Forwarders)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` stdint.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `common.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.676)
- **Top Global Matches:** file_cluster_2: 2.676, file_cluster_17: 4.432, file_cluster_15: 6.429
- **Magnitude:** 28.8 | **LOC:** 817 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Debt Markers (formerly Tech Debt) (12.5%), Mutation Surface (formerly State Flux) (10.2%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Calls & Signatures With Arguments `args: 2`
* *Risk/State:* State Mutation `state_mutation: 3`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bios_detect_memory.S` (ASSEMBLY | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.48)
- **Top Global Matches:** file_cluster_11: 5.48, file_cluster_15: 5.716, file_cluster_2: 7.403
- **Magnitude:** 28.24 | **LOC:** 75 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.2%), Debt Markers (formerly Tech Debt) (32.2%), Complexity Load (formerly Cognitive Load) (7.1%), Test Surface (formerly Verification) (2.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_e820` **(Parameter Forwarders)** (Impact: 6.8)
    * *Intent:* /* This was copy pasted from: * http://wiki.osdev.org/Detecting_Memory_%28x86%29#Getting_an_E820_Mem...
  * `do_e820.jmpin` **(State Mutators)** (Impact: 5.5)
  * `do_e820.notext` **(Parameter Forwarders)** (Impact: 3.8)
  * `BEGIN` **(Parameter Forwarders)** (Impact: 3.1)
    * *Intent:* /* https://github.com/cirosantilli/x86-bare-metal-examples#bios-detect-memory */ #include "common.h"
  * `do_e820.e820lp` **(Parameter Forwarders)** (Impact: 2.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 9`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `nasm/run` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.06)
- **Top Global Matches:** file_cluster_2: 5.06, file_cluster_17: 5.871, file_cluster_13: 6.065
- **Magnitude:** 20.44 | **LOC:** 14 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (56.4%), Complexity Load (formerly Cognitive Load) (30.2%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 4`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `run` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.06)
- **Top Global Matches:** file_cluster_2: 5.06, file_cluster_17: 5.871, file_cluster_13: 6.065
- **Magnitude:** 20.44 | **LOC:** 14 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (56.4%), Complexity Load (formerly Cognitive Load) (30.2%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 4`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `nasm/protected_mode_thiscouldbebetter.asm` (ASSEMBLY | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.476)
- **Top Global Matches:** file_cluster_12: 6.476, file_cluster_11: 7.754, file_cluster_15: 7.881
- **Magnitude:** 17.42 | **LOC:** 116 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (86.8%), Debt Markers (formerly Tech Debt) (74.5%), Guard Balance (formerly Safety Score) (55.9%), Complexity Load (formerly Cognitive Load) (15.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `for_each_char` **(Parameter Forwarders)** (Impact: 3.3)
  * `stage2` **(Parameter Forwarders)** (Impact: 3.2)
  * `gdt` **(I/O & Config Routines)** (Impact: 1.5)
  * `loop_forever` **(Interface Declarations)** (Impact: 1.2)
  * `end_for_each_char` **(State Mutators)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `configure` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 4.372)
- **Top Global Matches:** file_cluster_7: 4.372, file_cluster_14: 8.451, file_cluster_12: 8.53
- **Magnitude:** 17.32 | **LOC:** 30 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (80.7%), Complexity Load (formerly Cognitive Load) (28.5%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 4`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `nasm/protected_mode_so.asm` (ASSEMBLY | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.563)
- **Top Global Matches:** file_cluster_12: 6.563, file_cluster_15: 6.999, file_cluster_11: 7.595
- **Magnitude:** 16.72 | **LOC:** 94 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (94.2%), Guard Balance (formerly Safety Score) (51.6%), Complexity Load (formerly Cognitive Load) (5.9%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `.loop` **(Compute Cores)** (Impact: 7.4)
  * `b32` **(Parameter Forwarders)** (Impact: 2.2)
  * `print32` **(Parameter Forwarders)** (Impact: 1.6)
  * `gdt_start` **(I/O & Config Routines)** (Impact: 1.5)
  * `gdt_end` **(I/O & Config Routines)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* None
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.946)
- **Top Global Matches:** file_cluster_2: 6.946, file_cluster_15: 7.663, file_cluster_13: 7.816
- **Magnitude:** 16.54 | **LOC:** 83 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.3%), Concurrency Surface (formerly Concurrency) (26.4%), Connectivity (formerly Api Exposure) (7.3%), Complexity Load (formerly Cognitive Load) (5.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bochs` **(I/O & Config Routines)** (Impact: 4.4)
  * `all` **(I/O & Config Routines)** (Impact: 1.5)
  * `doc` **(I/O & Config Routines)** (Impact: 1.2)
  * `clean` **(State Mutators)** (Impact: 1.1)
  * `run` **(State Mutators)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Function Declarations `func_start: 6`
* *Risk/State:* TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `nasm/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.946)
- **Top Global Matches:** file_cluster_2: 6.946, file_cluster_15: 7.663, file_cluster_13: 7.816
- **Magnitude:** 16.54 | **LOC:** 83 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.3%), Concurrency Surface (formerly Concurrency) (26.4%), Connectivity (formerly Api Exposure) (7.3%), Complexity Load (formerly Cognitive Load) (5.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bochs` **(I/O & Config Routines)** (Impact: 4.4)
  * `all` **(I/O & Config Routines)** (Impact: 1.5)
  * `doc` **(I/O & Config Routines)** (Impact: 1.2)
  * `clean` **(State Mutators)** (Impact: 1.1)
  * `run` **(State Mutators)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Function Declarations `func_start: 6`
* *Risk/State:* TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `apm_shutdown.S` (ASSEMBLY | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.349)
- **Top Global Matches:** file_cluster_2: 4.349, file_cluster_17: 4.946, file_cluster_13: 5.6
- **Magnitude:** 15.24 | **LOC:** 22 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 10`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bios_scroll.S` (ASSEMBLY | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.316)
- **Top Global Matches:** file_cluster_2: 6.316, file_cluster_17: 6.847, file_cluster_13: 7.446
- **Magnitude:** 15.24 | **LOC:** 31 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.7%), Debt Markers (formerly Tech Debt) (37.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bios_clear_screen.S` (ASSEMBLY | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.968)
- **Top Global Matches:** file_cluster_2: 5.968, file_cluster_17: 6.608, file_cluster_13: 7.141
- **Magnitude:** 15.2 | **LOC:** 33 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.7%), Debt Markers (formerly Tech Debt) (18.2%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bios_cursor_position.S` (ASSEMBLY | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.811)
- **Top Global Matches:** file_cluster_2: 5.811, file_cluster_17: 6.528, file_cluster_13: 7.095
- **Magnitude:** 15.2 | **LOC:** 23 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.7%), Debt Markers (formerly Tech Debt) (18.2%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bios_color.S` (ASSEMBLY | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.595)
- **Top Global Matches:** file_cluster_2: 5.595, file_cluster_17: 6.288, file_cluster_13: 6.831
- **Magnitude:** 14.68 | **LOC:** 25 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.7%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bios_pixel.S` (ASSEMBLY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.244)
- **Top Global Matches:** file_cluster_15: 6.244, file_cluster_11: 7.55, file_cluster_2: 7.842
- **Magnitude:** 14.52 | **LOC:** 30 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.7%), Debt Markers (formerly Tech Debt) (81.8%), Guard Balance (formerly Safety Score) (59.9%), Complexity Load (formerly Cognitive Load) (12.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start` **(Parameter Forwarders)** (Impact: 5.5)
  * `BEGIN` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* /* https://github.com/cirosantilli/x86-bare-metal-examples#bios-draw-pixel */ #include "common.h"
  * `end` **(State Mutators)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bios_pixel_line.S` (ASSEMBLY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.254)
- **Top Global Matches:** file_cluster_15: 6.254, file_cluster_11: 7.576, file_cluster_2: 7.868
- **Magnitude:** 14.52 | **LOC:** 20 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.7%), Debt Markers (formerly Tech Debt) (81.8%), Guard Balance (formerly Safety Score) (59.9%), Complexity Load (formerly Cognitive Load) (12.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start` **(Parameter Forwarders)** (Impact: 4.9)
  * `BEGIN` **(Parameter Forwarders)** (Impact: 2.2)
    * *Intent:* /* https://github.com/cirosantilli/x86-bare-metal-examples#bios-draw-pixel */ #include "common.h"
  * `end` **(State Mutators)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `nasm/bios_one_char.asm` (ASSEMBLY | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.579)
- **Top Global Matches:** file_cluster_7: 6.579, file_cluster_14: 8.501, file_cluster_12: 10.474
- **Magnitude:** 14.16 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (57.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bios_keyboard.S` (ASSEMBLY | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.122)
- **Top Global Matches:** file_cluster_2: 6.122, file_cluster_17: 6.827, file_cluster_11: 7.304
- **Magnitude:** 14.12 | **LOC:** 10 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.4%), Mutation Surface (formerly State Flux) (16.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 1`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `smp.S` (ASSEMBLY | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.084)
- **Top Global Matches:** file_cluster_11: 7.084, file_cluster_15: 7.17, file_cluster_17: 8.379
- **Magnitude:** 13.94 | **LOC:** 106 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (61.2%), Complexity Load (formerly Cognitive Load) (5.5%), Test Surface (formerly Verification) (2.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BEGIN` **(Many-Argument Workhorses)** (Impact: 4.9)
    * *Intent:* #include "common.h"
  * `not_started` **(I/O & Config Routines)** (Impact: 2.8)
    * *Intent:* /* TODO improve this spinlock. */
  * `interrupt_handler` **(I/O & Config Routines)** (Impact: 2.2)
  * `init` **(Parameter Forwarders)** (Impact: 2.0)
  * `not_pit` **(Interface Declarations)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* None
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bios_sleep.S` (ASSEMBLY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.699)
- **Top Global Matches:** file_cluster_15: 4.699, file_cluster_11: 6.485, file_cluster_2: 6.762
- **Magnitude:** 13.42 | **LOC:** 23 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (81.8%), Guard Balance (formerly Safety Score) (52.1%), Mutation Surface (formerly State Flux) (50.0%), Complexity Load (formerly Cognitive Load) (8.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `one_sec` **(Parameter Forwarders)** (Impact: 6.5)
  * `infinite` **(Parameter Forwarders)** (Impact: 1.9)
  * `BEGIN` **(Parameter Forwarders)** (Impact: 1.7)
    * *Intent:* /* https://github.com/cirosantilli/x86-bare-metal-examples#bios-sleep */ #include "common.h"
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `uefi/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.274)
- **Top Global Matches:** file_cluster_7: 7.274, file_cluster_12: 7.335, file_cluster_5: 9.872
- **Magnitude:** 13.16 | **LOC:** 38 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (81.8%), Guard Balance (formerly Safety Score) (52.9%), Mutation Surface (formerly State Flux) (50.0%), Connectivity (formerly Api Exposure) (8.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `%.efi` **(Interface Declarations)** (Impact: 1.2)
  * `all` **(State Mutators)** (Impact: 1.1)
  * `hello.so` **(I/O & Config Routines)** (Impact: 1.1)
  * `run` **(State Mutators)** (Impact: 1.1)
    * *Intent:* --target=efi-app-$(ARCH) $^ $@
  * `clean` **(State Mutators)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bios_background.S` (ASSEMBLY | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.098)
- **Top Global Matches:** file_cluster_2: 6.098, file_cluster_17: 6.758, file_cluster_13: 7.268
- **Magnitude:** 13.12 | **LOC:** 13 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.7%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `smp.S` (ASSEMBLY) | Magnitude: 13.94 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 10), Function Declarations (func_start: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `serial.S` (ASSEMBLY) | Magnitude: 9.6 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 38), Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Branches & Conditionals (branch: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `segmentation.S` (ASSEMBLY) | Magnitude: 6.76 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Calls & Signatures With Arguments (args: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Global State (globals: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `nasm/bios_hello_world.asm` (ASSEMBLY) | Magnitude: 9.6 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Calls & Signatures With Arguments (args: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Branches & Conditionals (branch: 3)
- `no-linker-script/main.S` (ASSEMBLY) | Magnitude: 10.7 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Calls & Signatures With Arguments (args: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Branches & Conditionals (branch: 3)
- `uefi/Makefile` (MAKEFILE) | Magnitude: 13.16 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Variable Declarations (core_var_decl: 11), UPPER_CASE Names (design_upper_case: 11), Tab Indentation (indent_tabs: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `c_hello_world/main.c` -> **Severity: 1.108** (Embedded: 0.0204 * Error Risk: 54.2752%)
- `multiboot/osdev/kernel.c` -> **Severity: 0.687** (Embedded: 0.0102 * Error Risk: 67.3096%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `c_hello_world/main.c` -> **Severity: 2658.8** (Blast Radius: 26.588 * Doc Risk: 100.0%)
- `multiboot/osdev/kernel.c` -> **Severity: 1821.8** (Blast Radius: 18.218 * Doc Risk: 100.0%)
- `Makefile` -> **Severity: 984.7** (Blast Radius: 9.847 * Doc Risk: 100.0%)
- `grub/chainloader/Makefile` -> **Severity: 984.7** (Blast Radius: 9.847 * Doc Risk: 100.0%)
- `grub/linux/Makefile` -> **Severity: 984.7** (Blast Radius: 9.847 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 29 call pairs -- scoped 41.4%, unique 10.3%, ambiguous 0.0%, external 48.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 12 | 83.3% | 0.0% | 0.0% | 16.7% |
| shell | 12 | 0.0% | 0.0% | 0.0% | 100.0% |
| assembly | 5 | 40.0% | 60.0% | 0.0% | 0.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 69 source files by call graph, 1 headers by include count, 29 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `c_hello_world/main.c` | 2 | 2 | 0 |
| `multiboot/osdev/kernel.c` | 1 | 1 | 4 |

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
