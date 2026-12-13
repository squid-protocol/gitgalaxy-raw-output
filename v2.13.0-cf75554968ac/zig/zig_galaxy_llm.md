# ARCHITECTURAL_BRIEF: zig
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/ziglang/zig.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 14764 analyzed artifact(s), 2242171 LOC.
- **Load-bearing artifact:** `lib/std/std.zig` -- 1522 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `lib/compiler_rt.zig` -- pulls in 226 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lib/include/arm_neon.h` at magnitude 19082.56 (structural weight, not risk).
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
| Total Artifacts | 20538 |
| Analyzed Artifacts (Scanned) | 14764 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 5774 |
| Total LOC | 2242171 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 71.9% |
| Dominant Lang | CPP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.8663 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1333 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 7.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.4452 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1243 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CPP | 8842 | 1311738 | 59.9% |
| ZIG | 2877 | 766793 | 19.5% |
| C | 2653 | 126504 | 18.0% |
| ASSEMBLY | 311 | 8059 | 2.1% |
| FORTRAN | 24 | 16701 | 0.2% |
| SHELL | 17 | 696 | 0.1% |
| PLAINTEXT | 13 | 0 | 0.1% |
| MARKDOWN | 6 | 0 | 0.0% |
| OBJECTIVE-C | 5 | 770 | 0.0% |
| PYTHON | 5 | 1187 | 0.0% |
| POWERSHELL | 3 | 251 | 0.0% |
| JAVASCRIPT | 2 | 1206 | 0.0% |
| CSS | 2 | 280 | 0.0% |
| JSON | 2 | 12 | 0.0% |
| HTML | 1 | 7789 | 0.0% |
| MAKEFILE | 1 | 185 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 2 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 14762 |
| cp1252 | cp1252-fallback | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 50%, Data / Markup / Trivial 21%, Parameter Forwarders Files 9%, Large Core Modules (2) 4%, State Mutators Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 14743 | 99.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 19 | 0.1% |
| Static: Minified & Vendor Opaque Mass | 2 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 5774*

**Composition by Extension & Reason:**
- `.def`: 2652x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.h`: 1297x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 15x Excluded (Machine-Generated Source Code Signature: 27 LOC), 14x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.c`: 735x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: debug), 1x Excluded (Machine-Generated Source Code Signature: 62 LOC)
- `no_extension`: 143x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 37x Unsupported Format (.undeterminable), 3x Excluded (Binary Format Detected)
- `.zig`: 30x Excluded (ignored directory: Target), 27x Excluded (ignored directory: Build), 16x Excluded (ignored directory: debug)
- `.cpp`: 87x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.input`: 44x Excluded (Unsupported Extension: '.input')
- `.zon`: 34x Excluded: Neighborhood Micro-Mass Limit Exceeded, 1x Excluded (Embedded Hex Payload: 4517 hex tokens in 2703 LOC), 1x Zero-Density Threshold (LOC: 60, Signals: 0)
- `.tar`: 35x Excluded (Explicitly Denied Extension: '.tar')
- `.s`: 25x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 5331 LOC)
- `.in`: 25x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.xz`: 24x Excluded (Explicitly Denied Extension: '.xz')
- `.x`: 23x Excluded (Unsupported Extension: '.x')
- `.ipp`: 11x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.hpp`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 5.9 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 98.4 | 19.7 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 7.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.2 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 8.8 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 10.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 34.9 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 96.5 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 33615 | 2420 | 2 | `lib/std/os/linux.zig` |
| cleanup | 5255 | 541 | 0 | `lib/std/math/big/int_test.zig` |
| guards | 157270 | 4580 | 11 | `test/behavior/x86_64/cast.zig` |
| danger | 54442 | 3870 | 5 | `test/c_abi/main.zig` |
| concurrency | 2567 | 509 | 0 | `src/codegen/riscv64/CodeGen.zig` |
| connectivity | 54834 | 5563 | 4 | `lib/std/c.zig` |
| io | 3403 | 717 | 0 | `lib/libtsan/sanitizer_common/sanitizer_interceptors_ioctl_netbsd.inc` |
| crypto | 0 | 0 | 0 | - |
| ipc | 576 | 214 | 0 | `test/standalone/posix/sigaction.zig` |
| time | 187 | 52 | 0 | `lib/libc/include/any-windows-any/time.h` |
| serialization | 133 | 7 | 0 | `lib/libtsan/sanitizer_common/sanitizer_common_interceptors.inc` |
| regex | 87 | 39 | 0 | `lib/std/crypto/benchmark.zig` |
| events | 753 | 307 | 0 | `lib/libtsan/tsan_rtl.cpp` |
| tests | 10018 | 814 | 0 | `lib/std/zig/parser_test.zig` |
| docs | 70858 | 2119 | 1 | `lib/include/avx2intrin.h` |
| debt | 7887 | 1658 | 1 | `src/codegen/llvm.zig` |
| mutation | 290508 | 5578 | 23 | `lib/include/arm_neon.h` |
| dead_code | 8095 | 2840 | 1 | `lib/include/lasxintrin.h` |
| credential | 27 | 18 | 0 | `lib/std/crypto/scrypt.zig` |
| threat | 436 | 47 | 0 | `lib/std/crypto/siphash.zig` |
| ml_ai | 35722 | 1216 | 0 | `test/behavior/x86_64/cast.zig` |
| ui | 110 | 6 | 0 | `doc/langref.html.in` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `lib/libtsan/sanitizer_common/sanitizer_interceptors_ioctl_netbsd.inc` (Hits: 413)
- `lib/libtsan/sanitizer_common/sanitizer_common_interceptors_ioctl.inc` (Hits: 114)
- `lib/libtsan/sanitizer_common/sanitizer_common_interceptors.inc` (Hits: 110)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **std.zig** (`lib/std/std.zig`) — 1522 inbound connections
2. **types.h** (`lib/libc/include/any-linux-any/linux/types.h`) — 676 inbound connections
3. **builtin.zig** (`lib/std/builtin.zig`) — 549 inbound connections
4. **syscall.h** (`lib/libc/musl/src/internal/syscall.h`) — 299 inbound connections
5. **syscall_ret.c** (`lib/libc/musl/src/internal/syscall_ret.c`) — 240 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **compiler_rt.zig** (`lib/compiler_rt.zig`) — 226 outbound dependencies
2. **sanitizer_platform_limits_netbsd.cpp** (`lib/libtsan/sanitizer_common/sanitizer_platform_limits_netbsd.cpp`) — 201 outbound dependencies
3. **macos-headers.c** (`tools/macos-headers.c`) — 157 outbound dependencies
4. **behavior.zig** (`test/behavior.zig`) — 114 outbound dependencies
5. **immintrin.h** (`lib/include/immintrin.h`) — 110 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `body` **(Many-Argument Workhorses)** (@ `src/codegen/aarch64/Select.zig`) -> Impact: **3032.4** | LOC: 6642
- `main` **(Many-Argument Workhorses)** (@ `stage1/wasm2c.c`) -> Impact: **1191.9** | LOC: 2222
- `parseArgs` **(Many-Argument Workhorses)** (@ `lib/compiler/aro/aro/Driver.zig`) -> Impact: **864.6** | LOC: 567
  * *Intent:* ; /// Process command line arguments, returns true if something was written to std_out.
- `printInstruction` **(Many-Argument Workhorses)** (@ `src/codegen/aarch64/Disassemble.zig`) -> Impact: **610.9** | LOC: 1338
- `ArrayHashMapUnmanaged` **(Many-Argument Workhorses)** (@ `lib/std/array_hash_map.zig`) -> Impact: **593.0** | LOC: 1485
  * *Intent:* /// the (well defined) behavior when mixing insertions and deletions with iteration. /// /// This type does not store an `Allocator` field - the `Allo...
- `parse` **(Many-Argument Workhorses)** (@ `src/link/Wasm/Object.zig`) -> Impact: **592.4** | LOC: 1168
- `iconv` **(Many-Argument Workhorses)** (@ `lib/libc/musl/src/locale/iconv.c`) -> Impact: **552.2** | LOC: 463
- `GetInstructionSize` **(Many-Argument Workhorses)** (@ `lib/libtsan/interception/interception_win.cpp`) -> Impact: **508.5** | LOC: 435
  * *Intent:* // Returns 0 on error.
