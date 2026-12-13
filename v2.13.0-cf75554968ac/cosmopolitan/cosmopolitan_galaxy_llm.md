# ARCHITECTURAL_BRIEF: cosmopolitan
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/jart/cosmopolitan.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 6732 analyzed artifact(s), 354176 LOC.
- **Load-bearing artifact:** `libc/str/str.h` -- 813 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `Makefile` -- pulls in 166 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `dsp/audio/cosmoaudio/miniaudio.h` at magnitude 65859.4 (structural weight, not risk).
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
| Total Artifacts | 17762 |
| Analyzed Artifacts (Scanned) | 6732 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 11030 |
| Total LOC | 354176 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 37.9% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4147 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1254 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.7951 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 281 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 3797 | 225541 | 56.4% |
| ASSEMBLY | 2543 | 25026 | 37.8% |
| CPP | 156 | 17088 | 2.3% |
| MAKEFILE | 95 | 6847 | 1.4% |
| LUA | 56 | 4831 | 0.8% |
| SHELL | 34 | 1740 | 0.5% |
| YAML | 17 | 555 | 0.3% |
| PLAINTEXT | 13 | 0 | 0.2% |
| MARKDOWN | 8 | 0 | 0.1% |
| PYTHON | 7 | 636 | 0.1% |
| HTML | 2 | 34 | 0.0% |
| OBJECTIVE-C | 1 | 71760 | 0.0% |
| SQLITE | 1 | 7 | 0.0% |
| FORTRAN | 1 | 76 | 0.0% |
| CSS | 1 | 35 | 0.0% |

## 4.1 SOURCE ENCODINGS
All 6732 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 35%, Parameter Forwarders Files 17%, Declarative / Non-Code 16%, Compute Cores Files 11%, Many-Argument Workhorses Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 6705 | 99.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 27 | 0.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 11030*

