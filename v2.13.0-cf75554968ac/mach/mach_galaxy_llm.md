# ARCHITECTURAL_BRIEF: mach
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/hexops/mach.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 133 analyzed artifact(s), 58356 LOC.
- **Load-bearing artifact:** `src/sysgpu/sysgpu/main.zig` -- 46 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/sysgpu/sysgpu/main.zig` -- pulls in 28 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/sysgpu/shader/AstGen.zig` at magnitude 2083.88 (structural weight, not risk).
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
| Total Artifacts | 185 |
| Analyzed Artifacts (Scanned) | 133 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 52 |
| Total LOC | 58356 |
| Volatility Index | 0.015 |
| % Scanned of codebase = | 71.9% |
| Dominant Lang | ZIG |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6236 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2599 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 62.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.1067 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 11 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| ZIG | 125 | 58340 | 94.0% |
| MARKDOWN | 3 | 0 | 2.3% |
| PLAINTEXT | 2 | 0 | 1.5% |
| C | 2 | 12 | 1.5% |
| SHELL | 1 | 4 | 0.8% |

## 4.1 SOURCE ENCODINGS
All 133 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 25%, Large Core Modules (2) 23%, State Mutators Files 19%, Data / Markup / Trivial 8%, Many-Argument Workhorses Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 128 | 96.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 5 | 3.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 52*

**Composition by Extension & Reason:**
- `.wgsl`: 31x Unsupported Format (.wgsl), 4x Excluded (Unsupported Extension: '.wgsl')
- `no_extension`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.zig`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 7424 LOC)
- `.manifest`: 1x Unsupported Format (.manifest)
- `.ttf`: 1x Excluded (Explicitly Denied Extension: '.ttf')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 79.4 | 11.4 | 7.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 98.0 | 37.9 | 48.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 8.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 19.1 | 2.5 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 55.4 | 59.3 | 100.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 26.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 3.8 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.8 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 4.4 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 74.7 | 93.7 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 2960 | 76 | 45 | `src/sysgpu/opengl/proc.zig` |
| cleanup | 631 | 53 | 10 | `src/sysgpu/vulkan.zig` |
| guards | 6618 | 95 | 136 | `src/sysgpu/shader/AstGen.zig` |
| danger | 4034 | 90 | 48 | `src/sysgpu/opengl/proc.zig` |
| concurrency | 120 | 15 | 2 | `src/graph.zig` |
| connectivity | 4410 | 124 | 60 | `src/win32.zig` |
| io | 91 | 16 | 1 | `src/sysaudio/alsa.zig` |
| crypto | 0 | 0 | 0 | - |
| ipc | 53 | 5 | 0 | `src/sysaudio/alsa.zig` |
| time | 6 | 4 | 0 | `src/sysaudio/alsa.zig` |
| serialization | 1 | 1 | 0 | `src/sysgpu/tools/gen_spirv_spec.zig` |
| regex | 0 | 0 | 0 | - |
| events | 35 | 17 | 1 | `src/sysaudio/tests/sine.zig` |
| tests | 295 | 26 | 3 | `src/math/vec.zig` |
| docs | 1433 | 56 | 28 | `src/sysgpu/shader/Ast.zig` |
| debt | 414 | 58 | 11 | `src/sysgpu/d3d12.zig` |
| mutation | 13604 | 122 | 221 | `src/win32.zig` |
| dead_code | 168 | 30 | 2 | `src/sysgpu/shader/test.zig` |
| credential | 3 | 1 | 0 | `build.zig.zon` |
| threat | 1 | 1 | 0 | `src/gfx/font/main.zig` |
| ml_ai | 823 | 67 | 17 | `src/sysgpu/shader/AstGen.zig` |
| ui | 377 | 37 | 14 | `examples/hardware-check/App.zig` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/sysaudio/alsa.zig` (Hits: 25)
- `src/core/linux/Wayland.zig` (Hits: 16)
- `src/core/linux/X11.zig` (Hits: 11)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **main.zig** (`src/sysgpu/sysgpu/main.zig`) — 46 inbound connections
2. **main.zig** (`src/main.zig`) — 26 inbound connections
3. **interface.zig** (`src/sysgpu/sysgpu/interface.zig`) — 25 inbound connections
4. **bind_group.zig** (`src/sysgpu/sysgpu/bind_group.zig`) — 12 inbound connections
5. **main.zig** (`src/sysaudio/main.zig`) — 9 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **main.zig** (`src/sysgpu/sysgpu/main.zig`) — 28 outbound dependencies
2. **device.zig** (`src/sysgpu/sysgpu/device.zig`) — 20 outbound dependencies
3. **main.zig** (`src/main.zig`) — 15 outbound dependencies
4. **Wayland.zig** (`src/core/linux/Wayland.zig`) — 14 outbound dependencies
5. **X11.zig** (`src/core/linux/X11.zig`) — 11 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `renderOpcodes` **(Many-Argument Workhorses)** (@ `src/sysgpu/tools/gen_spirv_spec.zig`) -> Impact: **195.9** | LOC: 430
- `genCall` **(Many-Argument Workhorses)** (@ `src/sysgpu/shader/AstGen.zig`) -> Impact: **191.6** | LOC: 552
- `renderOperandKind` **(Defensive Guards)** (@ `src/sysgpu/tools/gen_spirv_spec.zig`) -> Impact: **184.1** | LOC: 496
- `wndProc` **(Many-Argument Workhorses)** (@ `src/core/Windows.zig`) -> Impact: **111.2** | LOC: 256
- `peek` **(Compute Cores)** (@ `src/sysgpu/shader/Tokenizer.zig`) -> Impact: **99.3** | LOC: 374
- `Printer` **(Defensive Guards)** (@ `src/sysgpu/shader/print_air.zig`) -> Impact: **94.8** | LOC: 511
- `execute` **(Defensive Guards)** (@ `src/sysgpu/opengl.zig`) -> Impact: **94.4** | LOC: 332
  * *Intent:* // Internal
