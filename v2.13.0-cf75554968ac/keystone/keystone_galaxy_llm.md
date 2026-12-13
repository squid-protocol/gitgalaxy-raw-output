# ARCHITECTURAL_BRIEF: keystone
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/keystone-engine/keystone.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 157 analyzed artifact(s), 5628 LOC.
- **Load-bearing artifact:** `include/keystone/keystone.h` -- 42 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `bindings/masm/KSExample_x86/KSExample_x86.Inc` -- pulls in 17 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `kstool/kstool.cpp` at magnitude 313.58 (structural weight, not risk).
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
| Total Artifacts | 1095 |
| Analyzed Artifacts (Scanned) | 157 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 938 |
| Total LOC | 5628 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 14.3% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6359 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4838 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 9.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.8721 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 11 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 46 | 1965 | 29.3% |
| PLAINTEXT | 20 | 0 | 12.7% |
| MARKDOWN | 14 | 0 | 8.9% |
| SHELL | 10 | 242 | 6.4% |
| MAKEFILE | 8 | 140 | 5.1% |
| OCAML | 8 | 702 | 5.1% |
| BATCH | 6 | 58 | 3.8% |
| RUBY | 6 | 66 | 3.8% |
| CSHARP | 5 | 311 | 3.2% |
| RUST | 5 | 344 | 3.2% |
| GO | 4 | 169 | 2.5% |
| HASKELL | 4 | 140 | 2.5% |
| CPP | 4 | 403 | 2.5% |
| PYTHON | 4 | 410 | 2.5% |
| YAML | 2 | 127 | 1.3% |
| ASSEMBLY | 2 | 271 | 1.3% |
| XML | 2 | 0 | 1.3% |
| POWERSHELL | 2 | 101 | 1.3% |
| PHP | 2 | 5 | 1.3% |
| M4 | 1 | 20 | 0.6% |
| APEX | 1 | 39 | 0.6% |
| SQLITE | 1 | 115 | 0.6% |

## 4.1 SOURCE ENCODINGS
> 2 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 150 |
| utf-8 | bom | 5 |
| cp1252 | cp1252-fallback | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 38%, Declarative / Non-Code 24%, Many-Argument Workhorses Files 20%, Large Core Modules 6%, Parameter Forwarders Files 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 123 | 78.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 34 | 21.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 938*