**Composition by Extension & Reason:**
- `no_extension`: 3094x Excluded (Binary Format Detected), 236x Excluded (ignored directory: third_party), 27x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.c`: 1902x Excluded (ignored directory: third_party), 272x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 89x Excluded (ignored directory: build)
- `.h`: 1938x Excluded (ignored directory: third_party), 17x Excluded (ignored directory: build), 16x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 1750x Excluded (ignored directory: third_party)
- `.crt`: 199x Excluded (ignored directory: third_party)
- `.inc`: 180x Excluded (ignored directory: third_party), 1x Excluded (Embedded Array/Matrix Payload: 13973 commas in 1086 LOC), 1x Excluded (Embedded Array/Matrix Payload: 23940 commas in 1867 LOC)
- `.txt`: 171x Excluded (ignored directory: third_party), 1x Excluded (ignored directory: build), 1x Excluded (Lexical Monotony: High structural repetition detected in 2622 LOC)
- `.dectest`: 143x Excluded (ignored directory: third_party)
- `.cc`: 101x Excluded (ignored directory: third_party)
- `.cpp`: 95x Excluded (ignored directory: third_party)
- `.der`: 72x Excluded (Explicitly Denied Extension: '.der')
- `.mk`: 61x Excluded (ignored directory: third_party), 9x Excluded (ignored directory: build), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.datax`: 67x Excluded (ignored directory: third_party)
- `.pem`: 42x Excluded (ignored directory: third_party), 14x Excluded (Unsupported Extension: '.pem')
- `.cosmo`: 40x Excluded (ignored directory: third_party), 1x Excluded (Unsupported Extension: '.cosmo'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.9 | 10.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.7 | 22.6 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 11.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.3 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 6.5 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 19.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.2 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 36.0 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 98.7 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 7167 | 787 | 1 | `dsp/audio/cosmoaudio/miniaudio.h` |
| cleanup | 2025 | 428 | 0 | `test/libc/intrin/mmap_test.c` |
| guards | 17417 | 1963 | 4 | `dsp/audio/cosmoaudio/miniaudio.h` |
| danger | 7482 | 1078 | 1 | `dsp/audio/cosmoaudio/miniaudio.h` |
| concurrency | 1584 | 302 | 0 | `libc/intrin/aarch64/atomics.S` |
| connectivity | 12983 | 3278 | 3 | `tool/net/definitions.lua` |
| io | 3343 | 516 | 0 | `test/libc/stdio/sscanf_test.c` |
| crypto | 0 | 0 | 0 | - |
| ipc | 963 | 231 | 0 | `test/libc/intrin/mmap_test.c` |
| time | 204 | 74 | 0 | `test/libc/intrin/clock_gettime_test.c` |
| serialization | 43 | 5 | 0 | `test/libc/stdio/sprintf_s.inc` |
| regex | 325 | 100 | 0 | `test/libc/str/regex_test.c` |
| events | 486 | 164 | 0 | `test/libc/calls/poll_test.c` |
| tests | 18759 | 431 | 0 | `test/libc/stdio/sscanf_test.c` |
| docs | 3924 | 1484 | 1 | `tool/net/definitions.lua` |
| debt | 2357 | 444 | 0 | `examples/romanize.c` |
| mutation | 72231 | 2348 | 17 | `dsp/audio/cosmoaudio/miniaudio.h` |
| dead_code | 6999 | 2578 | 1 | `tool/net/definitions.lua` |
| credential | 41 | 9 | 0 | `tool/net/demo/unix-info.lua` |
| threat | 398 | 17 | 0 | `test/tool/net/sha_test.lua` |
| ml_ai | 520 | 76 | 0 | `libc/complex.h` |
| ui | 4 | 3 | 0 | `tool/viz/life.c` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `test/libc/stdio/sscanf_test.c` (Hits: 303)
- `examples/romanize.c` (Hits: 281)
- `tool/lambda/lib/print.c` (Hits: 131)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **str.h** (`libc/str/str.h`) — 813 inbound connections
2. **runtime.h** (`libc/runtime/runtime.h`) — 753 inbound connections
3. **calls.h** (`libc/calls/calls.h`) — 629 inbound connections
4. **dce.h** (`libc/dce.h`) — 610 inbound connections
5. **errno.h** (`libc/errno.h`) — 482 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **Makefile** (`Makefile`) — 166 outbound dependencies
2. **redbean.c** (`tool/net/redbean.c`) — 123 outbound dependencies
3. **printvideo.c** (`tool/viz/printvideo.c`) — 85 outbound dependencies
4. **turfwar.c** (`net/turfwar/turfwar.c`) — 75 outbound dependencies
5. **sig.c** (`libc/intrin/sig.c`) — 62 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__vcscanf` **(Many-Argument Workhorses)** (@ `libc/stdio/vcscanf.c`) -> Impact: **907.7** | LOC: 797
  * *Intent:* * All standard features are supported, except for positional argument * references (e.g. `%n$`) specified by POSIX.1-2001 (but not ISO C99). * This im...
- `main` **(Many-Argument Workhorses)** (@ `examples/romanize.c`) -> Impact: **734.2** | LOC: 931
- `__fmt` **(Many-Argument Workhorses)** (@ `libc/stdio/fmt.c`) -> Impact: **708.3** | LOC: 694
  * *Intent:* * - `%#s` datum (radix 256 null-terminated ibm cp437) * - `%#x` int (radix 16 hexadecimal w/ 0x prefix if not zero) * * This implements most of ANSI C...
- `kformat` **(Many-Argument Workhorses)** (@ `libc/intrin/kprintf.greg.c`) -> Impact: **600.4** | LOC: 604
- `getAvailableFeatures` **(Many-Argument Workhorses)** (@ `libc/intrin/x86.c`) -> Impact: **557.8** | LOC: 289
- `Parse` **(Many-Argument Workhorses)** (@ `tool/net/ljson.c`) -> Impact: **518.8** | LOC: 481
- `ma_dr_wav_init__internal` **(Many-Argument Workhorses)** (@ `dsp/audio/cosmoaudio/miniaudio.h`) -> Impact: **494.3** | LOC: 540
- `ma_result_from_errno` **(Compute Cores)** (@ `dsp/audio/cosmoaudio/miniaudio.h`) -> Impact: **394.9** | LOC: 402
- `ma_dr_mp3_L3_huffman` **(Many-Argument Workhorses)** (@ `dsp/audio/cosmoaudio/miniaudio.h`) -> Impact: **383.1** | LOC: 951
- `PrintLambda` **(Many-Argument Workhorses)** (@ `tool/lambda/lib/print.c`) -> Impact: **340.7** | LOC: 298

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `dsp/audio/cosmoaudio` | 4 | 66311.22 | 49.88% | 26.14% |
| `libc/intrin` | 479 | 23982.98 | 18.82% | 28.6% |
| `libc/calls` | 414 | 21924.38 | 31.42% | 30.38% |
| `libc/sysv/consts` | 1214 | 14391.88 | 0.0% | 0.07% |
| `tool/net` | 30 | 13049.18 | 36.7% | 15.46% |
| `libc/stdio` | 181 | 10232.86 | 17.3% | 28.78% |
| `examples` | 66 | 9612.0 | 37.21% | 0.0% |
| `libc` | 35 | 7547.71 | 2.1% | 0.68% |
| `tool/viz` | 36 | 7220.36 | 50.63% | 27.06% |
| `libc/str` | 191 | 6622.2 | 22.83% | 24.22% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `tool/net/definitions.lua` -> **100.0%** Exposure
- `libc/dlopen/stubs.c` -> **99.9999%** Exposure
- `libc/intrin/ftrapv.c` -> **99.9992%** Exposure
- `libc/sysv/syscon.S` -> **99.999%** Exposure
- `ctl/ios_base.cc` -> **99.9982%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `ape/ape-m1.c` -> **100.0%** Exposure
- `ape/loader.c` -> **100.0%** Exposure
- `dsp/audio/cosmoaudio/test.c` -> **100.0%** Exposure
- `dsp/core/alaw.c` -> **100.0%** Exposure
- `dsp/core/byte2double.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tool/net/definitions.lua` -> **481** Orphaned Functions | **0** Duplicates
- `test/libc/xed/x86ild_popular_i86_2_test.c` -> **310** Orphaned Functions | **0** Duplicates
- `test/libc/xed/x86ild_popular_i86_test.c` -> **307** Orphaned Functions | **0** Duplicates
- `test/libc/xed/x86ild_popular_binary_test.c` -> **231** Orphaned Functions | **0** Duplicates
- `test/libc/xed/x86ild_popular_logical_test.c` -> **182** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `net/http/ssh.c` -> **98.6837%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `97` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `19119` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `dsp/audio/cosmoaudio/miniaudio.h` (OBJECTIVE-C | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 14.547)
- **Top Global Matches:** file_cluster_4: 14.547, file_cluster_12: 16.169, file_cluster_15: 17.389
- **Magnitude:** 65859.4 | **LOC:** 95646 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **56**; blast radius 0.118; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.5%), Guard Balance (formerly Safety Score) (72.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ma_dr_wav_init__internal` **(Many-Argument Workhorses)** (Impact: 494.3)
  * `ma_result_from_errno` **(Compute Cores)** (Impact: 394.9)
  * `ma_dr_mp3_L3_huffman` **(Many-Argument Workhorses)** (Impact: 383.1)
  * `ma_dr_mp3_init_internal` **(Many-Argument Workhorses)** (Impact: 272.8)
  * `ma_device_init_internal__wasapi` **(Many-Argument Workhorses)** (Impact: 234.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 8354 instances
* *Manual Memory Allocation (weighted view):* 47
* *State Mutation (weighted view):* 29304
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11189`, Structural Keywords (return/def/void/export) `structural_boundaries: 8972`, Calls & Signatures With Arguments `args: 4229`, Function Declarations `func_start: 4525`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1857`, State Mutation `state_mutation: 12596`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 88`, FIXME / HACK Markers `fragile_debt: 42`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 153`, Imports & Includes `import: 96`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 3509`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.118
  * `Betweenness (structural):` 0.000334 | `Closeness (structural):` 0.002155
  * `Imports (Out-Degree: 104):` AAudio.h, AVFoundation.h, AudioToolbox.h, AvailabilityMacros.h, CoreAudio.h, OpenSLES.h, OpenSLES_Android.h, TargetConditionals.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `libc/stdckdint.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 4.722)
- **Top Global Matches:** file_cluster_17: 4.722, file_cluster_2: 5.335, file_cluster_15: 6.56
- **Magnitude:** 6454.33 | **LOC:** 626 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **56** in-repo importer(s); it depends on **2**; blast radius 1.372; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Complexity Load (formerly Cognitive Load) (59.1%), Guard Balance (formerly Safety Score) (58.3%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 52`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.372
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.082206
  * `Imports (Out-Degree: 0):` limits, type_traits
  * `Imported By (In-Degree: 56):` (Excluded from Brief to save tokens)

### `tool/net/redbean.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.746)
- **Top Global Matches:** file_cluster_4: 6.746, file_cluster_16: 7.758, file_cluster_15: 10.184
- **Magnitude:** 5909.14 | **LOC:** 7318 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **123**; blast radius 0.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.0%), Guard Balance (formerly Safety Score) (72.2%), Concurrency Surface (formerly Concurrency) (22.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HandleConnection` **(Compute Cores)** (Impact: 94.6)
  * `StoreAsset` **(Many-Argument Workhorses)** (Impact: 83.5)
  * `ServeAsset` **(Many-Argument Workhorses)** (Impact: 66.8)
  * `ConfigureCertificate` **(Many-Argument Workhorses)** (Impact: 55.9)
  * `HandleMessages` **(Compute Cores)** (Impact: 55.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 11 instances
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 933 instances
* *Async & Concurrency (weighted view):* 84
* *Manual Memory Allocation (weighted view):* 18
* *State Mutation (weighted view):* 3050
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1046`, Structural Keywords (return/def/void/export) `structural_boundaries: 1167`, Calls & Signatures With Arguments `args: 1014`, Function Declarations `func_start: 362`, Class / Struct Declarations `class_start: 96`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, Process Exit, Eval & Shell Execution `high_risk_execution: 15`, State Mutation `state_mutation: 1184`, TODO / Stub Markers `planned_debt: 16`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 29`, Imports & Includes `import: 124`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 12`, Immutability (const/readonly/final) `immutability_locks: 176`, Resource Cleanup (close/free/dispose) `cleanup: 68`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.32
  * `Betweenness (structural):` 0.000119 | `Closeness (structural):` 0.000594
  * `Imports (Out-Degree: 295):` sections.internal.h, assert.h, atomic.h, calls.h, pledge.h, dirent.h, flock.h, iovec.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `libc/intrin/demangle.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.184)
- **Top Global Matches:** file_cluster_6: 5.184, file_cluster_4: 9.116, file_cluster_8: 15.672
- **Magnitude:** 4322.56 | **LOC:** 4488 | **CtrlFlow:** 30.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 0.102; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.1%)
- **Documentation Coverage:** 91.9679% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `demangle_read_type_impl` **(Many-Argument Workhorses)** (Impact: 294.6)
  * `demangle_read_uqname` **(Compute Cores)** (Impact: 206.5)
    * *Intent:* /* * read unqualified-name, unqualified name are operator-name, ctor-dtor-name, * source-name */
  * `demangle_push_type_qualifier` **(Many-Argument Workhorses)** (Impact: 179.6)
  * `demangle_read_encoding_impl` **(Compute Cores)** (Impact: 110.8)
  * `demangle` **(Many-Argument Workhorses)** (Impact: 104.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 673 instances
* *State Mutation (weighted view):* 2062
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 943`, Structural Keywords (return/def/void/export) `structural_boundaries: 1057`, Calls & Signatures With Arguments `args: 121`, Function Declarations `func_start: 89`, Class / Struct Declarations `class_start: 56`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 716`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 101`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 11`, Immutability (const/readonly/final) `immutability_locks: 53`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.102
  * `Betweenness (structural):` 9.3e-05 | `Closeness (structural):` 0.012476
  * `Imports (Out-Degree: 8):` stdalign.h, stdbool.h, stddef.h, stdint.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `dsp/mpeg/pl_mpeg.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.12)