- `addFunction` **(Many-Argument Workhorses)** (@ `src/sysgpu/utils.zig`) -> Impact: **93.9** | LOC: 179
- `genBitcast` **(Many-Argument Workhorses)** (@ `src/sysgpu/shader/AstGen.zig`) -> Impact: **93.6** | LOC: 112
- `genBinary` **(Many-Argument Workhorses)** (@ `src/sysgpu/shader/AstGen.zig`) -> Impact: **93.0** | LOC: 219

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/sysgpu` | 10 | 6476.46 | 15.16% | 5.7% |
| `src/sysgpu/shader` | 11 | 4150.46 | 12.56% | 4.56% |
| `src` | 11 | 3247.08 | 14.49% | 19.21% |
| `src/sysgpu/sysgpu` | 28 | 2741.14 | 4.05% | 0.28% |
| `src/sysgpu/shader/codegen` | 4 | 2513.38 | 10.21% | 14.05% |
| `src/sysaudio` | 11 | 2387.38 | 14.91% | 4.31% |
| `src/math` | 6 | 1469.7 | 8.34% | 8.85% |
| `src/sysgpu/opengl` | 3 | 1036.02 | 31.62% | 0.0% |
| `src/core/linux` | 3 | 682.74 | 35.4% | 9.93% |
| `src/core` | 4 | 652.22 | 10.73% | 8.06% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/testing.zig` -> **100.0%** Exposure
- `src/gfx/font/native/Font.zig` -> **99.708%** Exposure
- `src/sysaudio/pipewire/sysaudio.c` -> **81.7574%** Exposure
- `src/gfx/Text.zig` -> **72.9284%** Exposure
- `src/gfx/font/main.zig` -> **72.5562%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/sysgpu/opengl/proc.zig` -> **100.0%** Exposure
- `src/sysgpu/shader/Tokenizer.zig` -> **100.0%** Exposure
- `src/time/Frequency.zig` -> **100.0%** Exposure
- `src/math/collision.zig` -> **99.9475%** Exposure
- `src/sysgpu/gpu_allocator.zig` -> **99.9315%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/math/vec.zig` -> **0** Orphaned Functions | **8** Duplicates
- `src/testing.zig` -> **0** Orphaned Functions | **5** Duplicates
- `src/gfx/font/native/Font.zig` -> **4** Orphaned Functions | **0** Duplicates
- `build.zig` -> **2** Orphaned Functions | **0** Duplicates
- `src/win32.zig` -> **0** Orphaned Functions | **2** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `496` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/sysgpu/shader/AstGen.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.011)
- **Top Global Matches:** file_cluster_4: 7.011, file_cluster_6: 11.24, file_cluster_12: 11.529
- **Magnitude:** 2083.88 | **LOC:** 4569 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 5.068; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (70.1%), Guard Balance (formerly Safety Score) (40.7%), Connectivity (formerly Api Exposure) (18.7%), Complexity Load (formerly Cognitive Load) (14.8%)
- **Documentation Coverage:** 97.9592% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `genCall` **(Many-Argument Workhorses)** (Impact: 191.6)
  * `genBitcast` **(Many-Argument Workhorses)** (Impact: 93.6)
  * `genBinary` **(Many-Argument Workhorses)** (Impact: 93.0)
  * `genFn` **(Many-Argument Workhorses)** (Impact: 81.9)
  * `genTextureSampleBuiltin` **(Many-Argument Workhorses)** (Impact: 72.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 104 instances
* *State Mutation (weighted view):* 332
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 542`, Structural Keywords (return/def/void/export) `structural_boundaries: 531`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 62`, State Mutation `state_mutation: 124`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 645`, Documentation Blocks `doc: 3`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.068
  * `Betweenness (structural):` 0.000135 | `Closeness (structural):` 0.153093
  * `Imports (Out-Degree: 4):` Air.zig, Ast.zig, ErrorList.zig, Token.zig, std
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sysgpu/d3d12.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.249)
- **Top Global Matches:** file_cluster_12: 8.249, file_cluster_7: 8.918, file_cluster_5: 9.977
- **Magnitude:** 1639.2 | **LOC:** 4160 | **CtrlFlow:** 8.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 5.212; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.0%), Connectivity (formerly Api Exposure) (72.5%), Guard Balance (formerly Safety Score) (62.9%), Complexity Load (formerly Cognitive Load) (20.6%)
- **Documentation Coverage:** 91.075% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Many-Argument Workhorses)** (Impact: 57.5)
  * `init` **(Many-Argument Workhorses)** (Impact: 46.7)
  * `init` **(Defensive Guards)** (Impact: 44.2)
  * `init` **(Many-Argument Workhorses)** (Impact: 34.2)
  * `init` **(Many-Argument Workhorses)** (Impact: 30.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 7 instances
* *Mitigated Memory Allocs:* 10 instances
* *Amplified Cascading Flux:* 96 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 22
* *State Mutation (weighted view):* 359
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 298`, Structural Keywords (return/def/void/export) `structural_boundaries: 334`, Calls & Signatures With Arguments `args: 171`, Function Declarations `func_start: 171`, Class / Struct Declarations `class_start: 47`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 229`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 167`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 29`
* *Architecture:* Public / Exported Surface `api: 201`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 307`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 94`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.212
  * `Betweenness (structural):` 0.016571 | `Closeness (structural):` 0.196103
  * `Imports (Out-Degree: 8):` builtin, c.zig, conv.zig, gpu_allocator.zig, limits.zig, shader.zig, std, main.zig...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/win32.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.487)
- **Top Global Matches:** file_cluster_12: 8.487, file_cluster_7: 9.679, file_cluster_5: 10.153
- **Magnitude:** 1516.66 | **LOC:** 4254 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 5.847; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.7%), Debt Markers (formerly Tech Debt) (14.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eql` **(Compute Cores)** (Impact: 9.0)
  * `loword` **(Type Conversions)** (Impact: 9.0)
  * `pxFromPt` **(Type Conversions)** (Impact: 6.3)
  * `ptFromPx` **(Type Conversions)** (Impact: 6.3)
  * `hiword` **(Type Conversions)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 171`, Calls & Signatures With Arguments `args: 403`, Function Declarations `func_start: 181`, Class / Struct Declarations `class_start: 159`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 154`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 1`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 27`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1028`, Imports & Includes `import: 135`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 5.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.123737
  * `Imports (Out-Degree: 0):` builtin, std
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/sysgpu/vulkan.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.818)
- **Top Global Matches:** file_cluster_12: 7.818, file_cluster_7: 8.981, file_cluster_5: 10.189
- **Magnitude:** 1390.82 | **LOC:** 3622 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 8.739; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (85.2%), Mutation Surface (formerly State Flux) (77.8%), Guard Balance (formerly Safety Score) (57.0%), Complexity Load (formerly Cognitive Load) (18.5%)
- **Documentation Coverage:** 91.075% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Many-Argument Workhorses)** (Impact: 53.3)
  * `findBestAllocator` **(Many-Argument Workhorses)** (Impact: 47.6)
  * `init` **(Defensive Guards)** (Impact: 35.5)
  * `init` **(Many-Argument Workhorses)** (Impact: 31.7)
  * `init` **(Type Conversions)** (Impact: 26.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 7 instances
* *Mitigated Memory Allocs:* 44 instances
* *Amplified Cascading Flux:* 70 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Manual Memory Allocation (weighted view):* 18
* *State Mutation (weighted view):* 276
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 244`, Structural Keywords (return/def/void/export) `structural_boundaries: 239`, Calls & Signatures With Arguments `args: 150`, Function Declarations `func_start: 150`, Class / Struct Declarations `class_start: 39`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 162`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 136`, TODO / Stub Markers `planned_debt: 13`
* *Architecture:* Public / Exported Surface `api: 170`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 360`, Documentation Blocks `doc: 1`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 96`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.739
  * `Betweenness (structural):` 0.13466 | `Closeness (structural):` 0.199361
  * `Imports (Out-Degree: 8):` main.zig, builtin, limits.zig, shader.zig, std, main.zig, utils.zig, vulkan...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/sysgpu/sysgpu/interface.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 13.734)