- `toBitcode` **(Many-Argument Workhorses)** (@ `lib/std/zig/llvm/Builder.zig`) -> Impact: **473.9** | LOC: 1999
- `fromType` **(Many-Argument Workhorses)** (@ `src/codegen/c/Type.zig`) -> Impact: **412.0** | LOC: 1508

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `lib/include` | 209 | 52231.16 | 2.05% | 5.77% |
| `lib/libc/include/any-windows-any` | 1161 | 43925.12 | 2.58% | 3.41% |
| `lib/std` | 69 | 34971.88 | 12.81% | 12.3% |
| `lib/compiler/aro/aro` | 28 | 23229.18 | 21.84% | 7.67% |
| `lib/libtsan/sanitizer_common` | 196 | 18094.43 | 24.15% | 34.58% |
| `src/link` | 17 | 15994.28 | 19.97% | 13.72% |
| `lib/std/zig` | 23 | 14559.48 | 11.16% | 9.07% |
| `lib/libc/include/any-darwin-any/simd` | 16 | 13778.24 | 9.8% | 1.41% |
| `src/codegen/aarch64` | 7 | 13383.66 | 10.92% | 4.47% |
| `lib/libc/musl/src/math` | 222 | 12430.24 | 39.44% | 26.68% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `lib/libc/musl/src/linux/xattr.c` -> **100.0%** Exposure
- `lib/libc/musl/src/stdio/ext.c` -> **100.0%** Exposure
- `lib/libc/musl/src/thread/pthread_attr_get.c` -> **100.0%** Exposure
- `lib/include/arm_acle.h` -> **100.0%** Exposure
- `lib/include/lasxintrin.h` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `lib/libc/freebsd/lib/csu/common/crtbegin.c` -> **100.0%** Exposure
- `lib/libc/freebsd/lib/csu/common/crtend.c` -> **100.0%** Exposure
- `lib/libc/musl/compat/time32/clock_adjtime32.c` -> **100.0%** Exposure
- `lib/libc/musl/ldso/dlstart.c` -> **100.0%** Exposure
- `lib/libc/musl/src/aio/aio.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `lib/include/lasxintrin.h` -> **537** Orphaned Functions | **0** Duplicates
- `lib/include/lsxintrin.h` -> **519** Orphaned Functions | **0** Duplicates
- `lib/include/wasm_simd128.h` -> **272** Orphaned Functions | **0** Duplicates
- `lib/libc/include/any-windows-any/mi.h` -> **202** Orphaned Functions | **0** Duplicates
- `lib/std/c.zig` -> **0** Orphaned Functions | **145** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `lib/std/crypto/Certificate/Bundle.zig` -> **96.4741%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `20` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `25548` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lib/include/arm_neon.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 5.036)
- **Top Global Matches:** file_cluster_17: 5.036, file_cluster_2: 5.761, file_cluster_15: 7.162
- **Magnitude:** 19082.56 | **LOC:** 74048 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 0.146; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.3%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 5242`, Calls & Signatures With Arguments `args: 15570`
* *Risk/State:* State Mutation `state_mutation: 17661`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.146
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.005234
  * `Imports (Out-Degree: 3):` arm_bf16.h, arm_vector_types.h, stdint.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/compiler/aro/aro/Parser.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.612)
- **Top Global Matches:** file_cluster_8: 8.612, file_cluster_6: 9.743, file_cluster_4: 17.852
- **Magnitude:** 7710.74 | **LOC:** 10665 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **19**; blast radius 0.143; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Connectivity (formerly Api Exposure) (48.9%), Guard Balance (formerly Safety Score) (35.5%), Complexity Load (formerly Cognitive Load) (28.2%)
- **Documentation Coverage:** 63.4783% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `castType` **(Many-Argument Workhorses)** (Impact: 390.5)
  * `adjustTypes` **(Many-Argument Workhorses)** (Impact: 312.3)
    * *Intent:* /// Adjust types for binary operation, returns true if the result can and should be evaluated.
  * `coerceExtra` **(Many-Argument Workhorses)** (Impact: 195.9)
  * `unExpr` **(Defensive Guards)** (Impact: 178.0)
    * *Intent:* /// unExpr /// : (compoundLiteral | primaryExpr) suffixExpr* /// | '&&' IDENTIFIER /// | ('&' | '*' ...
  * `decl` **(Defensive Guards)** (Impact: 156.8)
    * *Intent:* // ====== declarations ====== /// decl /// : declSpec (initDeclarator ( ',' initDeclarator)*)? ';' /...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 523 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 1652
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2282`, Structural Keywords (return/def/void/export) `structural_boundaries: 1366`, Calls & Signatures With Arguments `args: 211`, Function Declarations `func_start: 211`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 112`, State Mutation `state_mutation: 606`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 22`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 18`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2341`, Documentation Blocks `doc: 262`, Test Assertions `test: 5`, Resource Cleanup (close/free/dispose) `cleanup: 31`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.143
  * `Betweenness (structural):` 4.4e-05 | `Closeness (structural):` 0.019516
  * `Imports (Out-Degree: 19):` Attribute.zig, Builtins.zig, eval.zig, Compilation.zig, Diagnostics.zig, InitList.zig, Diagnostic.zig, Preprocessor.zig...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `src/codegen/aarch64/Select.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 12.067)