- **Top Global Matches:** file_cluster_4: 5.12, file_cluster_15: 8.63, file_cluster_16: 9.657
- **Magnitude:** 2827.66 | **LOC:** 4381 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 0.167; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.0%), Guard Balance (formerly Safety Score) (72.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `plm_video_decode_block` **(Many-Argument Workhorses)** (Impact: 76.9)
  * `plm_demux_seek` **(Many-Argument Workhorses)** (Impact: 69.7)
  * `plm_audio_decode_frame` **(Compute Cores)** (Impact: 54.5)
  * `plm_decode` **(Compute Cores)** (Impact: 39.3)
  * `plm_video_decode_macroblock` **(Compute Cores)** (Impact: 30.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 343 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 1468
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 362`, Structural Keywords (return/def/void/export) `structural_boundaries: 328`, Calls & Signatures With Arguments `args: 267`, Function Declarations `func_start: 126`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 782`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 277`, Imports & Includes `import: 6`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 69`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.167
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.000297
  * `Imports (Out-Degree: 20):` cosmotime.h, stdint.h, stdio.h, stdlib.h, string.h, time.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `libc/stdio/fmt.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.054)
- **Top Global Matches:** file_cluster_8: 6.054, file_cluster_6: 13.659, file_cluster_4: 22.35
- **Magnitude:** 2696.16 | **LOC:** 1561 | **CtrlFlow:** 37.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **26**; blast radius 0.176; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.7%), Guard Balance (formerly Safety Score) (87.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 43.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__fmt` **(Many-Argument Workhorses)** (Impact: 708.3)
    * *Intent:* * - `%#s` datum (radix 256 null-terminated ibm cp437) * - `%#x` int (radix 16 hexadecimal w/ 0x pref...
  * `__fmt_stoa` **(Many-Argument Workhorses)** (Impact: 230.0)
    * *Intent:* /** * Converts string to array. * * This is used by __fmt() to implement the %s and %c directives. T...
  * `__fmt_ntoa_format` **(Many-Argument Workhorses)** (Impact: 164.0)
  * `__fmt_bround` **(Many-Argument Workhorses)** (Impact: 66.8)
    * *Intent:* // round to prec hex digits after the "." // prec1 = incoming precision (after ".")
  * `__fmt_ntoa2` **(Many-Argument Workhorses)** (Impact: 46.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 432 instances
* *State Mutation (weighted view):* 1305
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 425`, Structural Keywords (return/def/void/export) `structural_boundaries: 163`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 441`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 26`
* *Defense:* Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.176
  * `Betweenness (structural):` 0.000368 | `Closeness (structural):` 0.020841
  * `Imports (Out-Degree: 42):` assert.h, ctype.h, errno.h, conv.h, divmod10.internal.h, internal.h, itoa.h, bsr.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `net/turfwar/turfwar.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.02)
- **Top Global Matches:** file_cluster_4: 6.02, file_cluster_15: 9.853, file_cluster_16: 10.413
- **Magnitude:** 2358.88 | **LOC:** 2951 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **75**; blast radius 0.414; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HttpWorker` **(Compute Cores)** (Impact: 144.8)
    * *Intent:* // make thousands of http client handler threads // load balance incoming connections for port 8080 ...
  * `Read` **(Many-Argument Workhorses)** (Impact: 69.6)
  * `main` **(Many-Argument Workhorses)** (Impact: 50.2)
  * `SslRead` **(Many-Argument Workhorses)** (Impact: 38.1)
  * `GetOpts` **(Compute Cores)** (Impact: 31.8)
    * *Intent:* // parses cli arguments
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 319 instances
* *Async & Concurrency (weighted view):* 84
* *Manual Memory Allocation (weighted view):* 9
* *State Mutation (weighted view):* 1217
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 320`, Structural Keywords (return/def/void/export) `structural_boundaries: 555`, Calls & Signatures With Arguments `args: 177`, Function Declarations `func_start: 91`, Class / Struct Declarations `class_start: 120`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 22`, State Mutation `state_mutation: 579`, Commented-Out Code `dead_code: 12`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 21`, Public / Exported Surface `api: 95`, Async & Concurrency `concurrency: 34`, Imports & Includes `import: 75`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 10`, Immutability (const/readonly/final) `immutability_locks: 75`, Resource Cleanup (close/free/dispose) `cleanup: 35`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.414
  * `Betweenness (structural):` 0.001633 | `Closeness (structural):` 0.005097
  * `Imports (Out-Degree: 179):` assert.h, atomic.h, calls.h, pledge.h, iovec.h, rusage.h, sigaction.h, siginfo.h...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `examples/nesemu1.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.115)
- **Top Global Matches:** file_cluster_6: 7.115, file_cluster_8: 10.952, file_cluster_4: 14.382
- **Magnitude:** 1936.32 | **LOC:** 1869 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **46**; blast radius 0.091; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (94.8%), Guard Balance (formerly Safety Score) (80.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PpuAccess` **(Many-Argument Workhorses)** (Impact: 84.0)
    * *Intent:* // External I/O: read or write
  * `RenderingTick` **(I/O & Config Routines)** (Impact: 75.6)
  * `ReadKeyboard` **(I/O & Config Routines)** (Impact: 70.0)
  * `Write` **(Many-Argument Workhorses)** (Impact: 60.4)
  * `Access` **(Many-Argument Workhorses)** (Impact: 56.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 341 instances
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 1110
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 429`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 428`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 26`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.091
  * `Betweenness (structural):` 0.000445 | `Closeness (structural):` 0.002457
  * `Imports (Out-Degree: 94):` cosmoaudio.h, core.h, half.h, illumination.h, scale.h, itoa8.h, quant.h, tty.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `libc/vga/tty.greg.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.31)
- **Top Global Matches:** file_cluster_4: 6.31, file_cluster_16: 6.606, file_cluster_15: 8.737
- **Magnitude:** 1657.22 | **LOC:** 1398 | **CtrlFlow:** 26.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **13**; blast radius 0.135; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.2%), Guard Balance (formerly Safety Score) (80.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 94.0594% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_TtyWrite` **(Many-Argument Workhorses)** (Impact: 112.5)
  * `TtySelectGraphicsRendition` **(Compute Cores)** (Impact: 81.2)
  * `_StartTty` **(Many-Argument Workhorses)** (Impact: 51.5)
  * `TtyCsi` **(Compute Cores)** (Impact: 46.7)
  * `TtySetType` **(Many-Argument Workhorses)** (Impact: 32.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 277 instances
* *State Mutation (weighted view):* 871
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 313`, Structural Keywords (return/def/void/export) `structural_boundaries: 338`, Calls & Signatures With Arguments `args: 111`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 317`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 13`, Imports & Includes `import: 13`
* *Defense:* Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.135
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.000594
  * `Imports (Out-Degree: 27):` ctype.h, bing.internal.h, itoa.h, directmap.h, safemacros.h, pc.internal.h, str.h, thompike.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `libc/intrin/kprintf.greg.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.544)
- **Top Global Matches:** file_cluster_4: 7.544, file_cluster_6: 8.066, file_cluster_15: 14.267
- **Magnitude:** 1604.1 | **LOC:** 1172 | **CtrlFlow:** 32.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **126** in-repo importer(s); it depends on **50**; blast radius 1.606; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.1%), Guard Balance (formerly Safety Score) (84.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 85.1852% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `kformat` **(Many-Argument Workhorses)** (Impact: 600.4)
  * `kloghandle` **(I/O & Config Routines)** (Impact: 31.9)
    * *Intent:* // returns log handle or -1 if logging shouldn't happen
  * `klog` **(Many-Argument Workhorses)** (Impact: 28.8)
  * `kemitquote` **(Many-Argument Workhorses)** (Impact: 11.8)
  * `_klog_serial` **(Compute Cores)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 272 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 833
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 246`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 289`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 28`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 51`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 28`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.606
  * `Betweenness (structural):` 0.002375 | `Closeness (structural):` 0.09272
  * `Imports (Out-Degree: 56):` cosmo.h, dce.h, errno.h, divmod10.internal.h, magnumstrs.internal.h, asmflag.h, atomic.h, getenv.h...
  * `Imported By (In-Degree: 126):` (Excluded from Brief to save tokens)

### `libc/stdio/vcscanf.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.964)
- **Top Global Matches:** file_cluster_6: 6.964, file_cluster_4: 11.615, file_cluster_8: 15.254
- **Magnitude:** 1517.42 | **LOC:** 968 | **CtrlFlow:** 41.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **13**; blast radius 0.178; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.9%)
- **Documentation Coverage:** 5.8824% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__vcscanf` **(Many-Argument Workhorses)** (Impact: 907.7)
    * *Intent:* * All standard features are supported, except for positional argument * references (e.g. `%n$`) spec...
  * `ConsumeWhitespace` **(Stateful Encapsulated Methods)** (Impact: 11.9)
  * `CharsetAdd` **(C Struct Operations)** (Impact: 11.3)
  * `Buffer` **(Stateful Encapsulated Methods)** (Impact: 11.2)
  * `IsSpace` **(Stateful Encapsulated Methods)** (Impact: 8.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 175 instances
* *State Mutation (weighted view):* 540
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 278`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 190`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.178
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.001262
  * `Imports (Out-Degree: 17):` ctype.h, errno.h, conv.h, limits.h, mem.h, runtime.h, stdckdint.h, str.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `tool/net/definitions.lua` (LUA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 9.177)
- **Top Global Matches:** file_cluster_13: 9.177, file_cluster_11: 9.705, file_cluster_0: 9.809
- **Magnitude:** 1495.36 | **LOC:** 8033 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **51** in-repo importer(s); blast radius 3.988; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (83.2%), Mutation Surface (formerly State Flux) (33.5%), Guard Balance (formerly Safety Score) (32.5%)
- **Documentation Coverage:** 1.8672% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unix.utimensat` **(Parameter Forwarders)** (Impact: 2.9)
    * *Intent:* --- possible to edit the timestamps on the symbolic link itself, --- rather than the file it points ...
  * `Database:apply_changeset` **(Parameter Forwarders)** (Impact: 2.7)
  * `OnProcessCreate` **(Parameter Forwarders)** (Impact: 2.5)
    * *Intent:* --- --- If this function is defined it'll be called from the main process --- each time redbean fork...
  * `Barf` **(Parameter Forwarders)** (Impact: 2.5)
    * *Intent:* --- --- --- For example: --- --- assert(Barf('x.txt', 'abc123')) --- assert(Barf('x.txt', 'XX', 0, 0...
  * `ProgramTokenBucket` **(Parameter Forwarders)** (Impact: 2.5)
    * *Intent:* --- or ProgramTrustedIp() addresses where these rate limits don't apply. --- --- It's assumed will b...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 492`, Calls & Signatures With Arguments `args: 482`, Function Declarations `func_start: 482`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 40`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 481`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 482`
* *Defense:* Documentation Blocks `doc: 1982`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.988
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.007571
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 51):` (Excluded from Brief to save tokens)

### `libc/intrin/x86.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.17)
- **Top Global Matches:** file_cluster_8: 7.17, file_cluster_6: 17.356, file_cluster_3: 20.235
- **Magnitude:** 1386.06 | **LOC:** 855 | **CtrlFlow:** 60.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.09; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.9%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getAvailableFeatures` **(Many-Argument Workhorses)** (Impact: 557.8)
  * `getIntelProcessorTypeAndSubtype` **(Many-Argument Workhorses)** (Impact: 227.7)
  * `getAMDProcessorTypeAndSubtype` **(Many-Argument Workhorses)** (Impact: 160.9)
  * `__cpu_indicator_init` **(I/O & Config Routines)** (Impact: 11.4)
    * *Intent:* // A constructor function that is sets __cpu_model and __cpu_features2 with // the right values. Thi...
  * `detectX86FamilyModel` **(Stateful Encapsulated Methods)** (Impact: 8.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 132 instances
* *State Mutation (weighted view):* 397
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 221`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 142`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 133`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.09
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` x86.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/kilo.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.191)
- **Top Global Matches:** file_cluster_6: 5.191, file_cluster_4: 11.341, file_cluster_8: 13.334
- **Magnitude:** 1359.36 | **LOC:** 1449 | **CtrlFlow:** 28.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.09; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.1%), Complexity Load (formerly Cognitive Load) (79.4%), Connectivity (formerly Api Exposure) (9.2%), Dead Code Surface (formerly Dead Code) (1.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `editorProcessKeypress` **(Compute Cores)** (Impact: 89.1)
  * `editorUpdateSyntax` **(Compute Cores)** (Impact: 62.6)
    * *Intent:* /* Set every byte of row->hl (that corresponds to every character in the line) * to the right syntax...
  * `editorReadKey` **(Compute Cores)** (Impact: 59.4)
    * *Intent:* /* Read a key from the terminal put in raw mode, trying to handle * escape sequences. */
  * `editorFind` **(Compute Cores)** (Impact: 48.9)
  * `editorMoveCursor` **(Compute Cores)** (Impact: 48.9)
    * *Intent:* /* ========================= Editor events handling ======================== */ /* Handle cursor pos...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 243 instances
* *Manual Memory Allocation (weighted view):* 8
* *State Mutation (weighted view):* 746
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 277`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 260`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 39`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Immutability (const/readonly/final) `immutability_locks: 19`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.09
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 50):` calls.h, termios.h, weirdtypes.h, ctype.h, errno.h, log.h, alg.h, arraylist2.internal.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ape/loader.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.891)
- **Top Global Matches:** file_cluster_4: 5.891, file_cluster_6: 8.443, file_cluster_16: 12.457
- **Magnitude:** 1277.32 | **LOC:** 1128 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.09; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.1%), Complexity Load (formerly Cognitive Load) (80.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Spawn` **(Many-Argument Workhorses)** (Impact: 130.2)
  * `TryElf` **(Many-Argument Workhorses)** (Impact: 117.3)
  * `Printf` **(Many-Argument Workhorses)** (Impact: 45.0)
  * `Mmap` **(Stateful Encapsulated Methods)** (Impact: 37.9)
  * `Pread` **(Stateful Encapsulated Methods)** (Impact: 32.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 225 instances
* *State Mutation (weighted view):* 682
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 220`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 232`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.09
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` ape.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tool/net/lsqlite3.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.907)
- **Top Global Matches:** file_cluster_12: 6.907, file_cluster_16: 7.035, file_cluster_15: 9.598
- **Magnitude:** 1264.12 | **LOC:** 2856 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 0.166; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (64.1%), Complexity Load (formerly Cognitive Load) (53.9%), Debt Markers (formerly Tech Debt) (7.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `db_do_next_row` **(Compute Cores)** (Impact: 27.0)
  * `db_register_function` **(Many-Argument Workhorses)** (Impact: 23.8)
    * *Intent:* /* ** Register a normal function ** Params: db, function name, number arguments, [ callback | step, ...
  * `dbvm_bind_index` **(Stateful Encapsulated Methods)** (Impact: 23.4)
    * *Intent:* /* ** ======================================================= ** Virtual Machine - Bind ** =========...
  * `db_apply_changeset` **(Compute Cores)** (Impact: 21.6)
  * `db_exec_callback` **(Many-Argument Workhorses)** (Impact: 20.2)
    * *Intent:* /* ** Params: db, sql, callback, user ** returns: code [, errmsg] ** ** Callback: ** Params: user, n...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 144 instances
* *State Mutation (weighted view):* 479
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 212`, Structural Keywords (return/def/void/export) `structural_boundaries: 290`, Calls & Signatures With Arguments `args: 991`, Function Declarations `func_start: 164`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, State Mutation `state_mutation: 191`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 9`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 70`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.166
  * `Betweenness (structural):` 1.7e-05 | `Closeness (structural):` 0.000148
  * `Imports (Out-Degree: 7):` weirdtypes.h, gc.h, mem.h, str.h, lauxlib.h, lua.h, luaconf.h, extensions.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `libc/intrin/mmap.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.655)
- **Top Global Matches:** file_cluster_6: 9.655, file_cluster_4: 9.776, file_cluster_12: 15.171
- **Magnitude:** 1257.2 | **LOC:** 1269 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **93** in-repo importer(s); it depends on **47**; blast radius 0.456; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.4%)
- **Documentation Coverage:** 85.3659% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__mmap_impl` **(Many-Argument Workhorses)** (Impact: 163.7)
  * `sys_mmap_nt` **(Many-Argument Workhorses)** (Impact: 76.3)
  * `__mremap` **(Many-Argument Workhorses)** (Impact: 69.6)
  * `__muntrack` **(Many-Argument Workhorses)** (Impact: 54.1)
  * `__mremap_impl` **(Many-Argument Workhorses)** (Impact: 35.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 182 instances
* *State Mutation (weighted view):* 560
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 208`, Structural Keywords (return/def/void/export) `structural_boundaries: 242`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 196`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 47`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.456
  * `Betweenness (structural):` 0.001321 | `Closeness (structural):` 0.044334
  * `Imports (Out-Degree: 75):` sections.internal.h, assert.h, calls.h, internal.h, state.internal.h, rlimit.h, sigset.internal.h, syscall-sysv.internal.h...
  * `Imported By (In-Degree: 93):` (Excluded from Brief to save tokens)

### `tool/viz/printvideo.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.415)
- **Top Global Matches:** file_cluster_4: 8.415, file_cluster_12: 11.512, file_cluster_16: 11.664
- **Magnitude:** 1248.42 | **LOC:** 1460 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **85**; blast radius 0.09; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.0%), Guard Balance (formerly Safety Score) (78.0%), Debt Markers (formerly Tech Debt) (9.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ReadKeyboard` **(Compute Cores)** (Impact: 131.1)
  * `DescribeAdjustments` **(Compute Cores)** (Impact: 39.7)
  * `TranscodeVideo` **(Compute Cores)** (Impact: 27.5)
  * `GetOpts` **(Stateful Encapsulated Methods)** (Impact: 24.1)
  * `main` **(Compute Cores)** (Impact: 21.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 225 instances
* *State Mutation (weighted view):* 722
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 274`, Structural Keywords (return/def/void/export) `structural_boundaries: 308`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 272`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 9`, Imports & Includes `import: 85`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.09
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 157):` cosmoaudio.h, core.h, half.h, illumination.h, pl_mpeg.h, scale.h, quant.h, tty.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tool/viz/life.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.259)
- **Top Global Matches:** file_cluster_4: 7.259, file_cluster_16: 8.219, file_cluster_15: 10.637
- **Magnitude:** 1216.46 | **LOC:** 1448 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **55**; blast radius 0.09; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.0%), Guard Balance (formerly Safety Score) (74.3%), Debt Markers (formerly Tech Debt) (8.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LoadFile` **(Compute Cores)** (Impact: 58.4)
  * `ReadKeyboard` **(Compute Cores)** (Impact: 47.0)
  * `RasterZoomed` **(Many-Argument Workhorses)** (Impact: 41.6)
  * `WindowProc` **(Many-Argument Workhorses)** (Impact: 40.3)
  * `OnMouse` **(Compute Cores)** (Impact: 36.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 189 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 652
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 232`, Structural Keywords (return/def/void/export) `structural_boundaries: 245`, Calls & Signatures With Arguments `args: 129`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 274`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 2`, Imports & Includes `import: 55`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.09
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 126):` scale.h, calls.h, sigaction.h, termios.h, winsize.h, termios.h, cosmotime.h, ctype.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `libc/system/cocmd.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.945)
- **Top Global Matches:** file_cluster_4: 7.945, file_cluster_6: 8.167, file_cluster_16: 13.992
- **Magnitude:** 1178.44 | **LOC:** 1209 | **CtrlFlow:** 33.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **32**; blast radius 0.098; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.0%), Complexity Load (formerly Cognitive Load) (80.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_cocmd` **(Many-Argument Workhorses)** (Impact: 91.3)
  * `Tokenize` **(Compute Cores)** (Impact: 85.2)
  * `TryBuiltin` **(Compute Cores)** (Impact: 48.4)
  * `GetVar` **(Stateful Encapsulated Methods)** (Impact: 26.7)
  * `Rm` **(Compute Cores)** (Impact: 19.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 194 instances
* *State Mutation (weighted view):* 585
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 311`, Structural Keywords (return/def/void/export) `structural_boundaries: 250`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 28`, State Mutation `state_mutation: 197`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 1`, Imports & Includes `import: 32`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 21`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.098
  * `Betweenness (structural):` 0.000666 | `Closeness (structural):` 0.003091
  * `Imports (Out-Degree: 75):` assert.h, calls.h, stat.h, timespec.h, cosmotime.h, ctype.h, dce.h, errno.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tool/plinko/lib/plinko.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.585)
- **Top Global Matches:** file_cluster_16: 6.585, file_cluster_15: 7.505, file_cluster_4: 8.828
- **Magnitude:** 1161.58 | **LOC:** 1095 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **34**; blast radius 0.115; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.7%), Complexity Load (formerly Cognitive Load) (88.5%), Guard Balance (formerly Safety Score) (77.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Plinko` **(Many-Argument Workhorses)** (Impact: 55.2)
  * `DispatchFuncall` **(Many-Argument Workhorses)** (Impact: 44.6)
  * `DispatchCond` **(Many-Argument Workhorses)** (Impact: 27.8)
  * `DispatchLet1` **(Many-Argument Workhorses)** (Impact: 22.2)
  * `DispatchPrint` **(Many-Argument Workhorses)** (Impact: 17.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 171 instances
* *State Mutation (weighted view):* 565
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 197`, Calls & Signatures With Arguments `args: 253`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 46`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 223`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 51`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 48`, Imports & Includes `import: 34`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.115
  * `Betweenness (structural):` 1.4e-05 | `Closeness (structural):` 0.000148
  * `Imports (Out-Degree: 67):` calls.h, sigaction.h, syscall-sysv.internal.h, errno.h, likely.h, strace.h, countbranch.h, countexpr.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ape/ape-m1.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.147)
- **Top Global Matches:** file_cluster_4: 6.147, file_cluster_16: 8.059, file_cluster_15: 9.961
- **Magnitude:** 1134.38 | **LOC:** 1140 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 0.09; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Spawn` **(Many-Argument Workhorses)** (Impact: 144.2)
  * `TryElf` **(Many-Argument Workhorses)** (Impact: 88.4)
  * `main` **(Many-Argument Workhorses)** (Impact: 88.1)
  * `pthread_jit_write_protect_np_workaround` **(Compute Cores)** (Impact: 19.6)
  * `Commandv` **(Stateful Encapsulated Methods)** (Impact: 14.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 174 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 595
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 141`, Structural Keywords (return/def/void/export) `structural_boundaries: 171`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 247`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 52`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.09
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 52):` assert.h, dispatch.h, dlfcn.h, errno.h, fcntl.h, OSCacheControl.h, limits.h, pthread.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `libc/calls/read-nt.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.692)
- **Top Global Matches:** file_cluster_4: 7.692, file_cluster_6: 8.471, file_cluster_15: 14.099
- **Magnitude:** 1076.44 | **LOC:** 1088 | **CtrlFlow:** 32.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **49**; blast radius 0.143; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ProcessKeyEvent` **(Many-Argument Workhorses)** (Impact: 97.0)
  * `IngestConsoleInputRecord` **(Compute Cores)** (Impact: 93.0)
  * `InterceptTerminalCommands` **(Compute Cores)** (Impact: 52.3)
    * *Intent:* // Intercept ANSI TTY commands that enable features.
  * `CountConsoleInputBytesBlockingImpl` **(Many-Argument Workhorses)** (Impact: 47.5)
  * `ProcessMouseEvent` **(Many-Argument Workhorses)** (Impact: 44.5)
    * *Intent:* // To use the tty mouse events feature: // - write(1, "\e[?1000;1002;1015;1006h") to enable // - wri...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 132 instances
* *State Mutation (weighted view):* 408
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 208`, Structural Keywords (return/def/void/export) `structural_boundaries: 220`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 29`
* *Risk/State:* State Mutation `state_mutation: 144`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 45`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 49`
* *Defense:* Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.143
  * `Betweenness (structural):` 0.000802 | `Closeness (structural):` 0.022073
  * `Imports (Out-Degree: 92):` assert.h, internal.h, sig.internal.h, state.internal.h, iovec.h, sigset.internal.h, timespec.h, timespec.internal.h...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `tool/net/lfuncs.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.329)
- **Top Global Matches:** file_cluster_15: 7.329, file_cluster_16: 7.683, file_cluster_12: 7.983
- **Magnitude:** 1027.08 | **LOC:** 1306 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **59**; blast radius 0.091; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.3%), Complexity Load (formerly Cognitive Load) (87.7%), Guard Balance (formerly Safety Score) (71.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LuaSlurp` **(Compute Cores)** (Impact: 32.9)
    * *Intent:* // Slurp(path:str[, i:int[, j:int]]) // ├─→ data:str // └─→ nil, unix.Errno
  * `LuaBarf` **(Compute Cores)** (Impact: 25.3)
    * *Intent:* // Barf(path:str, data:str[, mode:int[, flags:int[, offset:int]]]) // ├─→ true // └─→ nil, unix.Errn...
  * `LuaGetHostOs` **(Compute Cores)** (Impact: 23.8)
  * `LuaBenchmark` **(Compute Cores)** (Impact: 21.4)
  * `LuaCompress2` **(Stateful Encapsulated Methods)** (Impact: 16.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 136 instances
* *State Mutation (weighted view):* 506
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 173`, Calls & Signatures With Arguments `args: 348`, Function Declarations `func_start: 101`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 234`, Unreferenced Definitions `unreferenced_by_name: 84`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 86`, Imports & Includes `import: 59`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 46`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.091
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.000339
  * `Imports (Out-Degree: 86):` cdecimate2xuint8x8.h, bsdstdlib.h, calls.h, rusage.h, stat.h, timespec.h, cosmo.h, cosmotime.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `examples/picol.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.346)
- **Top Global Matches:** file_cluster_6: 5.346, file_cluster_4: 10.626, file_cluster_8: 14.263
- **Magnitude:** 913.14 | **LOC:** 679 | **CtrlFlow:** 32.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.09; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (81.5%), Guard Balance (formerly Safety Score) (80.6%), Connectivity (formerly Api Exposure) (11.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `picolCommandMath` **(Many-Argument Workhorses)** (Impact: 64.3)
  * `picolEval` **(Many-Argument Workhorses)** (Impact: 42.6)
    * *Intent:* /* EVAL! */
  * `picolParseString` **(Compute Cores)** (Impact: 35.3)
  * `picolCommandCallProc` **(Many-Argument Workhorses)** (Impact: 31.3)
  * `picolGetToken` **(Compute Cores)** (Impact: 28.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 141 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 446
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 158`, Structural Keywords (return/def/void/export) `structural_boundaries: 151`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 164`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 35`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.09
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 17):` stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `ctl/numeric_limits.h` (CPP) | Magnitude: 21.8 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 77), Immutability (const/readonly/final) (immutability_locks: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Global State (globals: 20)
- `ctl/is_signed.h` (CPP) | Magnitude: 15.2 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Preprocessor Directives & Macros (macros: 2), Class / Struct Declarations (class_start: 1), Global State (globals: 1)
- `ctl/is_unsigned.h` (CPP) | Magnitude: 15.2 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Preprocessor Directives & Macros (macros: 2), Class / Struct Declarations (class_start: 1), Global State (globals: 1)
- `ctl/allocator.h` (CPP) | Magnitude: 34.3 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Immutability (const/readonly/final) (immutability_locks: 14), Variable Declarations (core_var_decl: 14)
- `ctl/unique_ptr.h` (CPP) | Magnitude: 55.24 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 97), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Immutability (const/readonly/final) (immutability_locks: 29), Function Declarations (func_start: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tool/plinko/lib/stack.h` (C) | Magnitude: 24.22 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Bitwise Operations (bitwise_ops: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), State Mutation (state_mutation: 6)
- `test/libc/calls/chdir_test.c` (C) | Magnitude: 16.34 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Test Assertions (test: 28), Space Indentation (indent_spaces: 28), Calls & Signatures With Arguments (args: 12), Function Declarations (func_start: 6)
- `test/ctl/set_bench.cc` (CPP) | Magnitude: 22.66 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Imports & Includes (import: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7), State Mutation (state_mutation: 6)
- `test/libc/calls/getrandom_test.c` (C) | Magnitude: 244.94 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 149), State Mutation (state_mutation: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Imports & Includes (import: 26)
- `test/libc/fmt/formatoctal64_test.c` (C) | Magnitude: 16.38 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Test Assertions (test: 18), Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `test/libc/calls/stackoverflow1_test.c` (C) | Magnitude: 54.06 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Imports & Includes (import: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Pointers & Addressing (pointers: 16)
- `libc/calls/struct/timespec.internal.h` (C) | Magnitude: 38.62 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 30), Calls & Signatures With Arguments (args: 23), Public / Exported Surface (api: 23), Immutability (const/readonly/final) (immutability_locks: 21)
- `test/libc/sock/sendrecvmsg_test.c` (C) | Magnitude: 13.0 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Imports & Includes (import: 10), State Mutation (state_mutation: 9), Test Assertions (test: 7)
- `test/libc/tinymath/BUILD.mk` (MAKEFILE) | Magnitude: 19.22 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 8), UPPER_CASE Names (design_upper_case: 8)
- `test/libc/str/crc32c_test.cc` (CPP) | Magnitude: 18.14 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Bitwise Operations (bitwise_ops: 6), Pointers & Addressing (pointers: 5), Variable Declarations (core_var_decl: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `test/libc/tinymath/cosh_test.c` (C) | Magnitude: 12.96 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Test Assertions (test: 30), Space Indentation (indent_spaces: 30), Calls & Signatures With Arguments (args: 9), Imports & Includes (import: 5)
- `test/libc/tinymath/cos_test.c` (C) | Magnitude: 8.5 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Test Assertions (test: 20), Calls & Signatures With Arguments (args: 7), Imports & Includes (import: 5)
- `test/libc/tinymath/exp10_test.c` (C) | Magnitude: 10.34 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Test Assertions (test: 27), Space Indentation (indent_spaces: 24), Calls & Signatures With Arguments (args: 9), Imports & Includes (import: 4)
- `test/libc/tinymath/atanh_test.c` (C) | Magnitude: 12.78 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Test Assertions (test: 28), Imports & Includes (import: 6), Function Declarations (func_start: 4)
- `test/libc/tinymath/tan_test.c` (C) | Magnitude: 8.22 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Test Assertions (test: 15), Calls & Signatures With Arguments (args: 7), Imports & Includes (import: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `libc/intrin/mempcpy.c` (C) | Magnitude: 3.3 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Pointers & Addressing (pointers: 4), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1)
- `test/libc/tinymath/complex_test.c` (C) | Magnitude: 4.6 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Test Assertions (test: 4), Variable Declarations (core_var_decl: 4), Short Names (design_short_vars: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `test/libc/calls/renameat_test.c` (C) | Magnitude: 36.34 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Test Assertions (test: 65), Space Indentation (indent_spaces: 57), Calls & Signatures With Arguments (args: 17), File & Network I/O (io: 15)
- `test/libc/thread/pthread_exit_test.c` (C) | Magnitude: 22.3 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Pointers & Addressing (pointers: 13), Test Assertions (test: 12), Calls & Signatures With Arguments (args: 8)
- `test/libc/calls/openatemp_test.c` (C) | Magnitude: 26.8 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Test Assertions (test: 38), Calls & Signatures With Arguments (args: 14), Imports & Includes (import: 13)
- `test/libc/calls/reservefd_test.c` (C) | Magnitude: 88.38 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Imports & Includes (import: 26), State Mutation (state_mutation: 17), Test Assertions (test: 13)
- `net/https/formatx509name.c` (C) | Magnitude: 2.84 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 3), Space Indentation (indent_spaces: 3), Imports & Includes (import: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `test/libc/mem/critbit0_test.c` (C) | Magnitude: 92.14 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), Pointers & Addressing (pointers: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Test Assertions (test: 28)
- `libc/log/addr2linepath.c` (C) | Magnitude: 43.98 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Pointers & Addressing (pointers: 11), Imports & Includes (import: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9)
- `libc/mem/leaks.c` (C) | Magnitude: 19.62 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 9), Pointers & Addressing (pointers: 8)
- `libc/intrin/hilbert.c` (C) | Magnitude: 85.76 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), State Mutation (state_mutation: 24), Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 18)
- `libc/intrin/rlimitstack.c` (C) | Magnitude: 28.8 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Imports & Includes (import: 8), Pointers & Addressing (pointers: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `dsp/core/c1331s.h` (C) | Magnitude: 12.22 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), State Mutation (state_mutation: 8), Preprocessor Directives & Macros (macros: 2), Variable Declarations (core_var_decl: 2)
- `examples/date.c` (C) | Magnitude: 90.26 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), State Mutation (state_mutation: 45), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12)
- `libc/testlib/formatbool.c` (C) | Magnitude: 4.12 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Global State (globals: 2), Immutability (const/readonly/final) (immutability_locks: 2), Private Scope (private/static/_name) (encapsulation: 2)
- `libc/sock/closesocket-nt.c` (C) | Magnitude: 6.9 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Imports & Includes (import: 5), Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Pointers & Addressing (pointers: 3)
- `libc/fmt/ldiv.c` (C) | Magnitude: 27.3 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), State Mutation (state_mutation: 4), Preprocessor Directives & Macros (macros: 2), Branches & Conditionals (branch: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `libc/intrin/divmodti4.c` (C) | Magnitude: 42.6 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), State Mutation (state_mutation: 12), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12)
- `test/dsp/core/mulaw_test.c` (C) | Magnitude: 30.7 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 96), Test Assertions (test: 14), Imports & Includes (import: 9), Function Declarations (func_start: 5)
- `libc/nt/ntdllimport.h` (C) | Magnitude: 15.62 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 16), Preprocessor Directives & Macros (macros: 5), Imports & Includes (import: 2)
- `test/libc/stdio/open_memstream_test.c` (C) | Magnitude: 175.9 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 393), Test Assertions (test: 316), Pointers & Addressing (pointers: 106), File & Network I/O (io: 63)
- `test/dsp/tty/rgb2ansi_test.c` (C) | Magnitude: 4.34 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Commented-Out Code (dead_code: 8), Imports & Includes (import: 2), Space Indentation (indent_spaces: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `libc/runtime/zipos-open.c` (C) | Magnitude: 246.34 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 162), Pointers & Addressing (pointers: 65), Branches & Conditionals (branch: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `ctl/uninitialized_fill.h` (CPP) | Magnitude: 14.26 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Branches & Conditionals (branch: 2), Defensive Checks (assert/try/guards) (safety: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `libc/intrin/mmap.c` (C) | Magnitude: 1257.2 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 788), Pointers & Addressing (pointers: 316), Structural Keywords (return/def/void/export) (structural_boundaries: 242), Branches & Conditionals (branch: 208)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `libc/runtime/hook.greg.c` (C) | Magnitude: 123.5 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), State Mutation (state_mutation: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Pointers & Addressing (pointers: 23)
- `libc/fmt/conv.h` (C) | Magnitude: 56.28 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Public / Exported Surface (api: 40), Calls & Signatures With Arguments (args: 36), Immutability (const/readonly/final) (immutability_locks: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 8)
- `libc/mem/tinymalloc.inc` (ASSEMBLY) | Magnitude: 198.5 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 115), Pointers & Addressing (pointers: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 41), State Mutation (state_mutation: 39)
- `libc/thread/pthread_cond_signal.c` (C) | Magnitude: 11.24 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 11), Space Indentation (indent_spaces: 10), Imports & Includes (import: 5), Branches & Conditionals (branch: 3)
- `test/libc/fmt/basename_test.c` (C) | Magnitude: 8.4 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Test Assertions (test: 16), Space Indentation (indent_spaces: 12), Function Declarations (func_start: 4), Unreferenced Definitions (unreferenced_by_name: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `libc/calls/ttyname_r.c` (C) | Magnitude: 88.7 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Branches & Conditionals (branch: 19), Imports & Includes (import: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 16)
- `test/posix/pthread_barrier_destroy_test.c` (C) | Magnitude: 32.58 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Branches & Conditionals (branch: 10), Pointers & Addressing (pointers: 10), Process Exit, Eval & Shell Execution (high_risk_execution: 5)
- `libc/sock/socketpair-nt.c` (C) | Magnitude: 82.08 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Imports & Includes (import: 18), State Mutation (state_mutation: 14), Branches & Conditionals (branch: 12)
- `libc/proc/fork-sysv.c` (C) | Magnitude: 30.88 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 7), Inline Assembly (inline_asm: 7)
- `libc/calls/posix_fadvise-nt.c` (C) | Magnitude: 69.18 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Branches & Conditionals (branch: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 12)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `libc/dlopen/stubs.c` -> Churn: **100.0%** | Cog Load: 0.0% | Debt: 99.9999%
- `tool/net/definitions.lua` -> Churn: **83.23%** | Cog Load: 0.0% | Debt: 100.0%

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `libc/intrin/cosmo_futex.c` -> **Severity: 0.237** (Bridge: 0.0024 * Flux: 100.0%)
- `libc/intrin/kprintf.greg.c` -> **Severity: 0.237** (Bridge: 0.0024 * Flux: 100.0%)
- `libc/intrin/sig.c` -> **Severity: 0.193** (Bridge: 0.0019 * Flux: 99.9997%)
- `libc/intrin/pthread_mutex_lock.c` -> **Severity: 0.166** (Bridge: 0.0017 * Flux: 99.8482%)
- `net/turfwar/turfwar.c` -> **Severity: 0.163** (Bridge: 0.0016 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `libc/runtime/runtime.h` -> **Severity: 10.228** (Embedded: 0.1628 * Error Risk: 62.8115%)
- `libc/thread/thread.h` -> **Severity: 8.651** (Embedded: 0.1081 * Error Risk: 80.0%)
- `libc/str/str.h` -> **Severity: 8.622** (Embedded: 0.1635 * Error Risk: 52.7336%)
- `libc/calls/calls.h` -> **Severity: 8.097** (Embedded: 0.1268 * Error Risk: 63.8557%)
- `libc/intrin/kprintf.greg.c` -> **Severity: 7.855** (Embedded: 0.0927 * Error Risk: 84.718%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `libc/runtime/runtime.h` -> **Severity: 1065.2** (Blast Radius: 10.652 * Doc Risk: 100.0%)
- `libc/testlib/testlib.h` -> **Severity: 585.6** (Blast Radius: 5.856 * Doc Risk: 100.0%)
- `tool/plinko/lib/plinko.h` -> **Severity: 319.1** (Blast Radius: 3.191 * Doc Risk: 100.0%)
- `libc/intrin/stracef.greg.c` -> **Severity: 261.9** (Blast Radius: 2.619 * Doc Risk: 100.0%)
- `libc/thread/posixthread.internal.h` -> **Severity: 201.528** (Blast Radius: 2.101 * Doc Risk: 95.92%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1847 literal sites + 847 sites through wrappers = 2694
- **`memory_alloc`:** 1083 literal sites + 18514 sites through wrappers = 19597
- **`panics_and_aborts`:** 1452 literal sites + 99 sites through wrappers = 1551

- `ASSERT_EQ` (macro, memory_alloc, via Assert): 3242 call sites in 203 files -- `libc/testlib/testlib.h`
- `EXPECT_EQ` (macro, memory_alloc, via Assert): 3215 call sites in 184 files -- `libc/testlib/testlib.h`
- `ASSERT_SYS` (macro, memory_alloc, via Assert): 2354 call sites in 121 files -- `libc/testlib/testlib.h`
- `MA_ASSERT` (macro, memory_alloc, via assert): 895 call sites in 1 files -- `dsp/audio/cosmoaudio/miniaudio.h`
- `printf` (function, debug_prints, primitive): 785 call sites in 114 files -- `libc/stdio/printf.c`
- `printf` (function, memory_alloc, via vfprintf): 785 call sites in 114 files -- `libc/stdio/printf.c`
- `EXPECT_SYS` (macro, memory_alloc, via Assert): 587 call sites in 59 files -- `libc/testlib/testlib.h`
- `EXPECT_TRUE` (macro, memory_alloc, via Assert): 534 call sites in 69 files -- `libc/testlib/testlib.h`
- `fputc` (function, memory_alloc, via FLOCKFILE): 377 call sites in 30 files -- `libc/stdio/fputc.c`
- `fprintf` (function, memory_alloc, via FLOCKFILE): 300 call sites in 89 files -- `libc/stdio/fprintf.c`
- `ASSERT_TRUE` (macro, memory_alloc, via Assert): 279 call sites in 51 files -- `libc/testlib/testlib.h`
- `fputs` (function, memory_alloc, via FLOCKFILE): 268 call sites in 38 files -- `libc/stdio/fputs.c`
*(+731 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 65979 call pairs -- scoped 24.6%, unique 33.5%, ambiguous 0.9%, external 41.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 53684 | 17.6% | 39.6% | 0.5% | 42.3% |
| objective-c | 8826 | 62.9% | 2.4% | 0.3% | 34.4% |
| cpp | 2186 | 44.7% | 13.7% | 11.7% | 30.0% |
| lua | 1032 | 22.1% | 28.3% | 0.4% | 49.2% |
| shell | 104 | 6.7% | 0.0% | 0.0% | 93.3% |
| python | 94 | 13.8% | 0.0% | 0.0% | 86.2% |
| assembly | 49 | 38.8% | 46.9% | 8.2% | 6.1% |
| makefile | 4 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 3535 source files by call graph, 1225 headers by include count, 1972 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `libc/intrin/stracef.greg.c` | 283 | 316 | 2094 |
| `libc/calls/close.c` | 207 | 493 | 884 |
| `libc/runtime/exit.c` | 182 | 326 | 121 |
| `libc/intrin/strlen.c` | 177 | 328 | 758 |
| `libc/mem/gc.c` | 171 | 512 | 1984 |

| Header | Files that include it |
|---|---|
| `libc/str/str.h` | 811 |
| `libc/calls/calls.h` | 629 |
| `libc/dce.h` | 610 |
| `libc/errno.h` | 572 |
| `libc/runtime/runtime.h` | 527 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| third_party | 232 | 380 | 0 |
| mbedtls | 20 | 269 | 111 |
| coretext | 9 | 14 | 1 |
| tool | 8 | 9 | 0 |
| glib | 5 | 7 | 4 |
| lz4 | 3 | 14 | 14 |
| zlib | 3 | 12 | 6 |
| demangle_cases.inc | 1 | 1 | 0 |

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