- **Top Global Matches:** file_cluster_7: 13.734, file_cluster_12: 14.306, file_cluster_5: 14.616
- **Magnitude:** 1341.88 | **LOC:** 2696 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **4**; blast radius 62.557; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (7.9%)
- **Documentation Coverage:** 99.0751% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Export` **(Compute Cores)** (Impact: 30.9)
    * *Intent:* /// Exports C ABI function declarations for the given sysgpu.Interface implementation.
  * `assertDecl` **(Generic / Templated Code)** (Impact: 6.2)
  * `renderPassEncoderSetViewport` **(Many-Argument Workhorses)** (Impact: 3.3)
  * `bufferMapAsync` **(Parameter Forwarders)** (Impact: 3.1)
  * `commandEncoderCopyBufferToBuffer` **(Parameter Forwarders)** (Impact: 3.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 276`, Calls & Signatures With Arguments `args: 646`, Function Declarations `func_start: 432`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 216`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 433`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 7`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 62.557
  * `Betweenness (structural):` 0.189943 | `Closeness (structural):` 0.243933
  * `Imports (Out-Degree: 2):` main.zig, builtin, main.zig, root
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `src/sysgpu/opengl.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.782)
- **Top Global Matches:** file_cluster_12: 8.782, file_cluster_7: 9.877, file_cluster_5: 10.776
- **Magnitude:** 1062.04 | **LOC:** 2635 | **CtrlFlow:** 9.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 5.212; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (77.9%), Connectivity (formerly Api Exposure) (71.8%), Guard Balance (formerly Safety Score) (59.0%), Complexity Load (formerly Cognitive Load) (20.4%)
- **Documentation Coverage:** 91.075% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `execute` **(Defensive Guards)** (Impact: 94.4)
    * *Intent:* // Internal
  * `init` **(Many-Argument Workhorses)** (Impact: 57.2)
  * `applyState` **(Many-Argument Workhorses)** (Impact: 35.9)
  * `init` **(Defensive Guards)** (Impact: 19.5)
  * `messageCallback` **(Many-Argument Workhorses)** (Impact: 15.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Mitigated Memory Allocs:* 23 instances
* *Amplified Cascading Flux:* 44 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Manual Memory Allocation (weighted view):* 19
* *State Mutation (weighted view):* 202
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 205`, Structural Keywords (return/def/void/export) `structural_boundaries: 236`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 126`, Class / Struct Declarations `class_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 127`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 114`, TODO / Stub Markers `planned_debt: 14`
* *Architecture:* Public / Exported Surface `api: 143`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 201`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 69`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.212
  * `Betweenness (structural):` 0.016455 | `Closeness (structural):` 0.196103
  * `Imports (Out-Degree: 8):` builtin, limits.zig, c.zig, conv.zig, proc.zig, shader.zig, std, main.zig...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sysgpu/metal.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.903)
- **Top Global Matches:** file_cluster_12: 7.903, file_cluster_7: 9.55, file_cluster_5: 10.374
- **Magnitude:** 1061.62 | **LOC:** 2236 | **CtrlFlow:** 12.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 5.212; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (74.1%), Mutation Surface (formerly State Flux) (74.0%), Guard Balance (formerly Safety Score) (49.3%), Complexity Load (formerly Cognitive Load) (21.0%)
- **Documentation Coverage:** 91.075% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Many-Argument Workhorses)** (Impact: 65.0)
  * `setBindGroup` **(Many-Argument Workhorses)** (Impact: 44.3)
  * `init` **(Defensive Guards)** (Impact: 33.1)
  * `buildBindings` **(Defensive Guards)** (Impact: 27.6)
  * `init` **(Many-Argument Workhorses)** (Impact: 25.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Mitigated Memory Allocs:* 11 instances
* *Amplified Cascading Flux:* 38 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 22
* *State Mutation (weighted view):* 156
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 213`, Structural Keywords (return/def/void/export) `structural_boundaries: 194`, Calls & Signatures With Arguments `args: 133`, Function Declarations `func_start: 133`, Class / Struct Declarations `class_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 81`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 80`, TODO / Stub Markers `planned_debt: 22`
* *Architecture:* Public / Exported Surface `api: 150`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 212`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 51`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.212
  * `Betweenness (structural):` 0.006335 | `Closeness (structural):` 0.196103
  * `Imports (Out-Degree: 6):` limits.zig, conv.zig, objc, shader.zig, std, main.zig, utils.zig
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sysgpu/shader/codegen/spirv.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.608)
- **Top Global Matches:** file_cluster_12: 8.608, file_cluster_4: 8.784, file_cluster_5: 9.816
- **Magnitude:** 972.4 | **LOC:** 2826 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 3.406; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (32.7%), Connectivity (formerly Api Exposure) (23.1%), Mutation Surface (formerly State Flux) (17.8%), Debt Markers (formerly Tech Debt) (9.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emitBinaryAir` **(Many-Argument Workhorses)** (Impact: 86.3)
  * `emitVarProto` **(Many-Argument Workhorses)** (Impact: 68.5)
  * `emitFn` **(Many-Argument Workhorses)** (Impact: 65.2)
  * `emitFnVars` **(Defensive Guards)** (Impact: 28.5)
  * `emitBinary` **(Many-Argument Workhorses)** (Impact: 23.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Mitigated Memory Allocs:* 10 instances
* *Amplified Cascading Flux:* 13 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 292`, Structural Keywords (return/def/void/export) `structural_boundaries: 199`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 62`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 29`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 10`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 578`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 32`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.406
  * `Betweenness (structural):` 0.005552 | `Closeness (structural):` 0.145758
  * `Imports (Out-Degree: 3):` Air.zig, CodeGen.zig, Section.zig, spec.zig, std
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sysgpu/opengl/proc.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 16.882)
- **Top Global Matches:** file_cluster_14: 16.882, file_cluster_7: 19.082, file_cluster_5: 20.36
- **Magnitude:** 872.96 | **LOC:** 1461 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 2.392; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (98.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadVersion` **(Type Conversions)** (Impact: 51.5)
  * `removeOptional` **(Generic / Templated Code)** (Impact: 4.5)
  * `load` **(Type Conversions)** (Impact: 1.7)
  * `getProcAddress` **(Parameter Forwarders)** (Impact: 1.6)
  * `load` **(Type Conversions)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 774
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 662`, State Mutation `state_mutation: 662`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.392
  * `Betweenness (structural):` 0.002622 | `Closeness (structural):` 0.153081
  * `Imports (Out-Degree: 2):` main.zig, c.zig, std
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sysgpu/shader/Parser.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.449)
- **Top Global Matches:** file_cluster_4: 7.449, file_cluster_12: 7.938, file_cluster_15: 8.498
- **Magnitude:** 812.44 | **LOC:** 2055 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 4.415; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (66.5%), Guard Balance (formerly Safety Score) (28.1%), Connectivity (formerly Api Exposure) (17.6%), Complexity Load (formerly Cognitive Load) (14.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `attribute` **(Defensive Guards)** (Impact: 35.1)
  * `statement` **(Defensive Guards)** (Impact: 29.9)
  * `switchStatement` **(Defensive Guards)** (Impact: 27.3)
  * `parameterizeTemplates` **(Compute Cores)** (Impact: 24.5)
    * *Intent:* // Based on https://gpuweb.github.io/gpuweb/wgsl/#template-lists-sec
  * `typeSpecifierWithoutIdent` **(Defensive Guards)** (Impact: 21.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 272`, Structural Keywords (return/def/void/export) `structural_boundaries: 270`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 54`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 542`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.415
  * `Betweenness (structural):` 0.00113 | `Closeness (structural):` 0.191288
  * `Imports (Out-Degree: 4):` Ast.zig, ErrorList.zig, Token.zig, std, wgsl.zig
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/sysgpu/main.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 12.153)
- **Top Global Matches:** file_cluster_14: 12.153, file_cluster_7: 12.619, file_cluster_5: 14.377
- **Magnitude:** 732.58 | **LOC:** 1381 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 31.76; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (93.6%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (14.6%)
- **Documentation Coverage:** 91.075% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deviceCreateShaderModule` **(Defensive Guards)** (Impact: 26.5)
  * `createInstance` **(Type Conversions)** (Impact: 6.1)
  * `instanceRequestAdapter` **(Type Conversions)** (Impact: 5.1)
  * `adapterCreateDevice` **(Type Conversions)** (Impact: 3.9)
  * `commandEncoderFinish` **(Type Conversions)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 55 instances
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 3 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 118
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 218`, Function Declarations `func_start: 218`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 248`, Process Exit, Eval & Shell Execution `high_risk_execution: 173`, State Mutation `state_mutation: 12`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 221`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 73`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 31.76
  * `Betweenness (structural):` 0.321346 | `Closeness (structural):` 0.272762
  * `Imports (Out-Degree: 8):` build-options, builtin, d3d12.zig, metal.zig, opengl.zig, shader.zig, test.zig, std...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/module.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.252)
- **Top Global Matches:** file_cluster_5: 10.252, file_cluster_4: 11.243, file_cluster_12: 11.282
- **Magnitude:** 581.0 | **LOC:** 1021 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 5.177; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.5%), Mutation Surface (formerly State Flux) (56.6%), Guard Balance (formerly Safety Score) (55.0%)
- **Documentation Coverage:** 51.0288% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Objects` **(Many-Argument Workhorses)** (Impact: 84.6)
  * `Modules` **(Defensive Guards)** (Impact: 55.5)
  * `run` **(Defensive Guards)** (Impact: 34.5)
  * `Module` **(Defensive Guards)** (Impact: 32.9)
  * `ModuleTuple` **(Defensive Guards)** (Impact: 23.7)
    * *Intent:* /// Type-returning variant of merge()
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 15 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Async & Concurrency (weighted view):* 7
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 18`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 22`
* *Architecture:* Public / Exported Surface `api: 60`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Documentation Blocks `doc: 136`, Test Assertions `test: 3`, Locks & Synchronization `sync_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.177
  * `Betweenness (structural):` 0.005147 | `Closeness (structural):` 0.167152
  * `Imports (Out-Degree: 3):` StringTable.zig, graph.zig, main.zig, std
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sysgpu/shader/codegen/hlsl.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.31)
- **Top Global Matches:** file_cluster_4: 8.31, file_cluster_15: 9.042, file_cluster_0: 9.292
- **Magnitude:** 567.98 | **LOC:** 1190 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 3.406; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (19.0%), Guard Balance (formerly Safety Score) (16.4%), Debt Markers (formerly Tech Debt) (15.3%), Complexity Load (formerly Cognitive Load) (11.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emitFn` **(Defensive Guards)** (Impact: 53.4)
  * `emitGlobalVar` **(Defensive Guards)** (Impact: 41.3)
  * `emitStruct` **(Defensive Guards)** (Impact: 35.4)
  * `structMemberLessThan` **(Defensive Guards)** (Impact: 31.1)
  * `fnParamLessThan` **(Defensive Guards)** (Impact: 31.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 7 instances
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 7 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 176`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 10`, TODO / Stub Markers `planned_debt: 16`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 438`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.406
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.145758
  * `Imports (Out-Degree: 2):` Air.zig, CodeGen.zig, std
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sysgpu/shader/codegen/msl.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.143)
- **Top Global Matches:** file_cluster_15: 8.143, file_cluster_12: 8.153, file_cluster_4: 8.858
- **Magnitude:** 557.3 | **LOC:** 1221 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 3.406; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (21.2%), Debt Markers (formerly Tech Debt) (16.6%), Guard Balance (formerly Safety Score) (15.8%), Connectivity (formerly Api Exposure) (11.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gen` **(Many-Argument Workhorses)** (Impact: 50.7)
  * `emitFn` **(Defensive Guards)** (Impact: 48.0)
  * `emitTextureType` **(Defensive Guards)** (Impact: 21.7)
  * `emitCall` **(Defensive Guards)** (Impact: 16.9)
  * `emitUnaryIntrinsic` **(Defensive Guards)** (Impact: 15.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 9 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 165`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 71`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 11`, TODO / Stub Markers `planned_debt: 19`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 480`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.406
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.145758
  * `Imports (Out-Degree: 2):` Air.zig, CodeGen.zig, std
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sysaudio/wasapi.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 10.491)
- **Top Global Matches:** file_cluster_7: 10.491, file_cluster_14: 10.885, file_cluster_12: 11.853
- **Magnitude:** 504.98 | **LOC:** 1044 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 3.859; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (82.7%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (53.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createAudioClient` **(Many-Argument Workhorses)** (Impact: 65.7)
  * `refresh` **(Defensive Guards)** (Impact: 63.4)
  * `init` **(Defensive Guards)** (Impact: 24.7)
  * `getDefaultAudioEndpoint` **(Defensive Guards)** (Impact: 20.7)
  * `writeThread` **(Type Conversions)** (Impact: 18.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 10 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 16
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 94
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 136`, Structural Keywords (return/def/void/export) `structural_boundaries: 322`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 150`, State Mutation `state_mutation: 34`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 25`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.859
  * `Betweenness (structural):` 0.00069 | `Closeness (structural):` 0.119537
  * `Imports (Out-Degree: 4):` win32.zig, backends.zig, main.zig, std, util.zig
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sysgpu/shader/codegen/glsl.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.164)
- **Top Global Matches:** file_cluster_15: 8.164, file_cluster_12: 8.244, file_cluster_0: 8.616
- **Magnitude:** 415.7 | **LOC:** 904 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 3.406; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (15.9%), Mutation Surface (formerly State Flux) (15.8%), Debt Markers (formerly Tech Debt) (15.2%), Connectivity (formerly Api Exposure) (11.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emitFn` **(Defensive Guards)** (Impact: 40.1)
  * `gen` **(Many-Argument Workhorses)** (Impact: 40.0)
  * `emitGlobalVar` **(Defensive Guards)** (Impact: 23.1)
  * `emitReturn` **(Defensive Guards)** (Impact: 13.1)
  * `emitStruct` **(Defensive Guards)** (Impact: 12.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 4 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 59`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 6`, TODO / Stub Markers `planned_debt: 12`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 342`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.406
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.145758
  * `Imports (Out-Degree: 2):` Air.zig, CodeGen.zig, std
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/core/linux/Wayland.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.676)
- **Top Global Matches:** file_cluster_12: 9.676, file_cluster_7: 9.709, file_cluster_5: 11.041
- **Magnitude:** 415.62 | **LOC:** 993 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 3.089; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.6%), Guard Balance (formerly Safety Score) (66.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `registryHandleGlobal` **(Many-Argument Workhorses)** (Impact: 57.7)
  * `initWindow` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `seatHandleCapabilities` **(Many-Argument Workhorses)** (Impact: 20.3)
  * `keyboardHandleKeymap` **(Many-Argument Workhorses)** (Impact: 17.6)
  * `keyboardHandleKey` **(Many-Argument Workhorses)** (Impact: 14.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 8 instances
* *Amplified Cascading Flux:* 32 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 74`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 58`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 45`, TODO / Stub Markers `planned_debt: 14`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 19`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.089
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.113651
  * `Imports (Out-Degree: 3):` Core.zig, main.zig, Linux.zig, input-event-codes.h, std, wayland-client-protocol.h, wayland-idle-inhibit-unstable-v1-client-protocol.h, wayland-pointer-constraints-unstable-v1-client-protocol.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sysgpu/d3d12/conv.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.301)
- **Top Global Matches:** file_cluster_12: 6.301, file_cluster_7: 7.603, file_cluster_5: 8.303
- **Magnitude:** 402.94 | **LOC:** 738 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 2.392; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (70.3%), Guard Balance (formerly Safety Score) (61.7%)
- **Documentation Coverage:** 88.678% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dxgiFormatForTextureView` **(Compute Cores)** (Impact: 15.2)
  * `d3d12ResourceFlagsForTexture` **(Compute Cores)** (Impact: 14.8)
  * `d3d12RasterizerDesc` **(Defensive Guards)** (Impact: 13.7)
  * `d3d12DescriptorRangeType` **(Generic / Templated Code)** (Impact: 12.3)
  * `d3d12DepthStencilDesc` **(Type Conversions)** (Impact: 10.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 88
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 34`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.392
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.153472
  * `Imports (Out-Degree: 3):` main.zig, utils.zig, c.zig
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/math/vec.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.214)
- **Top Global Matches:** file_cluster_15: 7.214, file_cluster_0: 8.74, file_cluster_16: 9.197
- **Magnitude:** 395.6 | **LOC:** 1175 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 8.368; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (94.3%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (41.4%), Guard Balance (formerly Safety Score) (34.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `VecShared` **(Many-Argument Workhorses)** (Impact: 45.9)
  * `Vec3` **(Compute Cores)** (Impact: 10.4)
  * `Vec4` **(Generic / Templated Code)** (Impact: 8.2)
  * `maxScalar` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* // Returns the largest scalar of two vectors
  * `minScalar` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* // Returns the smallest scalar of two vectors
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 6`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 154`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 118`, Documentation Blocks `doc: 66`, Test Assertions `test: 86`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.368
  * `Betweenness (structural):` 0.001504 | `Closeness (structural):` 0.137317
  * `Imports (Out-Degree: 3):` main.zig, mat.zig, quat.zig, std
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/math/collision.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.885)
- **Top Global Matches:** file_cluster_4: 6.885, file_cluster_12: 9.534, file_cluster_15: 10.034
- **Magnitude:** 386.46 | **LOC:** 825 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 2.93; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (53.2%), Guard Balance (formerly Safety Score) (44.5%)
- **Documentation Coverage:** 29.4118% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `polygonPolygonContact` **(Many-Argument Workhorses)** (Impact: 37.9)
    * *Intent:* /// Compute a Contact report between polygon_a and polygon_b if they are colliding.
  * `collidesLine` **(Compute Cores)** (Impact: 22.0)
    * *Intent:* /// Returns true if a point is within the Line's threshold.
  * `collisionRect` **(Compute Cores)** (Impact: 20.0)
    * *Intent:* /// Get collision rectangle for two rectangles collision.
  * `circlePolygonContact` **(Many-Argument Workhorses)** (Impact: 17.4)
    * *Intent:* /// Compute a Contact report between a Circle and a polygon.
  * `collidesRect` **(Compute Cores)** (Impact: 13.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 155
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 57`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 112`, Documentation Blocks `doc: 42`, Test Assertions `test: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.93
  * `Betweenness (structural):` 5.8e-05 | `Closeness (structural):` 0.135152
  * `Imports (Out-Degree: 2):` testing.zig, main.zig, std
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sysgpu/shader/Tokenizer.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.645)
- **Top Global Matches:** file_cluster_8: 6.645, file_cluster_6: 17.069, file_cluster_3: 20.127
- **Magnitude:** 361.62 | **LOC:** 438 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 4.415; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.9%), Complexity Load (formerly Cognitive Load) (63.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `peek` **(Compute Cores)** (Impact: 99.3)
  * `init` **(Compute Cores)** (Impact: 4.5)
  * `next` **(Parameter Forwarders)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 245
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 99`, Commented-Out Code `dead_code: 8`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.415
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.194133
  * `Imports (Out-Degree: 1):` Token.zig, std
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/sysaudio/alsa.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.633)
- **Top Global Matches:** file_cluster_12: 7.633, file_cluster_7: 9.663, file_cluster_4: 10.156
- **Magnitude:** 359.38 | **LOC:** 838 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 8.45; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (58.1%), Mutation Surface (formerly State Flux) (51.3%), Guard Balance (formerly Safety Score) (51.0%), Concurrency Surface (formerly Concurrency) (50.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `refresh` **(Defensive Guards)** (Impact: 42.6)
  * `createStream` **(Many-Argument Workhorses)** (Impact: 41.3)
  * `deviceEventsLoop` **(Defensive Guards)** (Impact: 24.5)
  * `toAlsaFormat` **(Compute Cores)** (Impact: 14.6)
  * `init` **(Defensive Guards)** (Impact: 14.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 13 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 19
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 101`, Structural Keywords (return/def/void/export) `structural_boundaries: 148`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 17`
* *Architecture:* File & Network I/O `io: 25`, Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.45
  * `Betweenness (structural):` 0.020265 | `Closeness (structural):` 0.143216
  * `Imports (Out-Degree: 4):` main.zig, asoundlib.h, backends.zig, builtin, main.zig, std, util.zig
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/sysgpu/shader/Air.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.98)
- **Top Global Matches:** file_cluster_12: 6.98, file_cluster_5: 8.965, file_cluster_15: 9.304
- **Magnitude:** 339.68 | **LOC:** 1045 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **5**; blast radius 15.2; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (95.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.9%), Mutation Surface (formerly State Flux) (11.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolveConstExpr` **(Defensive Guards)** (Impact: 59.2)
  * `findFunction` **(Defensive Guards)** (Impact: 9.4)
  * `typeSize` **(Defensive Guards)** (Impact: 9.3)
  * `resolveInt` **(Defensive Guards)** (Impact: 9.3)
  * `mul` **(Compute Cores)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 2 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 74`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 92`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.2
  * `Betweenness (structural):` 0.009874 | `Closeness (structural):` 0.19186
  * `Imports (Out-Degree: 4):` Ast.zig, AstGen.zig, ErrorList.zig, std, wgsl.zig
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/sysaudio/coreaudio.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.525)
- **Top Global Matches:** file_cluster_12: 7.525, file_cluster_4: 9.386, file_cluster_7: 9.723
- **Magnitude:** 308.06 | **LOC:** 770 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 3.859; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (82.9%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (57.1%), Guard Balance (formerly Safety Score) (54.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `refresh` **(Many-Argument Workhorses)** (Impact: 43.7)
  * `createRecorder` **(Many-Argument Workhorses)** (Impact: 42.6)
  * `createPlayer` **(Many-Argument Workhorses)** (Impact: 24.0)
  * `captureCallback` **(Many-Argument Workhorses)** (Impact: 21.3)
  * `createStreamDesc` **(Type Conversions)** (Impact: 9.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 17 instances
* *Amplified Cascading Flux:* 19 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 25`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 27`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.859
  * `Betweenness (structural):` 2.5e-05 | `Closeness (structural):` 0.119537
  * `Imports (Out-Degree: 3):` AudioUnit.h, CoreAudio.h, backends.zig, builtin, main.zig, objc, std, util.zig
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sysaudio/main.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.586)
- **Top Global Matches:** file_cluster_12: 6.586, file_cluster_7: 8.337, file_cluster_5: 8.76
- **Magnitude:** 307.36 | **LOC:** 511 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **5**; blast radius 26.584; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (44.8%), Complexity Load (formerly Cognitive Load) (13.1%), Debt Markers (formerly Tech Debt) (10.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convertTo` **(Many-Argument Workhorses)** (Impact: 29.0)
  * `convertFrom` **(Many-Argument Workhorses)** (Impact: 29.0)
  * `init` **(Defensive Guards)** (Impact: 15.4)
  * `preferredFormat` **(Defensive Guards)** (Impact: 10.9)
    * *Intent:* // TODO: don't call this in backends. let the user use it
  * `sampleRate` **(Defensive Guards)** (Impact: 10.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 66`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.584
  * `Betweenness (structural):` 0.046553 | `Closeness (structural):` 0.178064
  * `Imports (Out-Degree: 3):` backends.zig, builtin, conv.zig, std, util.zig
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/sysaudio/tests/sine.zig` (ZIG) | Magnitude: 27.34 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Variable Declarations (core_var_decl: 23), snake_case Names (design_snake_case: 22), Defensive Checks (assert/try/guards) (safety: 17)
- `src/core/linux/Wayland.zig` (ZIG) | Magnitude: 415.62 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 739), Variable Declarations (core_var_decl: 176), Short Names (design_short_vars: 100), snake_case Names (design_snake_case: 82)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/sysgpu/shader/codegen/msl.zig` (ZIG) | Magnitude: 557.3 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 905), Defensive Checks (assert/try/guards) (safety: 480), Branches & Conditionals (branch: 165), Variable Declarations (core_var_decl: 73)
- `src/sysgpu/sysgpu/bind_group_layout.zig` (ZIG) | Magnitude: 39.5 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Variable Declarations (core_var_decl: 24), PascalCase Names (design_pascal_case: 21), Public / Exported Surface (api: 12)
- `src/sysgpu/shader/codegen/glsl.zig` (ZIG) | Magnitude: 415.7 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 634), Defensive Checks (assert/try/guards) (safety: 342), Branches & Conditionals (branch: 127), Pointers & Addressing (pointers: 61)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `examples/custom-renderer/Renderer.zig` (ZIG) | Magnitude: 31.26 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 112), Variable Declarations (core_var_decl: 35), snake_case Names (design_snake_case: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `src/sysaudio/jack.zig` (ZIG) | Magnitude: 200.48 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 322), Pointers & Addressing (pointers: 81), Calls & Signatures With Arguments (args: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 53)
- `src/StringTable.zig` (ZIG) | Magnitude: 33.64 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Variable Declarations (core_var_decl: 19), Defensive Checks (assert/try/guards) (safety: 17), Documentation Blocks (doc: 14)
- `src/sysaudio/tests/record.zig` (ZIG) | Magnitude: 14.62 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/gfx/font/native/Font.zig` -> Churn: **63.09%** | Cog Load: 30.5993% | Debt: 99.708%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/sysgpu/vulkan.zig` -> **Shail Patel** (100.0% isolated ownership) | Magnitude: 1390.82
- `src/module.zig` -> **OliveThePuffin** (100.0% isolated ownership) | Magnitude: 581.0
- `build.zig` -> **Emi** (100.0% isolated ownership) | Magnitude: 211.98
- `src/Audio.zig` -> **Emi** (100.0% isolated ownership) | Magnitude: 163.32
- `examples/glyphs/App.zig` -> **Emi** (100.0% isolated ownership) | Magnitude: 137.28

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/sysgpu/vulkan.zig` -> **Severity: 10.477** (Bridge: 0.1347 * Flux: 77.8064%)
- `src/sysgpu/main.zig` -> **Severity: 4.685** (Bridge: 0.3213 * Flux: 14.5808%)
- `src/sysgpu/sysgpu/main.zig` -> **Severity: 1.843** (Bridge: 0.1955 * Flux: 9.4286%)
- `src/Core.zig` -> **Severity: 1.424** (Bridge: 0.0346 * Flux: 41.1999%)
- `src/sysgpu/d3d12.zig` -> **Severity: 1.408** (Bridge: 0.0166 * Flux: 84.9716%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/sysgpu/main.zig` -> **Severity: 25.54** (Embedded: 0.2728 * Error Risk: 93.6346%)
- `src/sysgpu/sysgpu/interface.zig` -> **Severity: 19.515** (Embedded: 0.2439 * Error Risk: 80.0%)
- `src/sysgpu/sysgpu/main.zig` -> **Severity: 16.951** (Embedded: 0.3226 * Error Risk: 52.5426%)
- `src/sysgpu/sysgpu/buffer.zig` -> **Severity: 16.902** (Embedded: 0.229 * Error Risk: 73.7956%)
- `src/sysgpu/opengl/proc.zig` -> **Severity: 15.005** (Embedded: 0.1531 * Error Risk: 98.0178%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/sysgpu/sysgpu/interface.zig` -> **Severity: 6197.841** (Blast Radius: 62.557 * Doc Risk: 99.0751%)
- `src/sysgpu/sysgpu/main.zig` -> **Severity: 5225.995** (Blast Radius: 121.94 * Doc Risk: 42.8571%)
- `src/main.zig` -> **Severity: 4712.8** (Blast Radius: 47.128 * Doc Risk: 100.0%)
- `src/sysgpu/main.zig` -> **Severity: 2892.542** (Blast Radius: 31.76 * Doc Risk: 91.075%)
- `src/sysaudio/main.zig` -> **Severity: 2658.4** (Blast Radius: 26.584 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 10125 call pairs -- scoped 14.0%, unique 0.0%, ambiguous 10.9%, external 75.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| zig | 10121 | 14.0% | 0.0% | 10.9% | 75.1% |
| c | 2 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 113 source files by call graph, 0 headers by include count, 20 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/math/vec.zig` | 19 | 30 | 37 |
| `src/sysgpu/d3d12.zig` | 10 (+1 possible) | 26 | 14 |
| `src/sysaudio/main.zig` | 8 (+1 possible) | 19 | 5 |
| `src/sysgpu/sysgpu/device.zig` | 8 | 9 | 6 |
| `src/sysaudio/util.zig` | 7 (+22 possible) | 14 | 0 |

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