- **Top Global Matches:** file_cluster_6: 12.067, file_cluster_4: 14.751, file_cluster_8: 18.663
- **Magnitude:** 6915.86 | **LOC:** 12572 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 0.055; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (53.1%), Connectivity (formerly Api Exposure) (50.2%), Guard Balance (formerly Safety Score) (38.7%), Complexity Load (formerly Cognitive Load) (25.1%)
- **Documentation Coverage:** 97.0588% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `body` **(Many-Argument Workhorses)** (Impact: 3032.4)
  * `next` **(Many-Argument Workhorses)** (Impact: 278.3)
  * `finish` **(Many-Argument Workhorses)** (Impact: 258.2)
  * `layout` **(Many-Argument Workhorses)** (Impact: 230.3)
    * *Intent:* /// * SP to outgoing stack arguments/locals must only pass through [S] /// * entry/exit SP to prolog...
  * `addOrSubtract` **(Many-Argument Workhorses)** (Impact: 171.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 188 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 754
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2550`, Structural Keywords (return/def/void/export) `structural_boundaries: 1749`, Calls & Signatures With Arguments `args: 132`, Function Declarations `func_start: 129`, Class / Struct Declarations `class_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 864`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 378`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 63`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3034`, Documentation Blocks `doc: 134`, Locks & Synchronization `sync_locks: 15`, Resource Cleanup (close/free/dispose) `cleanup: 138`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.055
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.02278
  * `Imports (Out-Degree: 7):` Air.zig, InternPool.zig, Package.zig, Type.zig, Value.zig, Zcu.zig, codegen.zig, std
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/include/altivec.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.566)
- **Top Global Matches:** file_cluster_15: 7.566, file_cluster_17: 9.074, file_cluster_16: 9.094
- **Magnitude:** 6198.16 | **LOC:** 19365 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **1**; blast radius 0.836; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (66.7%), Guard Balance (formerly Safety Score) (50.5%), Debt Markers (formerly Tech Debt) (9.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `vec_addec` **(Type Conversions)** (Impact: 5.1)
  * `vec_addec` **(Type Conversions)** (Impact: 5.0)
  * `vec_first_match_or_eos_index` **(Compute Cores)** (Impact: 4.6)
    * *Intent:* /* vec_first_match_or_eos_index */
  * `vec_first_match_or_eos_index` **(Compute Cores)** (Impact: 4.4)
  * `vec_first_match_or_eos_index` **(Compute Cores)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 3189`, Calls & Signatures With Arguments `args: 347`, Function Declarations `func_start: 2800`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 130`, FIXME / HACK Markers `fragile_debt: 9`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 126`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 328`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.836
  * `Betweenness (structural):` 7.7e-05 | `Closeness (structural):` 0.012698
  * `Imports (Out-Degree: 2):` stddef.h
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `lib/std/zig/AstGen.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.923)
- **Top Global Matches:** file_cluster_6: 8.923, file_cluster_4: 9.44, file_cluster_12: 15.054
- **Magnitude:** 5988.8 | **LOC:** 14223 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.071; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (62.9%), Guard Balance (formerly Safety Score) (43.0%), Connectivity (formerly Api Exposure) (31.4%), Complexity Load (formerly Cognitive Load) (15.3%)
- **Documentation Coverage:** 74.6575% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `switchExpr` **(Many-Argument Workhorses)** (Impact: 245.1)
  * `switchExprErrUnion` **(Many-Argument Workhorses)** (Impact: 206.1)
  * `whileExpr` **(Many-Argument Workhorses)** (Impact: 186.4)
  * `varDecl` **(Many-Argument Workhorses)** (Impact: 146.3)
  * `assignDestructureMaybeDecls` **(Many-Argument Workhorses)** (Impact: 145.3)
    * *Intent:* /// Handles destructure assignments where the LHS may contain `const` or `var` decls.
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 243 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 888
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1447`, Structural Keywords (return/def/void/export) `structural_boundaries: 1528`, Calls & Signatures With Arguments `args: 246`, Function Declarations `func_start: 241`, Class / Struct Declarations `class_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 347`, State Mutation `state_mutation: 402`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 9`
* *Architecture:* Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1795`, Documentation Blocks `doc: 302`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.071
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.036776
  * `Imports (Out-Degree: 3):` std
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/codegen/llvm.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.01)
- **Top Global Matches:** file_cluster_6: 9.01, file_cluster_4: 9.142, file_cluster_12: 14.846
- **Magnitude:** 5711.08 | **LOC:** 13385 | **CtrlFlow:** 15.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **21**; blast radius 0.077; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (72.8%), Mutation Surface (formerly State Flux) (68.9%), Connectivity (formerly Api Exposure) (42.7%), Guard Balance (formerly Safety Score) (36.4%)
- **Documentation Coverage:** 87.7256% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lowerDebugType` **(Many-Argument Workhorses)** (Impact: 256.7)
  * `updateFunc` **(Many-Argument Workhorses)** (Impact: 193.2)
  * `lowerValue` **(Many-Argument Workhorses)** (Impact: 174.2)
  * `airAssembly` **(Many-Argument Workhorses)** (Impact: 155.3)
  * `emit` **(Many-Argument Workhorses)** (Impact: 140.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 8 instances
* *Mitigated Memory Allocs:* 27 instances
* *Amplified Cascading Flux:* 255 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 908
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1596`, Structural Keywords (return/def/void/export) `structural_boundaries: 1211`, Calls & Signatures With Arguments `args: 264`, Function Declarations `func_start: 257`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 287`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 398`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 786`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 23`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2472`, Documentation Blocks `doc: 146`, Resource Cleanup (close/free/dispose) `cleanup: 87`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.077
  * `Betweenness (structural):` 5.2e-05 | `Closeness (structural):` 0.023226
  * `Imports (Out-Degree: 18):` Air.zig, Compilation.zig, InternPool.zig, Package.zig, Type.zig, Value.zig, Zcu.zig, codegen.zig...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/std/zig/llvm/Builder.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 12.906)
- **Top Global Matches:** file_cluster_12: 12.906, file_cluster_5: 13.618, file_cluster_7: 14.638
- **Magnitude:** 5348.44 | **LOC:** 15173 | **CtrlFlow:** 7.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 0.06; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (83.6%), Guard Balance (formerly Safety Score) (52.4%), Debt Markers (formerly Tech Debt) (26.0%), Mutation Surface (formerly State Flux) (25.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `toBitcode` **(Many-Argument Workhorses)** (Impact: 473.9)
  * `print` **(Many-Argument Workhorses)** (Impact: 231.9)
  * `format` **(Defensive Guards)** (Impact: 77.8)
  * `finish` **(Many-Argument Workhorses)** (Impact: 71.7)
  * `format` **(Many-Argument Workhorses)** (Impact: 68.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 8 instances
* *Amplified Cascading Flux:* 120 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 459
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 997`, Structural Keywords (return/def/void/export) `structural_boundaries: 1048`, Calls & Signatures With Arguments `args: 643`, Function Declarations `func_start: 635`, Class / Struct Declarations `class_start: 238`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 622`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 219`, TODO / Stub Markers `planned_debt: 111`, Duplicated Logic `duplicate_logic: 32`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 733`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1162`, Resource Cleanup (close/free/dispose) `cleanup: 87`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.06
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.027816
  * `Imports (Out-Degree: 7):` std.zig, bitcode_writer.zig, builtin, ir.zig
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/std/c.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 10.951)
- **Top Global Matches:** file_cluster_15: 10.951, file_cluster_12: 11.914, file_cluster_16: 11.998
- **Magnitude:** 5197.22 | **LOC:** 11591 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 0.988; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (76.9%), Guard Balance (formerly Safety Score) (49.3%)
- **Documentation Coverage:** 96.5116% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `versionCheck` **(Compute Cores)** (Impact: 12.2)
    * *Intent:* /// * If not linking libc, returns `false`. /// * If linking musl libc, returns `true`. /// * If lin...
  * `recvfrom` **(Many-Argument Workhorses)** (Impact: 8.3)
  * `recv` **(State Mutators)** (Impact: 7.0)
  * `getdents` **(State Mutators)** (Impact: 6.2)
  * `errno` **(Generic / Templated Code)** (Impact: 4.4)
    * *Intent:* /// Get the errno if rc is -1 and SUCCESS if rc is not -1.
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 531`, Structural Keywords (return/def/void/export) `structural_boundaries: 199`, Calls & Signatures With Arguments `args: 538`, Function Declarations `func_start: 513`, Class / Struct Declarations `class_start: 39`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, Duplicated Logic `duplicate_logic: 145`
* *Architecture:* File & Network I/O `io: 21`, Public / Exported Surface `api: 4056`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 1034`, Locks & Synchronization `sync_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.988
  * `Betweenness (structural):` 6.1e-05 | `Closeness (structural):` 0.054296
  * `Imports (Out-Degree: 10):` builtin, darwin.zig, dragonfly.zig, freebsd.zig, haiku.zig, illumos.zig, netbsd.zig, openbsd.zig...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/libc/include/any-darwin-any/AvailabilityInternalLegacy.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 5.876)
- **Top Global Matches:** file_cluster_17: 5.876, file_cluster_2: 6.924, file_cluster_15: 8.839
- **Magnitude:** 5028.04 | **LOC:** 4347 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 0.891; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.7%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 4927`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.891
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.01077
  * `Imports (Out-Degree: 0):` AvailabilityInternal.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/codegen/aarch64/encoding.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 10.287)