**Composition by Extension & Reason:**
- `.h`: 248x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cpp`: 157x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 99x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 76x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 437 LOC)
- `no_extension`: 29x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 19x Unsupported Format (.undeterminable), 10x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.inc`: 53x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Zero-Density Threshold (LOC: 106, Signals: 0)
- `.c`: 45x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.java`: 22x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cmake`: 21x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.def`: 15x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.js`: 14x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.go`: 10x Excluded (Machine-Generated Source Code Signature: 10 LOC), 1x Excluded (Machine-Generated Source Code Signature: 112 LOC)
- `.md`: 7x Excluded (ignored directory: docs), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rb`: 10x Excluded (Machine-Generated Source Code Signature: 7 LOC), 1x Excluded (Machine-Generated Source Code Signature: 97 LOC)
- `.cs`: 8x Excluded (Machine-Generated Source Code Signature: 10 LOC), 1x Excluded (Machine-Generated Source Code Signature: 107 LOC), 1x Excluded (Machine-Generated Source Code Signature: 95 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 92.3 | 19.9 | 3.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 81.2 | 29.5 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 19.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.6 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 89.9 | 7.0 | 3.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 44.1 | 0.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 36.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 1.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 47.8 | 22.2 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 68 | 40 | 1 | `bindings/go/keystone/keystone-binding.go` |
| cleanup | 49 | 38 | 1 | `suite/fuzz/onefile.c` |
| guards | 202 | 53 | 2 | `bindings/rust/keystone-sys/src/keystone_const.rs` |
| danger | 162 | 42 | 4 | `bindings/csharp/Keystone.Net/Engine.cs` |
| concurrency | 2 | 1 | 0 | `bindings/csharp/Keystone.Net/Engine.cs` |
| connectivity | 212 | 64 | 3 | `include/keystone/keystone.h` |
| io | 90 | 37 | 1 | `suite/fuzz/gentargets.sh` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 2 | 2 | 0 | `make-afl.sh` |
| serialization | 0 | 0 | 0 | - |
| regex | 46 | 1 | 0 | `suite/fuzz/gentargets.sh` |
| events | 3 | 2 | 0 | `bindings/csharp/Keystone.Net.Tests/Tests.cs` |
| tests | 26 | 6 | 0 | `bindings/rust/tests/keystone.rs` |
| docs | 259 | 15 | 0 | `bindings/csharp/Keystone.Net/Engine.cs` |
| debt | 267 | 50 | 2 | `kstool/kstool.cpp` |
| mutation | 1127 | 88 | 12 | `bindings/ocaml/ffi_types.ml` |
| dead_code | 117 | 51 | 1 | `bindings/csharp/Keystone.Net/NativeInterop.cs` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `suite/fuzz/gentargets.sh` (Hits: 24)
- `bindings/Makefile` (Hits: 15)
- `suite/test_xedparse.py` (Hits: 8)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **keystone.h** (`include/keystone/keystone.h`) — 42 inbound connections
2. **Engine.cs** (`bindings/csharp/Keystone.Net/Engine.cs`) — 2 inbound connections
3. **lib.rs** (`bindings/rust/keystone-sys/src/lib.rs`) — 2 inbound connections
4. **lib.rs** (`bindings/rust/src/lib.rs`) — 2 inbound connections
5. **getopt.h** (`kstool/getopt.h`) — 2 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **KSExample_x86.Inc** (`bindings/masm/KSExample_x86/KSExample_x86.Inc`) — 17 outbound dependencies
2. **lib.rs** (`bindings/rust/keystone-sys/src/lib.rs`) — 16 outbound dependencies
3. **keystone.h** (`include/keystone/keystone.h`) — 14 outbound dependencies
4. **KSExample_x64.Inc** (`bindings/masm/KSExample_x64/KSExample_x64.Inc`) — 10 outbound dependencies
5. **kstool.cpp** (`kstool/kstool.cpp`) — 10 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `main` **(Many-Argument Workhorses)** (@ `kstool/kstool.cpp`) -> Impact: **134.5** | LOC: 265
- `getopt` **(Many-Argument Workhorses)** (@ `kstool/getopt.cpp`) -> Impact: **46.8** | LOC: 56
  * *Intent:* /* * getopt -- * Parse argc/argv argument vector. */
- `Get-KeystoneAssembly` **(I/O & Config Routines)** (@ `bindings/powershell/Keystone/Keystone.psm1`) -> Impact: **24.0** | LOC: 313
- `ks_open` **(Type Conversions)** (@ `bindings/ocaml/keystone.ml`) -> Impact: **23.1** | LOC: 23
- `usage` **(Compute Cores)** (@ `kstool/kstool.cpp`) -> Impact: **19.2** | LOC: 73
- `Assemble` **(Many-Argument Workhorses)** (@ `bindings/csharp/Keystone.Net/Engine.cs`) -> Impact: **18.8** | LOC: 33
  * *Intent:* /// <summary> /// Encodes the given statement(s) into the given buffer. /// </summary> /// <param name="toEncode">String that contains the statements ...
- `runTest` **(Many-Argument Workhorses)** (@ `suite/test_xedparse.py`) -> Impact: **18.6** | LOC: 29
- `LLVMFuzzerTestOneInput` **(Many-Argument Workhorses)** (@ `suite/fuzz/fuzz_asm_arm64_arm.c`) -> Impact: **18.5** | LOC: 59
- `LLVMFuzzerTestOneInput` **(Many-Argument Workhorses)** (@ `suite/fuzz/fuzz_asm_arm_arm.c`) -> Impact: **18.5** | LOC: 59
- `LLVMFuzzerTestOneInput` **(Many-Argument Workhorses)** (@ `suite/fuzz/fuzz_asm_arm_armbe.c`) -> Impact: **18.5** | LOC: 59

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Type Conversions**: cast- and conversion-heavy function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `suite/fuzz` | 30 | 1070.68 | 57.34% | 35.24% |
| `kstool` | 6 | 444.62 | 27.81% | 1.72% |
| `suite` | 9 | 217.64 | 13.63% | 0.0% |
| `include/keystone` | 11 | 210.44 | 0.0% | 0.0% |
| `bindings/csharp/Keystone.Net` | 4 | 193.08 | 7.94% | 45.29% |
| `bindings/ocaml` | 9 | 164.84 | 4.15% | 11.11% |
| `bindings/vb6` | 7 | 130.34 | 2.17% | 14.29% |
| `__monolith__` | 19 | 121.92 | 3.52% | 3.97% |
| `bindings/powershell/Keystone` | 2 | 105.52 | 15.94% | 9.79% |
| `bindings/go/keystone` | 3 | 92.94 | 22.51% | 98.5% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `bindings/csharp/Keystone.Net/NativeInterop.cs` -> **100.0%** Exposure
- `bindings/ocaml/keystone.ml` -> **100.0%** Exposure
- `bindings/vb6/vbKeystone.cpp` -> **100.0%** Exposure
- `bindings/go/keystone/keystone-binding.go` -> **99.999%** Exposure
- `bindings/go/keystone/keystone.go` -> **99.999%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `bindings/powershell/Keystone/Keystone.psm1` -> **100.0%** Exposure
- `kstool/getopt.cpp` -> **100.0%** Exposure
- `kstool/kstool.cpp` -> **100.0%** Exposure
- `make-common.sh` -> **100.0%** Exposure
- `suite/fuzz/fuzz_asm_arm64_arm.c` -> **99.9991%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `bindings/csharp/Keystone.Net/NativeInterop.cs` -> **9** Orphaned Functions | **0** Duplicates
- `bindings/vb6/vbKeystone.cpp` -> **9** Orphaned Functions | **0** Duplicates
- `bindings/rust/keystone-sys/src/lib.rs` -> **8** Orphaned Functions | **0** Duplicates
- `bindings/go/keystone/keystone-binding.go` -> **7** Orphaned Functions | **0** Duplicates
- `bindings/go/keystone/keystone.go` -> **7** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `245` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `kstool/kstool.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.643)
- **Top Global Matches:** file_cluster_3: 6.643, file_cluster_8: 20.98, file_cluster_6: 33.89
- **Magnitude:** 313.58 | **LOC:** 360 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 2.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.6%), Guard Balance (formerly Safety Score) (72.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Many-Argument Workhorses)** (Impact: 134.5)
  * `usage` **(Compute Cores)** (Impact: 19.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 154
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 74`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 52`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 10`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` errno.h, fcntl.h, getopt.h, inttypes.h, keystone.h, limits.h, stdio.h, stdlib.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bindings/csharp/Keystone.Net/Engine.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.019)
- **Top Global Matches:** file_cluster_15: 6.019, file_cluster_11: 7.432, file_cluster_16: 7.465
- **Magnitude:** 146.78 | **LOC:** 371 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 7.858; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.1%), Concurrency Surface (formerly Concurrency) (44.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Assemble` **(Many-Argument Workhorses)** (Impact: 18.8)
    * *Intent:* /// <summary> /// Encodes the given statement(s) into the given buffer. /// </summary> /// <param na...
  * `Assemble` **(Many-Argument Workhorses)** (Impact: 10.5)
    * *Intent:* /// <summary> /// Encodes the given statement(s). /// </summary> /// <param name="toEncode">String t...
  * `Assemble` **(Defensive Guards)** (Impact: 8.0)
    * *Intent:* /// <summary> /// Encodes the given statement(s) into the given stream. /// </summary> /// <param na...
  * `SetOption` **(Type Conversions)** (Impact: 5.9)
    * *Intent:* /// <summary> /// Sets an option in the engine. /// </summary> /// <param name="type">Type of the op...
  * `ResolveSymbolInternal` **(Stateful Encapsulated Methods)** (Impact: 5.8)
    * *Intent:* /// <summary> /// Method used for symbol resolving. /// </summary> /// <param name="symbolPtr">Point...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 133`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.858
  * `Betweenness (structural):` 0.000202 | `Closeness (structural):` 0.012658
  * `Imports (Out-Degree: 3):` System, System.Collections.Generic, System.IO, System.Runtime.InteropServices, System.Threading
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `kstool/getopt.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.625)
- **Top Global Matches:** file_cluster_1: 5.625, file_cluster_3: 48.207, file_cluster_8: 70.038
- **Magnitude:** 104.96 | **LOC:** 76 | **CtrlFlow:** 36.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 2.835; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.3%), Guard Balance (formerly Safety Score) (81.2%), Test Surface (formerly Verification) (2.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getopt` **(Many-Argument Workhorses)** (Impact: 46.8)
    * *Intent:* /* * getopt -- * Parse argc/argv argument vector. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 19`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.835
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006329
  * `Imports (Out-Degree: 1):` getopt.h, stdio.h, string.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `bindings/powershell/Keystone/Keystone.psm1` (POWERSHELL | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.846)
- **Top Global Matches:** file_cluster_9: 6.846, file_cluster_16: 12.455, file_cluster_15: 12.533
- **Magnitude:** 90.84 | **LOC:** 313 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (75.6%), Complexity Load (formerly Cognitive Load) (31.9%), Debt Markers (formerly Tech Debt) (19.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Get-KeystoneAssembly` **(I/O & Config Routines)** (Impact: 24.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 25`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bindings/vb6/CAsmResult.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.25)
- **Top Global Matches:** file_cluster_2: 3.25, file_cluster_13: 4.352, file_cluster_17: 5.198
- **Magnitude:** 79.24 | **LOC:** 48 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.1%), Guard Balance (formerly Safety Score) (55.0%), Complexity Load (formerly Cognitive Load) (15.2%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `suite/test_xedparse.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.879)
- **Top Global Matches:** file_cluster_9: 6.879, file_cluster_15: 8.626, file_cluster_2: 8.798
- **Magnitude:** 67.74 | **LOC:** 199 | **CtrlFlow:** 4.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.209; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Guard Balance (formerly Safety Score) (57.5%), Complexity Load (formerly Cognitive Load) (19.2%), Connectivity (formerly Api Exposure) (4.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runTest` **(Many-Argument Workhorses)** (Impact: 18.6)
  * `printTest` **(Many-Argument Workhorses)** (Impact: 10.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 11`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` keystone, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `suite/test_roundtrips.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.707)
- **Top Global Matches:** file_cluster_15: 6.707, file_cluster_12: 6.715, file_cluster_2: 7.338
- **Magnitude:** 62.3 | **LOC:** 206 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 2.209; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (61.2%), Complexity Load (formerly Cognitive Load) (28.3%), Connectivity (formerly Api Exposure) (4.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assemble` **(Defensive Guards)** (Impact: 5.7)
  * `disassemble` **(Parameter Forwarders)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, capstone, keystone
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bindings/rust/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.68)
- **Top Global Matches:** file_cluster_5: 6.68, file_cluster_12: 6.892, file_cluster_7: 8.598
- **Magnitude:** 56.84 | **LOC:** 169 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 7.562; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (85.5%), Guard Balance (formerly Safety Score) (51.3%), Connectivity (formerly Api Exposure) (10.8%), Complexity Load (formerly Cognitive Load) (3.6%)
- **Documentation Coverage:** 22.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `asm` **(Many-Argument Workhorses)** (Impact: 7.8)
    * *Intent:* /// Assemble a string given its the buffer, size, start address and number /// of instructions to be...
  * `new` **(Generic / Templated Code)** (Impact: 7.7)
    * *Intent:* /// Create new instance of Keystone engine.
  * `option` **(Compute Cores)** (Impact: 6.4)
    * *Intent:* /// Set option for Keystone engine at runtime
  * `fmt` **(Compute Cores)** (Impact: 5.5)
  * `error` **(Generic / Templated Code)** (Impact: 4.6)
    * *Intent:* /// Report the last error number when some API function fail.
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 27`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.562
  * `Betweenness (structural):` 0.000242 | `Closeness (structural):` 0.014241
  * `Imports (Out-Degree: 1):` ffi::keystone_const::*, ffi::ks_handle, keystone_sys, libc, std::convert::TryInto, std::ffi::CStr, std::ffi::CString, std::fmt...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `samples/sample.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.064)
- **Top Global Matches:** file_cluster_16: 7.064, file_cluster_15: 7.59, file_cluster_2: 8.458
- **Magnitude:** 54.14 | **LOC:** 161 | **CtrlFlow:** 9.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 2.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Guard Balance (formerly Safety Score) (58.5%), Complexity Load (formerly Cognitive Load) (27.7%), Debt Markers (formerly Tech Debt) (18.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_ks` **(Many-Argument Workhorses)** (Impact: 15.3)
  * `test_sym_resolver` **(I/O & Config Routines)** (Impact: 7.0)
    * *Intent:* // test symbol resolver to handle missing symbols
  * `sym_resolver` **(Stateful Encapsulated Methods)** (Impact: 4.1)
    * *Intent:* // symbol resolver callback
  * `main` **(State Mutators)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` keystone.h, stdio.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bindings/ocaml/keystone.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.228)
- **Top Global Matches:** file_cluster_15: 6.228, file_cluster_10: 7.626, file_cluster_11: 8.534
- **Magnitude:** 51.02 | **LOC:** 83 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 4.087; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Complexity Load (formerly Cognitive Load) (16.1%), Test Surface (formerly Verification) (2.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ks_open` **(Type Conversions)** (Impact: 23.1)
  * `ks_asm` **(Compute Cores)** (Impact: 10.9)
  * `ks_option` **(Compute Cores)** (Impact: 6.2)
  * `ks_version` **(Parameter Forwarders)** (Impact: 2.0)
  * `ks_arch_supported` **(Parameter Forwarders)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006329
  * `Imports (Out-Degree: 0):` Ctypes, Foreign
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `bindings/ruby/keystone_gem/ext/keystone.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.752)
- **Top Global Matches:** file_cluster_15: 4.752, file_cluster_11: 6.199, file_cluster_16: 7.472
- **Magnitude:** 44.74 | **LOC:** 114 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 2.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.6%), Guard Balance (formerly Safety Score) (56.5%), Debt Markers (formerly Tech Debt) (24.8%), Complexity Load (formerly Cognitive Load) (21.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `m_ks_asm` **(Many-Argument Workhorses)** (Impact: 11.8)
  * `m_ks_initialize` **(Compute Cores)** (Impact: 9.0)
  * `m_ks_set_syntax` **(Parameter Forwarders)** (Impact: 2.3)
  * `Init_keystone` **(Interface Declarations)** (Impact: 1.6)
  * `m_ks_get_syntax` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` keystone.h, keystone.h, ruby.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bindings/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 7.564)
- **Top Global Matches:** file_cluster_2: 7.564, file_cluster_15: 8.116, file_cluster_13: 8.586
- **Magnitude:** 42.64 | **LOC:** 92 | **CtrlFlow:** 29.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (56.9%), Complexity Load (formerly Cognitive Load) (9.6%), Connectivity (formerly Api Exposure) (6.1%), Test Surface (formerly Verification) (2.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `clean` **(I/O & Config Routines)** (Impact: 7.4)
  * `check` **(I/O & Config Routines)** (Impact: 6.3)
  * `all` **(I/O & Config Routines)** (Impact: 4.3)
  * `expected` **(I/O & Config Routines)** (Impact: 2.5)
  * `python` **(I/O & Config Routines)** (Impact: 2.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Function Declarations `func_start: 14`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 3`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `suite/fuzz/fuzz_asm_arm64_arm.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.162)
- **Top Global Matches:** file_cluster_9: 6.162, file_cluster_16: 12.114, file_cluster_15: 12.294
- **Magnitude:** 38.46 | **LOC:** 67 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.5%), Complexity Load (formerly Cognitive Load) (62.7%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LLVMFuzzerTestOneInput` **(Many-Argument Workhorses)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` keystone.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `suite/fuzz/fuzz_asm_arm_arm.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.162)
- **Top Global Matches:** file_cluster_9: 6.162, file_cluster_16: 12.114, file_cluster_15: 12.294
- **Magnitude:** 38.46 | **LOC:** 67 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.5%), Complexity Load (formerly Cognitive Load) (62.7%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LLVMFuzzerTestOneInput` **(Many-Argument Workhorses)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` keystone.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `suite/fuzz/fuzz_asm_arm_armbe.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.162)
- **Top Global Matches:** file_cluster_9: 6.162, file_cluster_16: 12.114, file_cluster_15: 12.294
- **Magnitude:** 38.46 | **LOC:** 67 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.5%), Complexity Load (formerly Cognitive Load) (62.7%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LLVMFuzzerTestOneInput` **(Many-Argument Workhorses)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` keystone.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `suite/fuzz/fuzz_asm_arm_armv8be.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.162)
- **Top Global Matches:** file_cluster_9: 6.162, file_cluster_16: 12.114, file_cluster_15: 12.294
- **Magnitude:** 38.46 | **LOC:** 67 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.5%), Complexity Load (formerly Cognitive Load) (62.7%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LLVMFuzzerTestOneInput` **(Many-Argument Workhorses)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` keystone.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `suite/fuzz/fuzz_asm_arm_thumb.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.162)
- **Top Global Matches:** file_cluster_9: 6.162, file_cluster_16: 12.114, file_cluster_15: 12.294
- **Magnitude:** 38.46 | **LOC:** 67 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.5%), Complexity Load (formerly Cognitive Load) (62.7%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LLVMFuzzerTestOneInput` **(Many-Argument Workhorses)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` keystone.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `suite/fuzz/fuzz_asm_arm_thumbbe.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.162)
- **Top Global Matches:** file_cluster_9: 6.162, file_cluster_16: 12.114, file_cluster_15: 12.294
- **Magnitude:** 38.46 | **LOC:** 67 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.5%), Complexity Load (formerly Cognitive Load) (62.7%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LLVMFuzzerTestOneInput` **(Many-Argument Workhorses)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` keystone.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `suite/fuzz/fuzz_asm_arm_thumbv8.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.162)
- **Top Global Matches:** file_cluster_9: 6.162, file_cluster_16: 12.114, file_cluster_15: 12.294
- **Magnitude:** 38.46 | **LOC:** 67 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.5%), Complexity Load (formerly Cognitive Load) (62.7%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LLVMFuzzerTestOneInput` **(Many-Argument Workhorses)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` keystone.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `suite/fuzz/fuzz_asm_arm_thumbv8be.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.162)
- **Top Global Matches:** file_cluster_9: 6.162, file_cluster_16: 12.114, file_cluster_15: 12.294
- **Magnitude:** 38.46 | **LOC:** 67 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.5%), Complexity Load (formerly Cognitive Load) (62.7%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LLVMFuzzerTestOneInput` **(Many-Argument Workhorses)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` keystone.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `suite/fuzz/fuzz_asm_armv8_arm.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.162)
- **Top Global Matches:** file_cluster_9: 6.162, file_cluster_16: 12.114, file_cluster_15: 12.294
- **Magnitude:** 38.46 | **LOC:** 67 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.5%), Complexity Load (formerly Cognitive Load) (62.7%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LLVMFuzzerTestOneInput` **(Many-Argument Workhorses)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` keystone.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `suite/fuzz/fuzz_asm_evm.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.162)
- **Top Global Matches:** file_cluster_9: 6.162, file_cluster_16: 12.114, file_cluster_15: 12.294
- **Magnitude:** 38.46 | **LOC:** 67 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.5%), Complexity Load (formerly Cognitive Load) (62.7%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LLVMFuzzerTestOneInput` **(Many-Argument Workhorses)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` keystone.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `suite/fuzz/fuzz_asm_hex.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.162)
- **Top Global Matches:** file_cluster_9: 6.162, file_cluster_16: 12.114, file_cluster_15: 12.294
- **Magnitude:** 38.46 | **LOC:** 67 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.5%), Complexity Load (formerly Cognitive Load) (62.7%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LLVMFuzzerTestOneInput` **(Many-Argument Workhorses)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` keystone.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `suite/fuzz/fuzz_asm_mips.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.162)
- **Top Global Matches:** file_cluster_9: 6.162, file_cluster_16: 12.114, file_cluster_15: 12.294
- **Magnitude:** 38.46 | **LOC:** 67 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.5%), Complexity Load (formerly Cognitive Load) (62.7%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LLVMFuzzerTestOneInput` **(Many-Argument Workhorses)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` keystone.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `suite/fuzz/fuzz_asm_mips64.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.162)
- **Top Global Matches:** file_cluster_9: 6.162, file_cluster_16: 12.114, file_cluster_15: 12.294
- **Magnitude:** 38.46 | **LOC:** 67 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.5%), Complexity Load (formerly Cognitive Load) (62.7%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LLVMFuzzerTestOneInput` **(Many-Argument Workhorses)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` keystone.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `bindings/rust/keystone-sys/src/lib.rs` (RUST) | Magnitude: 36.76 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Pointers & Addressing (pointers: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Public / Exported Surface (api: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `suite/test_roundtrips.py` (PYTHON) | Magnitude: 62.3 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 184), State Mutation (state_mutation: 19), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 16)
- `bindings/vb6/vbKeystone.cpp` (CPP) | Magnitude: 17.94 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 13), Preprocessor Directives & Macros (macros: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Function Declarations (func_start: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `bindings/haskell/samples/Sample.hs` (HASKELL) | Magnitude: 12.44 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Function Declarations (func_start: 5), File & Network I/O (io: 4)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `bindings/csharp/Keystone.Net/Engine.cs` -> **Severity: 0.02** (Bridge: 0.0002 * Flux: 99.9409%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `make-common.sh` -> **Severity: 0.858** (Embedded: 0.0127 * Error Risk: 67.762%)
- `bindings/rust/src/lib.rs` -> **Severity: 0.731** (Embedded: 0.0142 * Error Risk: 51.3136%)
- `bindings/csharp/Keystone.Net/Engine.cs` -> **Severity: 0.634** (Embedded: 0.0127 * Error Risk: 50.1005%)
- `bindings/csharp/Keystone.Net/EncodedData.cs` -> **Severity: 0.57** (Embedded: 0.0114 * Error Risk: 50.0%)
- `kstool/getopt.cpp` -> **Severity: 0.514** (Embedded: 0.0063 * Error Risk: 81.1768%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `bindings/rust/keystone-sys/src/lib.rs` -> **Severity: 3459.703** (Blast Radius: 37.892 * Doc Risk: 91.3043%)
- `bindings/go/keystone/keystone-binding.go` -> **Severity: 568.4** (Blast Radius: 5.684 * Doc Risk: 100.0%)
- `bindings/csharp/Keystone.Net/NativeInterop.cs` -> **Severity: 443.6** (Blast Radius: 4.436 * Doc Risk: 100.0%)
- `bindings/go/keystone/keystone.go` -> **Severity: 408.7** (Blast Radius: 4.087 * Doc Risk: 100.0%)
- `bindings/ocaml/keystone.ml` -> **Severity: 408.7** (Blast Radius: 4.087 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 825 call pairs -- scoped 7.3%, unique 1.8%, ambiguous 2.4%, external 88.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 406 | 0.5% | 0.0% | 0.2% | 99.3% |
| rust | 72 | 18.1% | 0.0% | 2.8% | 79.2% |
| ocaml | 60 | 6.7% | 8.3% | 0.0% | 85.0% |
| go | 59 | 20.3% | 0.0% | 11.9% | 67.8% |
| csharp | 52 | 36.5% | 9.6% | 17.3% | 36.5% |
| haskell | 37 | 8.1% | 13.5% | 0.0% | 78.4% |
| python | 36 | 11.1% | 0.0% | 0.0% | 88.9% |
| cpp | 32 | 6.2% | 0.0% | 0.0% | 93.8% |
| ruby | 31 | 3.2% | 0.0% | 0.0% | 96.8% |
| powershell | 24 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 67 source files by call graph, 14 headers by include count, 76 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `bindings/go/keystone/keystone.go` | 2 | 4 | 0 |
| `bindings/rust/src/lib.rs` | 2 | 3 | 3 |
| `bindings/csharp/Keystone.Net/EncodedData.cs` | 1 | 1 | 0 |
| `bindings/csharp/Keystone.Net/Engine.cs` | 1 (+1 possible) | 4 | 0 |
| `bindings/csharp/Keystone.Net/KeystoneException.cs` | 1 | 4 | 4 |

| Header | Files that include it |
|---|---|
| `include/keystone/keystone.h` | 42 |
| `kstool/getopt.h` | 2 |
| `bindings/haskell/src/include/keystone_wrapper.h` | 1 |
| `bindings/ruby/keystone_gem/ext/keystone.h` | 1 |
| `include/keystone/arm.h` | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| libc | 2 | 2 | 0 |
| bitflags | 1 | 1 | 0 |
| capstone | 1 | 1 | 0 |
| ffi | 1 | 2 | 0 |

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