- **Top Global Matches:** file_cluster_12: 10.287, file_cluster_4: 11.284, file_cluster_15: 12.291
- **Magnitude:** 4951.36 | **LOC:** 16598 | **CtrlFlow:** 8.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **2**; blast radius 0.067; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.1%), Debt Markers (formerly Tech Debt) (12.9%)
- **Documentation Coverage:** 46.6187% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encode` **(Compute Cores)** (Impact: 235.7)
  * `decode` **(Compute Cores)** (Impact: 66.4)
  * `parse` **(Defensive Guards)** (Impact: 64.0)
  * `ldr` **(Many-Argument Workhorses)** (Impact: 52.9)
    * *Intent:* /// C6.2.166 LDR (immediate) /// C6.2.167 LDR (literal) /// C6.2.168 LDR (register) /// C7.2.191 LDR...
  * `fmov` **(Many-Argument Workhorses)** (Impact: 51.8)
    * *Intent:* /// C7.2.129 FMOV (vector, immediate) /// C7.2.130 FMOV (register) /// C7.2.131 FMOV (general) /// C...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1101`, Structural Keywords (return/def/void/export) `structural_boundaries: 868`, Calls & Signatures With Arguments `args: 347`, Function Declarations `func_start: 347`, Class / Struct Declarations `class_start: 695`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 418`, State Mutation `state_mutation: 1`, Duplicated Logic `duplicate_logic: 35`
* *Architecture:* Public / Exported Surface `api: 1538`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 370`, Documentation Blocks `doc: 960`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.019141
  * `Imports (Out-Degree: 3):` aarch64.zig, std
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `lib/std/os/linux.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.855)
- **Top Global Matches:** file_cluster_12: 7.855, file_cluster_7: 9.273, file_cluster_5: 10.122
- **Magnitude:** 3996.1 | **LOC:** 9979 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **32**; blast radius 0.134; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (97.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.1%), Concurrency Surface (formerly Concurrency) (12.1%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sigaction` **(Many-Argument Workhorses)** (Impact: 38.4)
  * `fadvise` **(Many-Argument Workhorses)** (Impact: 32.3)
  * `pwrite` **(Type Conversions)** (Impact: 22.1)
  * `pread` **(Type Conversions)** (Impact: 22.0)
  * `copy_file_range` **(Many-Argument Workhorses)** (Impact: 19.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 433`, Structural Keywords (return/def/void/export) `structural_boundaries: 391`, Calls & Signatures With Arguments `args: 286`, Function Declarations `func_start: 280`, Class / Struct Declarations `class_start: 250`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 312`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 59`, TODO / Stub Markers `planned_debt: 8`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 2659`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 1083`, Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.134
  * `Betweenness (structural):` 0.000169 | `Closeness (structural):` 0.036783
  * `Imports (Out-Degree: 31):` dynamic_library.zig, std.zig, builtin, IoUring.zig, aarch64.zig, arm.zig, bpf.zig, hexagon.zig...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/include/vecintrin.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 23.555)
- **Top Global Matches:** file_cluster_15: 23.555, file_cluster_16: 23.916, file_cluster_12: 24.346
- **Magnitude:** 3882.84 | **LOC:** 12869 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.042; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.2%), Connectivity (formerly Api Exposure) (50.0%), Debt Markers (formerly Tech Debt) (9.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `t` **(Compute Cores)** (Impact: 25.0)
  * `t` **(Type Conversions)** (Impact: 3.3)
  * `t` **(Type Conversions)** (Impact: 3.3)
  * `t` **(I/O & Config Routines)** (Impact: 3.3)
  * `t` **(I/O & Config Routines)** (Impact: 3.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 3533`, Calls & Signatures With Arguments `args: 135`, Function Declarations `func_start: 1763`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 47`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* Public / Exported Surface `api: 63`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 128`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 6.8e-05
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/codegen/c.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.146)
- **Top Global Matches:** file_cluster_4: 8.146, file_cluster_12: 11.665, file_cluster_6: 11.924
- **Magnitude:** 3603.74 | **LOC:** 8433 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 0.048; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (61.3%), Mutation Surface (formerly State Flux) (21.5%), Guard Balance (formerly Safety Score) (20.5%), Complexity Load (formerly Cognitive Load) (12.2%)
- **Documentation Coverage:** 95.4198% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `renderValue` **(Many-Argument Workhorses)** (Impact: 280.2)
  * `renderUndefValue` **(Many-Argument Workhorses)** (Impact: 156.4)
  * `airAsm` **(Defensive Guards)** (Impact: 148.2)
  * `airCall` **(Defensive Guards)** (Impact: 94.0)
  * `airReduce` **(Defensive Guards)** (Impact: 74.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Mitigated Memory Allocs:* 11 instances
* *Amplified Cascading Flux:* 60 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 203
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1071`, Structural Keywords (return/def/void/export) `structural_boundaries: 572`, Calls & Signatures With Arguments `args: 234`, Function Declarations `func_start: 229`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 173`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 83`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 65`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2841`, Documentation Blocks `doc: 94`, Resource Cleanup (close/free/dispose) `cleanup: 37`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.048
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.022983
  * `Imports (Out-Degree: 11):` Air.zig, Compilation.zig, InternPool.zig, Module.zig, Type.zig, Value.zig, Zcu.zig, codegen.zig...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/codegen/riscv64/CodeGen.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.729)
- **Top Global Matches:** file_cluster_4: 9.729, file_cluster_12: 11.348, file_cluster_7: 13.377
- **Magnitude:** 3589.72 | **LOC:** 8501 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **21**; blast radius 0.064; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (41.3%), Guard Balance (formerly Safety Score) (39.7%), Mutation Surface (formerly State Flux) (23.5%), Complexity Load (formerly Cognitive Load) (10.2%)
- **Documentation Coverage:** 92.0635% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `airAsm` **(Many-Argument Workhorses)** (Impact: 311.6)
  * `genBinOp` **(Many-Argument Workhorses)** (Impact: 245.3)
    * *Intent:* /// Does the same thing as binOp however is meant to be used internally to the backend. /// /// The ...
  * `airAtomicRmw` **(Defensive Guards)** (Impact: 97.1)
  * `genSetReg` **(Many-Argument Workhorses)** (Impact: 95.3)
    * *Intent:* /// Sets the value of `src_mcv` into `reg`. Assumes you have a lock on it.
  * `genCall` **(Many-Argument Workhorses)** (Impact: 83.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 12 instances
* *Mitigated Memory Allocs:* 8 instances
* *Amplified Cascading Flux:* 60 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 218
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1161`, Structural Keywords (return/def/void/export) `structural_boundaries: 859`, Calls & Signatures With Arguments `args: 235`, Function Declarations `func_start: 234`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 254`, Process Exit, Eval & Shell Execution `high_risk_execution: 14`, State Mutation `state_mutation: 98`, TODO / Stub Markers `planned_debt: 21`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1242`, Documentation Blocks `doc: 74`, Locks & Synchronization `sync_locks: 110`, Resource Cleanup (close/free/dispose) `cleanup: 39`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.064
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.022963
  * `Imports (Out-Degree: 19):` Air.zig, Compilation.zig, InternPool.zig, Package.zig, Type.zig, Value.zig, Zcu.zig, codegen.zig...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/libc/musl/src/regex/regcomp.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.902)
- **Top Global Matches:** file_cluster_8: 5.902, file_cluster_6: 16.763, file_cluster_3: 19.886
- **Magnitude:** 3411.18 | **LOC:** 2954 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.03; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.6%), Complexity Load (formerly Cognitive Load) (84.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tre_add_tags` **(Many-Argument Workhorses)** (Impact: 202.3)
    * *Intent:* /* Adds tags to appropriate locations in the parse tree in `tree', so that subexpressions marked for...
  * `tre_expand_ast` **(Many-Argument Workhorses)** (Impact: 117.0)
    * *Intent:* /* Expands each iteration node that has a finite nonzero minimum or maximum iteration count to a cat...
  * `parse_atom` **(Many-Argument Workhorses)** (Impact: 113.3)
    * *Intent:* */
  * `tre_parse` **(Compute Cores)** (Impact: 102.5)
  * `tre_compute_nfl` **(Many-Argument Workhorses)** (Impact: 95.2)
    * *Intent:* /* Computes and fills in the fields `nullable', `firstpos', and `lastpos' for the nodes of the AST `...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 645 instances
* *State Mutation (weighted view):* 1984
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 469`, Structural Keywords (return/def/void/export) `structural_boundaries: 276`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 694`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Test Assertions `test: 11`, Immutability (const/readonly/final) `immutability_locks: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.03
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` assert.h, ctype.h, limits.h, regex.h, stdint.h, stdlib.h, string.h, tre.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/libc/include/any-darwin-any/simd/matrix.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.525)
- **Top Global Matches:** file_cluster_15: 6.525, file_cluster_11: 7.859, file_cluster_17: 8.249
- **Magnitude:** 3299.46 | **LOC:** 2866 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.038; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.2%), Guard Balance (formerly Safety Score) (67.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `simd_mul` **(Compute Cores)** (Impact: 3.5)
  * `simd_mul` **(Compute Cores)** (Impact: 3.5)
  * `simd_mul` **(Compute Cores)** (Impact: 3.5)
  * `simd_mul` **(Compute Cores)** (Impact: 3.5)
  * `simd_mul` **(Compute Cores)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 162 instances
* *State Mutation (weighted view):* 1003
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 1147`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 1137`
* *Risk/State:* State Mutation `state_mutation: 679`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 936`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.038
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 9e-05
  * `Imports (Out-Degree: 9):` base.h, extern.h, geometry.h, logic.h, matrix_types.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/codegen/wasm/CodeGen.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.866)
- **Top Global Matches:** file_cluster_4: 11.866, file_cluster_12: 13.513, file_cluster_7: 14.34
- **Magnitude:** 3190.9 | **LOC:** 7584 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 0.042; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (41.3%), Guard Balance (formerly Safety Score) (36.4%), Mutation Surface (formerly State Flux) (15.2%), Debt Markers (formerly Tech Debt) (8.5%)
- **Documentation Coverage:** 69.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buildOpcode` **(Compute Cores)** (Impact: 230.7)
    * *Intent:* /// TODO: deprecated, should be split up per tag.
  * `airAtomicRmw` **(Defensive Guards)** (Impact: 79.7)
  * `airSwitchBr` **(Defensive Guards)** (Impact: 78.3)
  * `airCall` **(Defensive Guards)** (Impact: 63.1)
  * `memcpy` **(Many-Argument Workhorses)** (Impact: 58.9)
    * *Intent:* /// Performs a copy of bytes for a given type. Copying all bytes /// from rhs to lhs.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 30 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1074`, Structural Keywords (return/def/void/export) `structural_boundaries: 1112`, Calls & Signatures With Arguments `args: 204`, Function Declarations `func_start: 203`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 426`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 46`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 15`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1545`, Documentation Blocks `doc: 219`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 72`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.022947
  * `Imports (Out-Degree: 11):` Air.zig, Compilation.zig, InternPool.zig, Type.zig, Value.zig, Zcu.zig, codegen.zig, abi.zig...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/libc/include/any-windows-any/strsafe.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.624)
- **Top Global Matches:** file_cluster_6: 6.624, file_cluster_4: 8.698, file_cluster_15: 16.081
- **Magnitude:** 3158.82 | **LOC:** 1931 | **CtrlFlow:** 32.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 0.04; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `StringCopyNExWorkerA` **(Many-Argument Workhorses)** (Impact: 108.5)
  * `StringCopyNExWorkerW` **(Many-Argument Workhorses)** (Impact: 108.5)
  * `StringCatNExWorkerA` **(Many-Argument Workhorses)** (Impact: 105.2)
  * `StringCatNExWorkerW` **(Many-Argument Workhorses)** (Impact: 105.2)
  * `StringVPrintfExWorkerA` **(Many-Argument Workhorses)** (Impact: 102.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 429 instances
* *State Mutation (weighted view):* 1287
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 496`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 287`, Function Declarations `func_start: 84`
* *Risk/State:* State Mutation `state_mutation: 429`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.04
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.000216
  * `Imports (Out-Degree: 8):` _mingw_unicode.h, specstrings.h, stdarg.h, stdio.h, string.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/std/Io/Threaded.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.44)
- **Top Global Matches:** file_cluster_4: 11.44, file_cluster_12: 11.689, file_cluster_7: 12.054
- **Magnitude:** 3150.04 | **LOC:** 6260 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 0.097; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (71.6%), Mutation Surface (formerly State Flux) (66.3%), Connectivity (formerly Api Exposure) (45.1%), Concurrency Surface (formerly Concurrency) (21.0%)
- **Documentation Coverage:** 91.453% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `netLookupFallible` **(Many-Argument Workhorses)** (Impact: 117.0)
  * `lookupDns` **(Many-Argument Workhorses)** (Impact: 109.8)
  * `netReceivePosix` **(Many-Argument Workhorses)** (Impact: 72.6)
  * `dirOpenFilePosix` **(Many-Argument Workhorses)** (Impact: 71.3)
  * `dirCreateFilePosix` **(Many-Argument Workhorses)** (Impact: 66.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 15 instances
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 122 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 10
* *Async & Concurrency (weighted view):* 118
* *State Mutation (weighted view):* 416
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 913`, Structural Keywords (return/def/void/export) `structural_boundaries: 1613`, Calls & Signatures With Arguments `args: 191`, Function Declarations `func_start: 188`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 440`, Process Exit, Eval & Shell Execution `high_risk_execution: 25`, State Mutation `state_mutation: 172`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 7`
* *Architecture:* File & Network I/O `io: 49`, Public / Exported Surface `api: 31`, Async & Concurrency `concurrency: 53`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 628`, Documentation Blocks `doc: 84`, Locks & Synchronization `sync_locks: 48`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.097
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.036762
  * `Imports (Out-Degree: 3):` std.zig, test.zig, builtin
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/include/avx512vlintrin.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.625)
- **Top Global Matches:** file_cluster_12: 7.625, file_cluster_15: 7.758, file_cluster_17: 8.292
- **Magnitude:** 3104.8 | **LOC:** 8438 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 0.036; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (84.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_mm_mask_fmadd_pd` **(Parameter Forwarders)** (Impact: 2.7)
  * `_mm_mask3_fmadd_pd` **(Parameter Forwarders)** (Impact: 2.7)
  * `_mm_maskz_fmadd_pd` **(Parameter Forwarders)** (Impact: 2.7)
  * `_mm_mask_fmsub_pd` **(Parameter Forwarders)** (Impact: 2.7)
  * `_mm_maskz_fmsub_pd` **(Parameter Forwarders)** (Impact: 2.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1103`, Calls & Signatures With Arguments `args: 234`, Function Declarations `func_start: 918`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 94`, State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 845`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 128`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.036
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.01269
  * `Imports (Out-Degree: 5):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/std/posix.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.806)
- **Top Global Matches:** file_cluster_7: 9.806, file_cluster_12: 10.419, file_cluster_5: 11.314
- **Magnitude:** 3003.9 | **LOC:** 6673 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.988; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (79.3%), Concurrency Surface (formerly Concurrency) (12.2%)
- **Documentation Coverage:** 36.3636% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `copy_file_range` **(Many-Argument Workhorses)** (Impact: 44.8)
    * *Intent:* /// /// If `fd_in` and `fd_out` are the same, source and target ranges must not overlap. /// The fil...
  * `ptrace` **(Many-Argument Workhorses)** (Impact: 43.2)
  * `dl_iterate_phdr` **(Defensive Guards)** (Impact: 39.5)
  * `fchmodat2` **(Many-Argument Workhorses)** (Impact: 38.5)
  * `setSockFlags` **(Defensive Guards)** (Impact: 34.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 14 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 936`, Structural Keywords (return/def/void/export) `structural_boundaries: 2186`, Calls & Signatures With Arguments `args: 204`, Function Declarations `func_start: 204`, Class / Struct Declarations `class_start: 96`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 591`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 14`, TODO / Stub Markers `planned_debt: 12`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* File & Network I/O `io: 22`, Public / Exported Surface `api: 460`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 338`, Documentation Blocks `doc: 874`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.988
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.054296
  * `Imports (Out-Degree: 6):` builtin, dynamic_library.zig, test.zig, root, std.zig
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/libc/include/any-darwin-any/simd/vector_make.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 13.771)
- **Top Global Matches:** file_cluster_15: 13.771, file_cluster_0: 13.891, file_cluster_16: 14.513
- **Magnitude:** 2984.62 | **LOC:** 8760 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **4**; blast radius 0.179; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.0%), Complexity Load (formerly Cognitive Load) (49.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make` **(Compute Cores)** (Impact: 179.0)
    * *Intent:* /*! @abstract Templated make function based on return type and argument * type. */...
  * `make_undef` **(Compute Cores)** (Impact: 179.0)
    * *Intent:* /*! @abstract Templated make_undef function based on return type and * argument type. */...
  * `simd_make_char4` **(Parameter Forwarders)** (Impact: 2.6)
    * *Intent:* /*! @abstract Concatenates `x`, `y`, `z` and `w` to form a vector of four * 8-bit signed (twos-compl...
  * `simd_make_uchar4` **(Parameter Forwarders)** (Impact: 2.6)
    * *Intent:* /*! @abstract Concatenates `x`, `y`, `z` and `w` to form a vector of four * 8-bit unsigned integers....
  * `simd_make_short4` **(Parameter Forwarders)** (Impact: 2.6)
    * *Intent:* /*! @abstract Concatenates `x`, `y`, `z` and `w` to form a vector of four * 16-bit signed (twos-comp...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 242`, Structural Keywords (return/def/void/export) `structural_boundaries: 2863`, Calls & Signatures With Arguments `args: 328`, Function Declarations `func_start: 996`, Class / Struct Declarations `class_start: 142`
* *Risk/State:* State Mutation `state_mutation: 748`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 194`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.179
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.005953
  * `Imports (Out-Degree: 2):` packed.h, vector_types.h, stddef.h, tuple
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/link/Dwarf.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.61)
- **Top Global Matches:** file_cluster_4: 10.61, file_cluster_12: 11.898, file_cluster_5: 12.579
- **Magnitude:** 2926.78 | **LOC:** 6450 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **13**; blast radius 0.069; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (64.1%), Mutation Surface (formerly State Flux) (45.4%), Guard Balance (formerly Safety Score) (39.9%), Complexity Load (formerly Cognitive Load) (17.9%)
- **Documentation Coverage:** 98.5507% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateComptimeNavInner` **(Many-Argument Workhorses)** (Impact: 236.4)
  * `updateLazyType` **(Many-Argument Workhorses)** (Impact: 216.6)
  * `updateLazyValue` **(Many-Argument Workhorses)** (Impact: 185.0)
  * `updateContainerTypeWriterError` **(Many-Argument Workhorses)** (Impact: 184.8)
  * `initWipNavInner` **(Many-Argument Workhorses)** (Impact: 125.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 90 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 341
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 865`, Structural Keywords (return/def/void/export) `structural_boundaries: 446`, Calls & Signatures With Arguments `args: 162`, Function Declarations `func_start: 162`, Class / Struct Declarations `class_start: 40`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 374`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 161`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 52`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1360`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 60`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.069
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.023046
  * `Imports (Out-Degree: 12):` InternPool.zig, Package.zig, Type.zig, Value.zig, Zcu.zig, codegen.zig, bits.zig, dev.zig...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/link/MachO.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.352)
- **Top Global Matches:** file_cluster_12: 8.352, file_cluster_4: 9.049, file_cluster_15: 10.827
- **Magnitude:** 2784.02 | **LOC:** 5436 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **37**; blast radius 0.438; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (97.3%), Mutation Surface (formerly State Flux) (91.4%), Guard Balance (formerly Safety Score) (40.8%), Complexity Load (formerly Cognitive Load) (20.2%)
- **Documentation Coverage:** 94.6237% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `flush` **(Many-Argument Workhorses)** (Impact: 166.3)
  * `dumpArgv` **(Defensive Guards)** (Impact: 108.6)
    * *Intent:* /// --verbose-link output
  * `parseDependentDylibs` **(Defensive Guards)** (Impact: 64.7)
  * `initSyntheticSections` **(Defensive Guards)** (Impact: 46.2)
  * `calcSectionSizes` **(Defensive Guards)** (Impact: 40.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 143 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 530
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 775`, Structural Keywords (return/def/void/export) `structural_boundaries: 580`, Calls & Signatures With Arguments `args: 231`, Function Declarations `func_start: 231`, Class / Struct Declarations `class_start: 44`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 124`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 244`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 38`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 162`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 864`, Documentation Blocks `doc: 183`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 76`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.438
  * `Betweenness (structural):` 0.001176 | `Closeness (structural):` 0.03738
  * `Imports (Out-Degree: 37):` Compilation.zig, InternPool.zig, Value.zig, Zcu.zig, codegen.zig, dev.zig, link.zig, target.zig...
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `lib/include/avx512fintrin.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.294)
- **Top Global Matches:** file_cluster_15: 7.294, file_cluster_17: 7.855, file_cluster_12: 8.306
- **Magnitude:** 2746.46 | **LOC:** 9788 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 0.139; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (80.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.1%), Mutation Surface (formerly State Flux) (8.5%)
- **Documentation Coverage:** 99.0753% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_mm512_set_epi8` **(Many-Argument Workhorses)** (Impact: 9.2)
  * `_mm512_set_epi16` **(Many-Argument Workhorses)** (Impact: 6.4)
  * `_mm512_set_epi32` **(Many-Argument Workhorses)** (Impact: 4.6)
  * `_mm512_set_ps` **(Many-Argument Workhorses)** (Impact: 4.6)
  * `_mm512_set_epi64` **(Parameter Forwarders)** (Impact: 3.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 997`, Calls & Signatures With Arguments `args: 575`, Function Declarations `func_start: 838`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 56`, State Mutation `state_mutation: 53`
* *Architecture:* Public / Exported Surface `api: 676`
* *Defense:* Documentation Blocks `doc: 222`, Immutability (const/readonly/final) `immutability_locks: 97`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.139
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.013477
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `test/behavior/wrapping_arithmetic.zig` (ZIG) | Magnitude: 17.28 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Defensive Checks (assert/try/guards) (safety: 57), Variable Declarations (core_var_decl: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 10)
- `test/behavior/generics.zig` (ZIG) | Magnitude: 196.28 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 425), Structural Keywords (return/def/void/export) (structural_boundaries: 98), Variable Declarations (core_var_decl: 93), Calls & Signatures With Arguments (args: 74)
- `doc/langref/test_structs.zig` (ZIG) | Magnitude: 15.0 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Variable Declarations (core_var_decl: 16), Math & Scientific Calls (scientific: 11), Defensive Checks (assert/try/guards) (safety: 9)
- `test/cases/compile_errors/packed_struct_with_fields_of_not_allowed_types.zig` (ZIG) | Magnitude: 32.46 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Variable Declarations (core_var_decl: 17), Short Names (design_short_vars: 17), Calls & Signatures With Arguments (args: 16)
- `lib/std/sort.zig` (ZIG) | Magnitude: 276.8 | Delta: **0.152** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 668), Defensive Checks (assert/try/guards) (safety: 143), Documentation Blocks (doc: 114), Explicit Casts & Conversions (explicit_casts: 98)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `lib/libc/musl/src/process/_Fork.c` (C) | Magnitude: 35.5 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 21), State Mutation (state_mutation: 9), Imports & Includes (import: 8), Pointers & Addressing (pointers: 8)
- `lib/libc/musl/arch/powerpc/pthread_arch.h` (CPP) | Magnitude: 2.52 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 5), Preprocessor Directives & Macros (macros: 5), Tab Indentation (indent_tabs: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `lib/libc/musl/arch/powerpc64/pthread_arch.h` (CPP) | Magnitude: 2.52 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 5), Preprocessor Directives & Macros (macros: 5), Tab Indentation (indent_tabs: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `lib/libc/musl/src/thread/m68k/syscall_cp.s` (ASSEMBLY) | Magnitude: 10.12 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 11), Function Declarations (func_start: 4), Public / Exported Surface (api: 4), Branches & Conditionals (branch: 1)
- `lib/libc/include/generic-netbsd/sparc/mcontext.h` (CPP) | Magnitude: 4.74 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 50), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 39), Tab Indentation (indent_tabs: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `lib/libc/include/any-windows-any/shappmgr.h` (CPP) | Magnitude: 39.68 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 205), Space Indentation (indent_spaces: 175), Calls & Signatures With Arguments (args: 141), Structural Keywords (return/def/void/export) (structural_boundaries: 85)
- `lib/libc/include/x86-freebsd-none/machine/pmap_pae.h` (CPP) | Magnitude: 17.84 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 24), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 20), Tab Indentation (indent_tabs: 7), Pointers & Addressing (pointers: 6)
- `lib/libc/include/generic-netbsd/sys/lwp.h` (CPP) | Magnitude: 79.72 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 171), Structural Keywords (return/def/void/export) (structural_boundaries: 118), Pointers & Addressing (pointers: 107), Preprocessor Directives & Macros (macros: 80)
- `lib/libc/include/any-darwin-any/malloc/_platform.h` (CPP) | Magnitude: 15.94 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 11), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 3)
- `lib/libc/include/generic-freebsd/db.h` (CPP) | Magnitude: 17.72 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 55), Preprocessor Directives & Macros (macros: 46), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `lib/compiler_rt/popcountdi2_test.zig` (ZIG) | Magnitude: 8.52 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Explicit Casts & Conversions (explicit_casts: 15), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 10)
- `lib/compiler_rt/popcountsi2_test.zig` (ZIG) | Magnitude: 8.52 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Explicit Casts & Conversions (explicit_casts: 15), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 10)
- `lib/compiler_rt/popcountti2_test.zig` (ZIG) | Magnitude: 8.52 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Explicit Casts & Conversions (explicit_casts: 15), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 10)
- `lib/std/crypto/test.zig` (ZIG) | Magnitude: 0.12 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Defensive Checks (assert/try/guards) (safety: 3), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 3)
- `lib/libc/include/generic-freebsd/sys/systm.h` (CPP) | Magnitude: 39.38 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 257), Pointers & Addressing (pointers: 198), Calls & Signatures With Arguments (args: 167), Preprocessor Directives & Macros (macros: 97)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `lib/include/avx512ifmavlintrin.h` (CPP) | Magnitude: 30.48 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Preprocessor Directives & Macros (macros: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Function Declarations (func_start: 8)
- `lib/libc/musl/src/signal/sigfillset.c` (C) | Magnitude: 24.34 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 9), Pointers & Addressing (pointers: 7), State Mutation (state_mutation: 6), Preprocessor Directives & Macros (macros: 3)
- `lib/libc/include/generic-freebsd/net/ifq.h` (CPP) | Magnitude: 61.88 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 165), Pointers & Addressing (pointers: 132), Structural Keywords (return/def/void/export) (structural_boundaries: 102), Preprocessor Directives & Macros (macros: 47)
- `lib/libc/musl/src/math/x32/expl.s` (ASSEMBLY) | Magnitude: 11.3 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Math & Scientific Calls (scientific: 7), Calls & Signatures With Arguments (args: 6)
- `lib/libc/include/generic-netbsd/arm/armreg.h` (CPP) | Magnitude: 118.78 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 476), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 467), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Tab Indentation (indent_tabs: 65)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `lib/libc/musl/src/ctype/iswspace.c` (C) | Magnitude: 7.54 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `lib/libc/musl/src/thread/pthread_self.c` (C) | Magnitude: 1.36 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Imports & Includes (import: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Function Declarations (func_start: 1), Private Scope (private/static/_name) (encapsulation: 1)
- `lib/libc/musl/src/mman/munmap.c` (C) | Magnitude: 4.3 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 2), Imports & Includes (import: 2)
- `lib/libc/musl/src/math/asin.c` (C) | Magnitude: 45.7 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 35), Variable Declarations (core_var_decl: 22), snake_case Names (design_snake_case: 12), State Mutation (state_mutation: 11)
- `lib/libc/musl/src/thread/pthread_getspecific.c` (C) | Magnitude: 1.88 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Pointers & Addressing (pointers: 3), Imports & Includes (import: 2), Tab Indentation (indent_tabs: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `lib/libc/include/powerpc-linux-any/asm/stat.h` (C) | Magnitude: 19.38 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 51), Preprocessor Directives & Macros (macros: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Class / Struct Declarations (class_start: 3)
- `lib/libc/include/any-windows-any/tcguid.h` (CPP) | Magnitude: 15.44 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 16), Space Indentation (indent_spaces: 16), Preprocessor Directives & Macros (macros: 2), Documentation Blocks (doc: 1)
- `lib/libc/include/powerpc-linux-musl/bits/shm.h` (CPP) | Magnitude: 15.54 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Class / Struct Declarations (class_start: 4), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 1)
- `lib/libc/musl/arch/powerpc/bits/shm.h` (CPP) | Magnitude: 15.54 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Class / Struct Declarations (class_start: 4), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 1)
- `lib/libc/include/any-linux-any/linux/hw_breakpoint.h` (CPP) | Magnitude: 15.42 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 14), Variable Declarations (core_var_decl: 14), UPPER_CASE Names (design_upper_case: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `lib/libc/include/generic-glibc/sys/asm.h` (CPP) | Magnitude: 23.14 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 96), Preprocessor Directives & Macros (macros: 64), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 11), Space Indentation (indent_spaces: 5)
- `lib/libc/glibc/sysdeps/generic/libc-symver.h` (CPP) | Magnitude: 15.84 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Preprocessor Directives & Macros (macros: 6), Inline Assembly (inline_asm: 3), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 1)
- `lib/libc/include/any-windows-any/tabflicks.h` (CPP) | Magnitude: 21.2 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Variable Declarations (core_var_decl: 23), UPPER_CASE Names (design_upper_case: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 14)
- `lib/libc/include/any-windows-any/casetup.h` (CPP) | Magnitude: 17.94 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Variable Declarations (core_var_decl: 32), UPPER_CASE Names (design_upper_case: 32), Long Names (design_long_vars: 28)
- `lib/libc/include/any-windows-any/bdatypes.h` (CPP) | Magnitude: 41.66 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 455), Structural Keywords (return/def/void/export) (structural_boundaries: 207), Variable Declarations (core_var_decl: 133), UPPER_CASE Names (design_upper_case: 124)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/link/Elf/file.zig` (ZIG) | Magnitude: 286.82 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 245), Branches & Conditionals (branch: 74), Defensive Checks (assert/try/guards) (safety: 54), Variable Declarations (core_var_decl: 54)
- `src/link/Elf/ZigObject.zig` (ZIG) | Magnitude: 1652.72 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1928), Variable Declarations (core_var_decl: 484), snake_case Names (design_snake_case: 443), Branches & Conditionals (branch: 379)
- `lib/std/Progress.zig` (ZIG) | Magnitude: 974.7 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1059), Variable Declarations (core_var_decl: 239), Branches & Conditionals (branch: 230), snake_case Names (design_snake_case: 203)
- `src/link/SpirV/BinaryModule.zig` (ZIG) | Magnitude: 286.62 | Delta: **0.14** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 326), Variable Declarations (core_var_decl: 73), snake_case Names (design_snake_case: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 58)
- `src/link/Elf/SharedObject.zig` (ZIG) | Magnitude: 347.48 | Delta: **0.177** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 386), Variable Declarations (core_var_decl: 113), snake_case Names (design_snake_case: 100), Structural Keywords (return/def/void/export) (structural_boundaries: 94)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `lib/std/math/cosh.zig` (ZIG) | Magnitude: 24.48 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Math & Scientific Calls (scientific: 34), Defensive Checks (assert/try/guards) (safety: 28), Variable Declarations (core_var_decl: 21)
- `test/behavior/bit_shifting.zig` (ZIG) | Magnitude: 66.78 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 131), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Defensive Checks (assert/try/guards) (safety: 30), Variable Declarations (core_var_decl: 27)
- `lib/compiler_rt/fmax.zig` (ZIG) | Magnitude: 46.88 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Math & Scientific Calls (scientific: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Public / Exported Surface (api: 14)
- `lib/compiler_rt/fmin.zig` (ZIG) | Magnitude: 46.88 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Math & Scientific Calls (scientific: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Public / Exported Surface (api: 14)
- `src/libs/mingw/implib.zig` (ZIG) | Magnitude: 370.5 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 857), Defensive Checks (assert/try/guards) (safety: 190), Structural Keywords (return/def/void/export) (structural_boundaries: 133), Variable Declarations (core_var_decl: 118)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `lib/std/zip.zig` (ZIG) | Magnitude: 362.62 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 508), Structural Keywords (return/def/void/export) (structural_boundaries: 106), Branches & Conditionals (branch: 102), Variable Declarations (core_var_decl: 96)
- `src/zig_llvm.cpp` (CPP) | Magnitude: 408.44 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 324), Pointers & Addressing (pointers: 87), Branches & Conditionals (branch: 77), State Mutation (state_mutation: 61)
- `src/codegen/wasm/Emit.zig` (ZIG) | Magnitude: 218.1 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 898), Error Exits (raise/throw/abort) (panics_and_aborts: 248), Process Exit, Eval & Shell Execution (high_risk_execution: 239), Variable Declarations (core_var_decl: 59)
- `src/codegen/llvm.zig` (ZIG) | Magnitude: 5711.08 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11225), Variable Declarations (core_var_decl: 3026), snake_case Names (design_snake_case: 2823), Defensive Checks (assert/try/guards) (safety: 2472)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `lib/libc/include/generic-netbsd/netinet/ip_scan.h` (CPP) | Magnitude: 16.56 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 33), Preprocessor Directives & Macros (macros: 27), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 22), Tab Indentation (indent_tabs: 22)
- `lib/libtsan/sanitizer_common/sanitizer_unwind_fuchsia.cpp` (CPP) | Magnitude: 16.1 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Pointers & Addressing (pointers: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 5)
- `lib/libc/include/wasm-wasi-musl/bits/alltypes.h` (CPP) | Magnitude: 22.1 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 266), Calls & Signatures With Arguments (args: 170), Structural Keywords (return/def/void/export) (structural_boundaries: 104), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 92)
- `lib/libc/include/generic-netbsd/netinet/tcp_debug.h` (CPP) | Magnitude: 15.78 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 16), Preprocessor Directives & Macros (macros: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 7)
- `lib/libc/include/generic-freebsd/cam/cam_iosched.h` (CPP) | Magnitude: 6.04 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 65), Pointers & Addressing (pointers: 34), Calls & Signatures With Arguments (args: 26), Class / Struct Declarations (class_start: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/introspect.zig` (ZIG) | Magnitude: 95.48 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 134), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Variable Declarations (core_var_decl: 39), Defensive Checks (assert/try/guards) (safety: 38)
- `lib/libc/musl/src/math/sincosl.c` (C) | Magnitude: 82.92 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 45), Pointers & Addressing (pointers: 22), Math & Scientific Calls (scientific: 20), State Mutation (state_mutation: 19)
- `lib/libc/musl/src/string/stpcpy.c` (C) | Magnitude: 48.8 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 18), State Mutation (state_mutation: 12), Tab Indentation (indent_tabs: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 9)
- `lib/libc/musl/src/env/unsetenv.c` (C) | Magnitude: 37.92 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 17), Pointers & Addressing (pointers: 10), Branches & Conditionals (branch: 8), State Mutation (state_mutation: 6)
- `lib/libtsan/sanitizer_common/sanitizer_procmaps_solaris.cpp` (CPP) | Magnitude: 65.52 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Pointers & Addressing (pointers: 36), State Mutation (state_mutation: 16), Branches & Conditionals (branch: 12)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/link/MachO.zig` -> **Severity: 0.107** (Bridge: 0.0012 * Flux: 91.3539%)
- `lib/libtsan/sanitizer_common/sanitizer_linux.cpp` -> **Severity: 0.048** (Bridge: 0.0005 * Flux: 92.5502%)
- `lib/libtsan/sanitizer_common/sanitizer_mac.cpp` -> **Severity: 0.046** (Bridge: 0.0005 * Flux: 98.6328%)
- `lib/libtsan/tsan_interceptors_posix.cpp` -> **Severity: 0.039** (Bridge: 0.0006 * Flux: 66.953%)
- `lib/libc/musl/src/aio/aio.c` -> **Severity: 0.019** (Bridge: 0.0002 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lib/std/Random.zig` -> **Severity: 4.344** (Embedded: 0.0543 * Error Risk: 80.0%)
- `lib/std/leb128.zig` -> **Severity: 4.344** (Embedded: 0.0543 * Error Risk: 80.0%)
- `lib/std/os.zig` -> **Severity: 4.344** (Embedded: 0.0543 * Error Risk: 80.0%)
- `lib/std/posix.zig` -> **Severity: 4.344** (Embedded: 0.0543 * Error Risk: 80.0%)
- `lib/std/Thread.zig` -> **Severity: 3.905** (Embedded: 0.0543 * Error Risk: 71.9122%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib/libc/musl/src/internal/syscall.h` -> **Severity: 1013.2** (Blast Radius: 10.132 * Doc Risk: 100.0%)
- `lib/std/builtin.zig` -> **Severity: 825.133** (Blast Radius: 24.754 * Doc Risk: 33.3333%)
- `lib/std/Target.zig` -> **Severity: 535.226** (Blast Radius: 7.799 * Doc Risk: 68.6275%)
- `lib/init/src/root.zig` -> **Severity: 460.25** (Blast Radius: 9.205 * Doc Risk: 50.0%)
- `lib/libc/musl/src/internal/libm.h` -> **Severity: 402.8** (Blast Radius: 4.028 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 643 literal sites + 45 sites through wrappers = 688
- **`memory_alloc`:** 2255 literal sites + 316 sites through wrappers = 2571
- **`panics_and_aborts`:** 7958 literal sites + 295 sites through wrappers = 8253

- `malloc` (macro, memory_alloc, primitive): 70 call sites in 48 files -- `lib/libc/include/any-windows-any/crtdbg.h`
- `FuncGen_stackPush` (function, memory_alloc, primitive): 66 call sites in 1 files -- `stage1/FuncGen.h`
- `readLeb` (function, panics_and_aborts, primitive): 51 call sites in 1 files -- `src/link/Wasm/Object.zig`
- `uleb128Bytes` (function, panics_and_aborts, primitive): 32 call sites in 1 files -- `src/link/Dwarf.zig`
- `realloc` (macro, memory_alloc, via _realloc_dbg): 27 call sites in 17 files -- `lib/libc/include/any-windows-any/crtdbg.h`
- `calloc` (macro, memory_alloc, via _calloc_dbg): 26 call sites in 18 files -- `lib/libc/include/any-windows-any/crtdbg.h`
- `writeUleb128` (function, panics_and_aborts, primitive): 24 call sites in 1 files -- `src/codegen/wasm/Emit.zig`
- `calcTwosCompLimbCount` (function, panics_and_aborts, primitive): 20 call sites in 2 files -- `lib/std/math/big/int.zig`
- `badUsage` (function, panics_and_aborts, primitive): 17 call sites in 1 files -- `src/zig_llvm-ar.cpp`
- `fatalWithHint` (function, debug_prints, primitive): 14 call sites in 1 files -- `lib/compiler/build_runner.zig`
- `testValid` (function, panics_and_aborts, primitive): 14 call sites in 1 files -- `lib/std/unicode.zig`
- `strdup` (function, memory_alloc, primitive): 10 call sites in 6 files -- `lib/libc/musl/src/string/strdup.c`
*(+181 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 157875 call pairs -- scoped 25.7%, unique 4.2%, ambiguous 26.8%, external 43.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| zig | 98301 | 25.4% | 0.0% | 36.1% | 38.5% |
| cpp | 51427 | 27.1% | 6.5% | 12.9% | 53.5% |
| c | 7304 | 18.9% | 44.1% | 1.6% | 35.5% |
| python | 389 | 14.4% | 0.0% | 0.0% | 85.6% |
| javascript | 373 | 39.1% | 0.0% | 0.0% | 60.9% |
| shell | 56 | 0.0% | 0.0% | 0.0% | 100.0% |
| assembly | 14 | 0.0% | 42.9% | 21.4% | 35.7% |
| objective-c | 11 | 0.0% | 18.2% | 9.1% | 72.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 4374 source files by call graph, 9783 headers by include count, 607 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `lib/std/zig/AstGen.zig` | 723 (+39 possible) | 3135 | 4890 |
| `lib/libc/musl/src/internal/syscall_ret.c` | 240 | 318 | 421 |
| `src/Value.zig` | 227 (+11 possible) | 1983 | 2288 |
| `lib/std/enums.zig` | 164 | 449 | 1186 |
| `lib/libc/musl/src/misc/syscall.c` | 144 | 217 | 77 |

| Header | Files that include it |
|---|---|
| `lib/libc/include/any-linux-any/linux/types.h` | 676 |
| `lib/libc/include/generic-netbsd/sys/cdefs.h` | 517 |
| `lib/libc/include/generic-freebsd/sys/cdefs.h` | 502 |
| `lib/libc/include/any-darwin-any/sys/cdefs.h` | 490 |
| `lib/libc/include/generic-glibc/sys/cdefs.h` | 433 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| gdb | 4 | 4 | 0 |
| glib | 2 | 8 | 8 |
| commctrl.rh | 1 | 1 | 0 |
| dde.rh | 1 | 1 | 0 |
| foo.data | 1 | 1 | 0 |
| libpcap | 1 | 1 | 0 |
| lldb | 1 | 1 | 0 |
| offset.inc | 1 | 1 | 0 |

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
