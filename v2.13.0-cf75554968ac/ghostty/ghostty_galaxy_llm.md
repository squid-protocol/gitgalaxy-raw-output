# ARCHITECTURAL_BRIEF: ghostty
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/ghostty-org/ghostty` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1131 analyzed artifact(s), 221321 LOC.
- **Load-bearing artifact:** `src/quirks.zig` -- 113 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/terminal/main.zig` -- pulls in 42 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/stb/stb_image.h` at magnitude 9054.94 (structural weight, not risk).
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
| Total Artifacts | 5658 |
| Analyzed Artifacts (Scanned) | 1131 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 4527 |
| Total LOC | 221321 |
| Volatility Index | 0.005 |
| % Scanned of codebase = | 20.0% |
| Dominant Lang | ZIG |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6844 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1184 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 37.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.2266 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 64 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| ZIG | 670 | 174220 | 59.2% |
| SWIFT | 174 | 24026 | 15.4% |
| CPP | 50 | 12124 | 4.4% |
| MARKDOWN | 47 | 0 | 4.2% |
| NIX | 29 | 1281 | 2.6% |
| JSON | 27 | 882 | 2.4% |
| C | 25 | 1075 | 2.2% |
| YAML | 24 | 3481 | 2.1% |
| BLP | 21 | 1157 | 1.9% |
| GLSL | 15 | 583 | 1.3% |
| PLAINTEXT | 13 | 0 | 1.1% |
| XML | 12 | 0 | 1.1% |
| SHELL | 10 | 739 | 0.9% |
| OBJECTIVE-C | 5 | 61 | 0.4% |
| CSS | 4 | 111 | 0.4% |
| HTML | 2 | 952 | 0.2% |
| TD | 1 | 201 | 0.1% |
| MAKEFILE | 1 | 19 | 0.1% |
| PYTHON | 1 | 409 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 1131 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 27%, Declarative / Non-Code 20%, Data / Markup / Trivial 18%, Large Core Modules (3) 9%, Type Conversions Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1071 | 94.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 60 | 5.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 4527*

**Composition by Extension & Reason:**
- `no_extension`: 3339x Excluded (Binary Format Detected), 361x Unsupported Format (.undeterminable), 308x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.txt`: 235x Excluded (ignored directory: build)
- `.png`: 92x Excluded (Explicitly Denied Extension: '.png')
- `.zig`: 36x Excluded (ignored directory: build), 11x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 2775 LOC)
- `.po`: 29x Excluded (Unsupported Extension: '.po')
- `.ttf`: 15x Excluded (Explicitly Denied Extension: '.ttf')
- `.md`: 4x Excluded (ignored directory: build), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: dist)
- `.h`: 4x Excluded (ignored directory: vendor), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 2371 LOC)
- `.in`: 6x Excluded (ignored directory: dist)
- `.py`: 3x Excluded (ignored directory: dist), 1x Excluded (Embedded Hex Payload: 20820 hex tokens in 10450 LOC), 1x Excluded (ignored directory: vendor)
- `.nu`: 3x Excluded (Unsupported Extension: '.nu'), 1x Excluded (ignored directory: vendor)
- `.yml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Zero-Density Threshold (LOC: 65, Signals: 0)
- `.zon`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.data`: 3x Excluded (Binary Format Detected)
- `.nix`: 1x Excluded (Machine-Generated Source Code Signature: 382 LOC), 1x Excluded (Machine-Generated Source Code Signature: 4 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 96.7 | 7.2 | 4.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.9 | 26.6 | 32.2 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 10.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 8.2 | 2.4 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 27.8 | 21.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 3.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 21.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.8 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.7 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 7.7 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 37.3 | 21.2 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 6504 | 483 | 10 | `src/terminal/Terminal.zig` |
| cleanup | 5631 | 311 | 6 | `src/terminal/Terminal.zig` |
| guards | 33098 | 706 | 51 | `src/terminal/Terminal.zig` |
| danger | 4472 | 436 | 10 | `src/terminal/c/terminal.zig` |
| concurrency | 921 | 119 | 1 | `src/Surface.zig` |
| connectivity | 7450 | 702 | 17 | `src/config/Config.zig` |
| io | 483 | 145 | 1 | `src/cli/ssh-cache/DiskCache.zig` |
| crypto | 0 | 0 | 0 | - |
| ipc | 182 | 56 | 0 | `macos/Sources/Ghostty/Ghostty.App.swift` |
| time | 20 | 9 | 0 | `macos/Sources/Features/QuickTerminal/QuickTerminalScreenStateCache.swift` |
| serialization | 19 | 7 | 0 | `macos/Tests/ColorizedGhosttyIconTests.swift` |
| regex | 69 | 24 | 0 | `src/config/Config.zig` |
| events | 648 | 224 | 1 | `macos/Sources/Ghostty/Ghostty.App.swift` |
| tests | 3868 | 258 | 6 | `src/terminal/Terminal.zig` |
| docs | 20847 | 665 | 40 | `src/config/Config.zig` |
| debt | 783 | 194 | 1 | `.github/workflows/release-tip.yml` |
| mutation | 49933 | 907 | 83 | `src/terminal/PageList.zig` |
| dead_code | 1004 | 259 | 2 | `src/font/shaper/harfbuzz.zig` |
| credential | 33 | 9 | 0 | `flatpak/zig-packages.json` |
| threat | 39 | 8 | 0 | `src/terminal/Terminal.zig` |
| ml_ai | 1591 | 195 | 2 | `src/terminal/color.zig` |
| ui | 949 | 123 | 1 | `macos/Sources/Ghostty/Surface View/SurfaceView.swift` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/cli/ssh-cache/DiskCache.zig` (Hits: 30)
- `src/config/Config.zig` (Hits: 25)
- `src/os/systemd.zig` (Hits: 21)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **quirks.zig** (`src/quirks.zig`) — 113 inbound connections
2. **main.zig** (`src/terminal/main.zig`) — 51 inbound connections
3. **main.zig** (`src/font/main.zig`) — 49 inbound connections
4. **config.zig** (`src/config.zig`) — 46 inbound connections
5. **main.zig** (`src/os/main.zig`) — 41 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **main.zig** (`src/terminal/main.zig`) — 42 outbound dependencies
2. **application.zig** (`src/apprt/gtk/class/application.zig`) — 38 outbound dependencies
3. **surface.zig** (`src/apprt/gtk/class/surface.zig`) — 36 outbound dependencies
4. **main_ghostty.zig** (`src/main_ghostty.zig`) — 34 outbound dependencies
5. **Config.zig** (`src/config/Config.zig`) — 31 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `findSurface` **(Stateful Encapsulated Methods)** (@ `macos/Sources/Ghostty/Ghostty.App.swift`) -> Impact: **871.0** | LOC: 2232
  * *Intent:* /// Called when a callback needs access to a specific surface. This should return nil /// when the surface is no longer valid.
- `Renderer` **(Many-Argument Workhorses)** (@ `src/renderer/generic.zig`) -> Impact: **625.7** | LOC: 3294
  * *Intent:* /// : one or more `Step`s applied to the same target(s), /// [ Step ] - - - - each describing the input buffers and textures and /// : the vertex/frag...
- `Stream` **(Many-Argument Workhorses)** (@ `src/terminal/stream.zig`) -> Impact: **598.5** | LOC: 1957
  * *Intent:* /// /// fn(comptime action: Action.Key, value: Action.Value(action)) void /// /// The handler type T can choose to react to whatever actions it cares ...
- `csiDispatch` **(Many-Argument Workhorses)** (@ `src/terminal/stream.zig`) -> Impact: **506.7** | LOC: 1162
- `rebuildRow` **(Many-Argument Workhorses)** (@ `src/renderer/generic.zig`) -> Impact: **316.4** | LOC: 447
- `stbi__create_png_image_raw` **(Many-Argument Workhorses)** (@ `src/stb/stb_image.h`) -> Impact: **265.6** | LOC: 211
  * *Intent:* // create the png data from post-deflated data
- `stbi__bmp_load` **(Many-Argument Workhorses)** (@ `src/stb/stb_image.h`) -> Impact: **250.9** | LOC: 202
- `SplitTree` **(Many-Argument Workhorses)** (@ `src/datastruct/split_tree.zig`) -> Impact: **242.5** | LOC: 1315
  * *Intent:* /// view. The Allocator will be the allocator provided to the tree /// operation. /// /// - `fn eql(*const View, *const View) bool` - Check if two vie...
- `stbi__parse_png_file` **(Many-Argument Workhorses)** (@ `src/stb/stb_image.h`) -> Impact: **211.1** | LOC: 182
- `HashMapUnmanaged` **(Many-Argument Workhorses)** (@ `src/terminal/hash_map.zig`) -> Impact: **187.1** | LOC: 782
  * *Intent:* /// Fork of stdlib.HashMap as of Zig 0.12 modified to use offsets for /// the key/values pointer. The metadata is still a pointer to limit /// the amo...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/terminal` | 45 | 14420.4 | 7.68% | 5.57% |
| `src/stb` | 4 | 11112.56 | 40.11% | 5.75% |
| `src/apprt/gtk/class` | 22 | 5195.64 | 5.48% | 10.2% |
| `src` | 28 | 3777.46 | 5.69% | 9.23% |
| `src/renderer` | 17 | 3451.86 | 5.2% | 3.63% |
| `macos/Sources/Ghostty` | 16 | 3275.14 | 14.09% | 31.42% |
| `src/config` | 19 | 2518.94 | 3.62% | 5.06% |
| `src/font` | 19 | 2427.96 | 7.28% | 4.99% |
| `src/cli` | 24 | 2206.94 | 8.18% | 5.48% |
| `src/input` | 16 | 2082.62 | 4.23% | 2.72% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `macos/Sources/Features/Update/UpdateDriver.swift` -> **99.9998%** Exposure
- `macos/Sources/Ghostty/Ghostty.Inspector.swift` -> **99.9998%** Exposure
- `.github/workflows/release-tip.yml` -> **99.9976%** Exposure
- `macos/Sources/Features/About/AboutController.swift` -> **99.9925%** Exposure
- `macos/Sources/Features/QuickTerminal/QuickTerminalWindow.swift` -> **99.9665%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/shell-integration/bash/bash-preexec.sh` -> **100.0%** Exposure
- `src/shell-integration/bash/ghostty.bash` -> **100.0%** Exposure
- `src/config/c_get.zig` -> **100.0%** Exposure
- `src/config/key.zig` -> **100.0%** Exposure
- `src/datastruct/intrusive_linked_list.zig` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `macos/Sources/Ghostty/Surface View/SurfaceView_AppKit.swift` -> **54** Orphaned Functions | **0** Duplicates
- `macos/Tests/Splits/SplitTreeTests.swift` -> **50** Orphaned Functions | **0** Duplicates
- `macos/Sources/Features/Terminal/BaseTerminalController.swift` -> **48** Orphaned Functions | **0** Duplicates
- `macos/Tests/Ghostty/ConfigTests.swift` -> **36** Orphaned Functions | **0** Duplicates
- `src/terminal/stream_terminal.zig` -> **0** Orphaned Functions | **30** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `11` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2914` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/stb/stb_image.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.654)
- **Top Global Matches:** file_cluster_4: 6.654, file_cluster_6: 7.932, file_cluster_15: 14.208
- **Magnitude:** 9054.94 | **LOC:** 7988 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 0.669; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.3%), Complexity Load (formerly Cognitive Load) (81.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stbi__create_png_image_raw` **(Many-Argument Workhorses)** (Impact: 265.6)
    * *Intent:* // create the png data from post-deflated data
  * `stbi__bmp_load` **(Many-Argument Workhorses)** (Impact: 250.9)
  * `stbi__parse_png_file` **(Many-Argument Workhorses)** (Impact: 211.1)
  * `load_jpeg_image` **(Many-Argument Workhorses)** (Impact: 182.0)
  * `stbi__psd_load` **(Many-Argument Workhorses)** (Impact: 171.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 1515 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 4782
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1386`, Structural Keywords (return/def/void/export) `structural_boundaries: 802`, Calls & Signatures With Arguments `args: 242`, Function Declarations `func_start: 258`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 58`, State Mutation `state_mutation: 1752`, Commented-Out Code `dead_code: 12`, TODO / Stub Markers `planned_debt: 11`, FIXME / HACK Markers `fragile_debt: 25`
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Immutability (const/readonly/final) `immutability_locks: 108`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.669
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.050097
  * `Imports (Out-Degree: 0):` arm_neon.h, assert.h, emmintrin.h, intrin.h, limits.h, math.h, stdarg.h, stddef.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/terminal/PageList.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.62)
- **Top Global Matches:** file_cluster_4: 6.62, file_cluster_6: 10.2, file_cluster_12: 11.908
- **Magnitude:** 3336.06 | **LOC:** 14608 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **15**; blast radius 1.5; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.8%), Connectivity (formerly Api Exposure) (74.8%), Guard Balance (formerly Safety Score) (35.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.9%)
- **Documentation Coverage:** 22.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `writeCell` **(Many-Argument Workhorses)** (Impact: 92.2)
    * *Intent:* /// Write a cell. On error, this will not unwrite the cell but /// the cell may be incomplete (but v...
  * `eraseRowBounded` **(Many-Argument Workhorses)** (Impact: 89.6)
    * *Intent:* /// A variant of eraseRow that shifts only a bounded number of following /// rows up, filling the sp...
  * `diagram` **(Defensive Guards)** (Impact: 80.5)
    * *Intent:* /// ... | | /// 50 | foo | /// ... | | /// +--------+ ACTIVE /// 124 | | | 0 /// 125 |Text | | 1 ///...
  * `scroll` **(Many-Argument Workhorses)** (Impact: 69.3)
    * *Intent:* /// Scroll the viewport. This will never create new scrollback, allocate /// pages, etc. This can on...
  * `reflowRow` **(Many-Argument Workhorses)** (Impact: 68.0)
    * *Intent:* /// Reflow the provided row in to this cursor.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 423 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 1489
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 842`, Structural Keywords (return/def/void/export) `structural_boundaries: 1108`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 116`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 128`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 643`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* Public / Exported Surface `api: 104`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2295`, Documentation Blocks `doc: 534`, Test Assertions `test: 208`, Resource Cleanup (close/free/dispose) `cleanup: 243`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.5
  * `Betweenness (structural):` 0.001454 | `Closeness (structural):` 0.081692
  * `Imports (Out-Degree: 12):` main.zig, fastmem.zig, mach.zig, quirks.zig, tripwire.zig, builtin, color.zig, highlight.zig...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `macos/Sources/Ghostty/Ghostty.App.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.651)
- **Top Global Matches:** file_cluster_4: 8.651, file_cluster_9: 10.207, file_cluster_16: 10.422
- **Magnitude:** 2389.54 | **LOC:** 2241 | **CtrlFlow:** 30.5% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 0.415; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (64.2%), Concurrency Surface (formerly Concurrency) (62.6%), Complexity Load (formerly Cognitive Load) (46.0%)
- **Documentation Coverage:** 87.619% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `findSurface` **(Stateful Encapsulated Methods)** (Impact: 871.0)
    * *Intent:* /// Called when a callback needs access to a specific surface. This should return nil /// when the s...
  * `action` **(Many-Argument Workhorses)** (Impact: 148.2)
    * *Intent:* // MARK: Actions (macOS)
  * `commandFinished` **(Many-Argument Workhorses)** (Impact: 49.8)
  * `promptTitle` **(Defensive Guards)** (Impact: 40.4)
  * `toggleFloatWindow` **(Stateful Encapsulated Methods)** (Impact: 31.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 40 instances
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 40 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 11
* *Async & Concurrency (weighted view):* 56
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 535`, Structural Keywords (return/def/void/export) `structural_boundaries: 394`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 51`, State Mutation `state_mutation: 51`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 193`, Documentation Blocks `doc: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.415
  * `Betweenness (structural):` 2e-05 | `Closeness (structural):` 0.001768
  * `Imports (Out-Degree: 8):` GhosttyKit, SwiftUI, UserNotifications
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/Surface.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.241)
- **Top Global Matches:** file_cluster_4: 6.241, file_cluster_6: 10.085, file_cluster_12: 11.769
- **Magnitude:** 2072.92 | **LOC:** 6640 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 45.5%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **20**; blast radius 1.554; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (69.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (58.2%), Mutation Surface (formerly State Flux) (56.2%), Guard Balance (formerly Safety Score) (37.8%)
- **Documentation Coverage:** 29.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mouseButtonCallback` **(Many-Argument Workhorses)** (Impact: 174.4)
    * *Intent:* /// Called for mouse button press/release events. This will return true /// if the mouse event was c...
  * `performBindingAction` **(Many-Argument Workhorses)** (Impact: 144.9)
    * *Intent:* /// Perform a binding action. A binding is a keybinding. This function /// must be called from the G...
  * `mouseSelection` **(Many-Argument Workhorses)** (Impact: 120.9)
    * *Intent:* /// Calculates the appropriate selection given pins and pixel x positions for /// the click point an...
  * `keyCallback` **(Many-Argument Workhorses)** (Impact: 80.6)
    * *Intent:* /// Called for any key events. This handles keybindings, encoding and /// sending to the terminal, e...
  * `maybeHandleBinding` **(Many-Argument Workhorses)** (Impact: 79.5)
    * *Intent:* /// Maybe handles a binding for a given event and if so returns the effect. /// Returns null if the ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 72 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 21
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 290
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 534`, Structural Keywords (return/def/void/export) `structural_boundaries: 572`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 97`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 51`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 146`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 49`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 732`, Documentation Blocks `doc: 368`, Test Assertions `test: 5`, Locks & Synchronization `sync_locks: 94`, Resource Cleanup (close/free/dispose) `cleanup: 84`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.554
  * `Betweenness (structural):` 0.008859 | `Closeness (structural):` 0.074038
  * `Imports (Out-Degree: 21):` App.zig, Command.zig, apprt.zig, builtin, config.zig, main.zig, main.zig, global.zig...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `src/stb/stb_image_resize.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.844)
- **Top Global Matches:** file_cluster_6: 7.844, file_cluster_4: 8.45, file_cluster_12: 15.072
- **Magnitude:** 2027.86 | **LOC:** 2635 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 0.669; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.2%), Guard Balance (formerly Safety Score) (77.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stbir__encode_scanline` **(Many-Argument Workhorses)** (Impact: 144.4)
  * `stbir__decode_scanline` **(Many-Argument Workhorses)** (Impact: 105.3)
  * `stbir__resize_allocated` **(Many-Argument Workhorses)** (Impact: 74.1)
  * `stbir__normalize_downsample_coefficients` **(Many-Argument Workhorses)** (Impact: 61.9)
  * `stbir__resample_horizontal_downsample` **(Many-Argument Workhorses)** (Impact: 46.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 321 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 1050
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 322`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 67`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 408`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 42`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.669
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.050097
  * `Imports (Out-Degree: 0):` assert.h, math.h, stdint.h, stdlib.h, string.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/renderer/generic.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.412)
- **Top Global Matches:** file_cluster_4: 8.412, file_cluster_12: 11.638, file_cluster_6: 11.834
- **Magnitude:** 1926.58 | **LOC:** 3375 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **23**; blast radius 0.774; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.6%), Connectivity (formerly Api Exposure) (57.6%), Guard Balance (formerly Safety Score) (48.8%), Complexity Load (formerly Cognitive Load) (17.4%)
- **Documentation Coverage:** 27.2727% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Renderer` **(Many-Argument Workhorses)** (Impact: 625.7)
    * *Intent:* /// : one or more `Step`s applied to the same target(s), /// [ Step ] - - - - each describing the in...
  * `rebuildRow` **(Many-Argument Workhorses)** (Impact: 316.4)
  * `rebuildCells` **(Many-Argument Workhorses)** (Impact: 118.0)
    * *Intent:* /// Convert the terminal state to GPU cells stored in CPU memory. These /// are then synced to the G...
  * `drawFrame` **(Many-Argument Workhorses)** (Impact: 71.8)
    * *Intent:* /// Draw the frame to the screen. /// /// If `sync` is true, this will synchronously block until ///...
  * `updateFrame` **(Many-Argument Workhorses)** (Impact: 65.1)
    * *Intent:* /// Update the frame data.
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 71 instances
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 263
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 301`, Structural Keywords (return/def/void/export) `structural_boundaries: 192`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 65`, State Mutation `state_mutation: 121`, Commented-Out Code `dead_code: 15`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 38`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 233`, Documentation Blocks `doc: 227`, Locks & Synchronization `sync_locks: 28`, Resource Cleanup (close/free/dispose) `cleanup: 66`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.774
  * `Betweenness (structural):` 0.005287 | `Closeness (structural):` 0.074335
  * `Imports (Out-Degree: 20):` Surface.zig, apprt.zig, config.zig, file_type.zig, main.zig, nerd_font_attributes.zig, input.zig, math.zig...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/terminal/stream.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.829)
- **Top Global Matches:** file_cluster_4: 7.829, file_cluster_12: 9.079, file_cluster_15: 9.211
- **Magnitude:** 1833.22 | **LOC:** 3450 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **17**; blast radius 0.554; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.7%), Debt Markers (formerly Tech Debt) (55.7%), Guard Balance (formerly Safety Score) (45.7%)
- **Documentation Coverage:** 85.6% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Stream` **(Many-Argument Workhorses)** (Impact: 598.5)
    * *Intent:* /// /// fn(comptime action: Action.Key, value: Action.Value(action)) void /// /// The handler type T...
  * `csiDispatch` **(Many-Argument Workhorses)** (Impact: 506.7)
  * `escDispatch` **(Many-Argument Workhorses)** (Impact: 88.0)
  * `nextNonUtf8` **(Many-Argument Workhorses)** (Impact: 30.8)
    * *Intent:* /// Process the next character and call any callbacks if necessary. /// /// This assumes that we're ...
  * `nextSliceCapped` **(Many-Argument Workhorses)** (Impact: 28.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 114
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 432`, Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 56`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 54`, TODO / Stub Markers `planned_debt: 9`, Duplicated Logic `duplicate_logic: 18`
* *Architecture:* Public / Exported Surface `api: 91`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 187`, Documentation Blocks `doc: 67`, Test Assertions `test: 38`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.554
  * `Betweenness (structural):` 0.003197 | `Closeness (structural):` 0.077813
  * `Imports (Out-Degree: 16):` quirks.zig, main.zig, Parser.zig, UTF8Decoder.zig, ansi.zig, charsets.zig, csi.zig, device_attributes.zig...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/config/Config.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.936)
- **Top Global Matches:** file_cluster_12: 7.936, file_cluster_15: 8.427, file_cluster_4: 8.762
- **Magnitude:** 1689.88 | **LOC:** 10888 | **CtrlFlow:** 8.4% | **Authorship Centralization:** 43.8%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **31**; blast radius 8.923; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (90.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (70.1%), Mutation Surface (formerly State Flux) (30.8%), Guard Balance (formerly Safety Score) (25.4%)
- **Documentation Coverage:** 42.3729% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `finalize` **(Defensive Guards)** (Impact: 76.5)
    * *Intent:* /// Call this once after you are done setting configuration. This /// is idempotent but will waste m...
  * `calculate` **(Defensive Guards)** (Impact: 41.4)
  * `parseCLI` **(Many-Argument Workhorses)** (Impact: 37.3)
  * `parseCLI` **(Defensive Guards)** (Impact: 33.3)
  * `loadRecursiveFiles` **(Defensive Guards)** (Impact: 27.9)
    * *Intent:* /// Load and parse the config files that were added in the "config-file" key.
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 71 instances
* *Amplified Cascading Flux:* 48 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 443`, Structural Keywords (return/def/void/export) `structural_boundaries: 867`, Calls & Signatures With Arguments `args: 149`, Function Declarations `func_start: 149`, Class / Struct Declarations `class_start: 96`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 59`, State Mutation `state_mutation: 84`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 7`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* File & Network I/O `io: 25`, Public / Exported Surface `api: 229`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1276`, Documentation Blocks `doc: 3601`, Test Assertions `test: 127`, Resource Cleanup (close/free/dispose) `cleanup: 161`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.923
  * `Betweenness (structural):` 0.018583 | `Closeness (structural):` 0.094832
  * `Imports (Out-Degree: 28):` build_config.zig, cli.zig, comparison.zig, main.zig, global.zig, input.zig, key_mods.zig, main.zig...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `src/terminal/Terminal.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.824)
- **Top Global Matches:** file_cluster_4: 7.824, file_cluster_6: 9.692, file_cluster_12: 13.829
- **Magnitude:** 1474.46 | **LOC:** 13090 | **CtrlFlow:** 5.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **24**; blast radius 1.844; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (71.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.0%), Mutation Surface (formerly State Flux) (34.1%)
- **Documentation Coverage:** 9.0164% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `print` **(Many-Argument Workhorses)** (Impact: 134.7)
  * `printCell` **(Many-Argument Workhorses)** (Impact: 60.4)
  * `insertLines` **(Many-Argument Workhorses)** (Impact: 42.1)
    * *Intent:* /// /// This unsets the pending wrap state without wrapping. If the current cursor /// position is o...
  * `deleteLines` **(Many-Argument Workhorses)** (Impact: 41.5)
    * *Intent:* /// filled with empty lines. /// /// If the current cursor position is outside of the current scroll...
  * `printAttributes` **(Defensive Guards)** (Impact: 38.6)
    * *Intent:* /// Print the active attributes as a string. This is used to respond to DECRQSS /// requests. /// //...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Mitigated Memory Allocs:* 284 instances
* *Amplified Cascading Flux:* 108 instances
* *Api Near Db Sink:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 411
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 496`, Structural Keywords (return/def/void/export) `structural_boundaries: 1197`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 95`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 195`, Commented-Out Code `dead_code: 8`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 70`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3390`, Documentation Blocks `doc: 318`, Test Assertions `test: 372`, Resource Cleanup (close/free/dispose) `cleanup: 671`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.844
  * `Betweenness (structural):` 0.004616 | `Closeness (structural):` 0.082174
  * `Imports (Out-Degree: 21):` quirks.zig, main.zig, Screen.zig, ScreenSet.zig, Tabstops.zig, ansi.zig, charsets.zig, color.zig...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `src/apprt/gtk/class/surface.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.93)
- **Top Global Matches:** file_cluster_12: 6.93, file_cluster_15: 7.85, file_cluster_16: 9.354
- **Magnitude:** 1408.44 | **LOC:** 4041 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 44.4%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **36**; blast radius 1.158; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (90.5%), Mutation Surface (formerly State Flux) (62.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (51.0%), Guard Balance (formerly Safety Score) (45.2%)
- **Documentation Coverage:** 63.3166% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `keyEvent` **(Many-Argument Workhorses)** (Impact: 82.6)
    * *Intent:* /// /// We set some state to note we're in a key event (self.in_keyevent) /// because some of the in...
  * `dtDrop` **(Many-Argument Workhorses)** (Impact: 36.1)
  * `filterSnapPaths` **(Defensive Guards)** (Impact: 31.2)
    * *Intent:* /// Filter out environment variables that start with forbidden prefixes.
  * `set` **(Many-Argument Workhorses)** (Impact: 31.2)
    * *Intent:* /// Set the clipboard contents.
  * `gcMouseUp` **(Many-Argument Workhorses)** (Impact: 29.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 62 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 211
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 297`, Structural Keywords (return/def/void/export) `structural_boundaries: 284`, Calls & Signatures With Arguments `args: 132`, Function Declarations `func_start: 132`, Class / Struct Declarations `class_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 87`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 160`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 281`, Documentation Blocks `doc: 198`, Test Assertions `test: 5`, Resource Cleanup (close/free/dispose) `cleanup: 46`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.158
  * `Betweenness (structural):` 0.007547 | `Closeness (structural):` 0.054249
  * `Imports (Out-Degree: 32):` Surface.zig, apprt.zig, build_config.zig, config.zig, main.zig, main.zig, input.zig, i18n.zig...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/terminal/Screen.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.521)
- **Top Global Matches:** file_cluster_4: 6.521, file_cluster_6: 10.138, file_cluster_15: 12.168
- **Magnitude:** 1396.56 | **LOC:** 10353 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **21**; blast radius 1.526; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (70.7%), Mutation Surface (formerly State Flux) (48.5%), Guard Balance (formerly Safety Score) (28.8%), Debt Markers (formerly Tech Debt) (9.4%)
- **Documentation Coverage:** 17.3554% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `selectLine` **(Many-Argument Workhorses)** (Impact: 58.3)
    * *Intent:* /// Select the line under the given point. This will select across soft-wrapped /// lines and will o...
  * `clearCells` **(Many-Argument Workhorses)** (Impact: 55.9)
    * *Intent:* /// Clear the cells with the blank cell. /// /// This takes care to handle cleaning up graphemes and...
  * `promptClickLine` **(Many-Argument Workhorses)** (Impact: 51.5)
    * *Intent:* /// Determine the inputs required to move from the cursor to the given /// click location. If the cu...
  * `testWriteString` **(Many-Argument Workhorses)** (Impact: 48.6)
    * *Intent:* /// This is basically a really jank version of Terminal.printString. We /// have to reimplement it h...
  * `clone` **(Many-Argument Workhorses)** (Impact: 42.1)
    * *Intent:* /// is only for read-only operations, it is better to not have any /// hyperlink state. Note that al...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 104 instances
* *State Mutation (weighted view):* 420
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 308`, Structural Keywords (return/def/void/export) `structural_boundaries: 1004`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, State Mutation `state_mutation: 212`, Commented-Out Code `dead_code: 16`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 10`
* *Architecture:* Public / Exported Surface `api: 74`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1774`, Documentation Blocks `doc: 383`, Test Assertions `test: 184`, Resource Cleanup (close/free/dispose) `cleanup: 513`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.526
  * `Betweenness (structural):` 0.001278 | `Closeness (structural):` 0.081632
  * `Imports (Out-Degree: 19):` fastmem.zig, quirks.zig, tripwire.zig, main.zig, PageList.zig, Selection.zig, StringMap.zig, ansi.zig...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `macos/Sources/Ghostty/Surface View/SurfaceView_AppKit.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.299)
- **Top Global Matches:** file_cluster_4: 7.299, file_cluster_15: 8.027, file_cluster_16: 8.261
- **Magnitude:** 1211.7 | **LOC:** 2352 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 42.9%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.336; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Concurrency Surface (formerly Concurrency) (96.6%), Debt Markers (formerly Tech Debt) (95.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 88.0282% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `performKeyEquivalent` **(Compute Cores)** (Impact: 35.8)
    * *Intent:* /// Special case handling for some control keys
  * `init` **(Many-Argument Workhorses)** (Impact: 33.6)
  * `keyDown` **(Compute Cores)** (Impact: 32.9)
  * `setCursorShape` **(Compute Cores)** (Impact: 28.1)
  * `flagsChanged` **(Compute Cores)** (Impact: 26.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 106 instances
* *Async & Concurrency (weighted view):* 104
* *State Mutation (weighted view):* 371
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 295`, Structural Keywords (return/def/void/export) `structural_boundaries: 421`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 159`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 54`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 50`, Async & Concurrency `concurrency: 29`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 132`, Documentation Blocks `doc: 81`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.336
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` AppKit, Combine, CoreText, GhosttyKit, SwiftUI, UserNotifications
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/terminal/page.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.204)
- **Top Global Matches:** file_cluster_4: 8.204, file_cluster_12: 9.585, file_cluster_15: 11.71
- **Magnitude:** 933.98 | **LOC:** 3919 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **12**; blast radius 1.614; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (88.9%), Connectivity (formerly Api Exposure) (80.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (42.2%)
- **Documentation Coverage:** 10.3448% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `verifyIntegrity` **(Many-Argument Workhorses)** (Impact: 82.4)
    * *Intent:* /// Verifies the integrity of the page data. This is not fast, /// but it is useful for assertions, ...
  * `clonePartialRowFrom` **(Many-Argument Workhorses)** (Impact: 73.1)
    * *Intent:* /// Clone a single row from another page into this page, supporting /// partial copy. cloneRowFrom c...
  * `clearCells` **(Many-Argument Workhorses)** (Impact: 53.0)
    * *Intent:* /// Clear the cells in the given row. This will reclaim memory used /// by graphemes and styles. Not...
  * `moveCells` **(Many-Argument Workhorses)** (Impact: 40.3)
    * *Intent:* /// Move a cell from one location to another. This will replace the /// previous contents with a bla...
  * `swapCells` **(Many-Argument Workhorses)** (Impact: 36.8)
    * *Intent:* /// Swap two cells within the same row as quickly as possible.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 81 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 294
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 245`, Structural Keywords (return/def/void/export) `structural_boundaries: 280`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 74`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 132`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 78`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 405`, Documentation Blocks `doc: 374`, Test Assertions `test: 48`, Resource Cleanup (close/free/dispose) `cleanup: 71`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.614
  * `Betweenness (structural):` 0.001367 | `Closeness (structural):` 0.085912
  * `Imports (Out-Degree: 9):` fastmem.zig, quirks.zig, bitmap_allocator.zig, builtin, color.zig, hash_map.zig, hyperlink.zig, kitty.zig...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `src/apprt/gtk/class/application.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.944)
- **Top Global Matches:** file_cluster_12: 5.944, file_cluster_15: 7.604, file_cluster_16: 9.064
- **Magnitude:** 878.14 | **LOC:** 2957 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 55.6%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **38**; blast radius 1.493; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (82.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (57.0%), Guard Balance (formerly Safety Score) (43.2%), Mutation Surface (formerly State Flux) (18.4%)
- **Documentation Coverage:** 70.8791% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `glibLogWriterFunction` **(Many-Argument Workhorses)** (Impact: 38.8)
    * *Intent:* /// Function used to funnel GLib/GObject/GTK log messages into Zig's logging /// system rather than ...
  * `actionNewWindow` **(Many-Argument Workhorses)** (Impact: 27.6)
    * *Intent:* /// Handle `app.new-window` and `app.new-window-command` GTK actions
  * `run` **(Compute Cores)** (Impact: 27.0)
    * *Intent:* /// Run the application. This is a replacement for `gio.Application.run` /// because we want more ti...
  * `new` **(Many-Argument Workhorses)** (Impact: 26.6)
    * *Intent:* /// Creates a new Application instance. /// /// This does a lot more work than a typical class insta...
  * `setGtkEnv` **(Defensive Guards)** (Impact: 22.1)
    * *Intent:* /// This sets various GTK-related environment variables as necessary /// given the runtime environme...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 15 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 233`, Structural Keywords (return/def/void/export) `structural_boundaries: 303`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 108`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 20`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 82`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 216`, Documentation Blocks `doc: 124`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.493
  * `Betweenness (structural):` 0.005067 | `Closeness (structural):` 0.054382
  * `Imports (Out-Degree: 31):` App.zig, Surface.zig, apprt.zig, build_config.zig, config.zig, global.zig, input.zig, main.zig...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `macos/Sources/Features/Terminal/BaseTerminalController.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.708)
- **Top Global Matches:** file_cluster_16: 7.708, file_cluster_15: 7.933, file_cluster_0: 8.461
- **Magnitude:** 812.78 | **LOC:** 1549 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.336; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.5%), Mutation Surface (formerly State Flux) (99.3%), Concurrency Surface (formerly Concurrency) (86.6%), Guard Balance (formerly Safety Score) (44.8%)
- **Documentation Coverage:** 88.0795% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `splitDidDrop` **(Many-Argument Workhorses)** (Impact: 33.9)
  * `clipboardConfirmationComplete` **(Defensive Guards)** (Impact: 22.2)
  * `didChangeScreenParametersNotification` **(Defensive Guards)** (Impact: 20.5)
    * *Intent:* // MARK: Notifications
  * `ghosttyDidResizeSplit` **(Defensive Guards)** (Impact: 18.5)
  * `toggleFullscreen` **(Defensive Guards)** (Impact: 17.8)
    * *Intent:* // MARK: Fullscreen /// Toggle fullscreen for the given mode.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 54 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 50
* *State Mutation (weighted view):* 187
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 215`, Structural Keywords (return/def/void/export) `structural_boundaries: 269`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 91`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 79`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 48`
* *Architecture:* Public / Exported Surface `api: 47`, Async & Concurrency `concurrency: 15`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 142`, Documentation Blocks `doc: 91`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.336
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` Cocoa, Combine, GhosttyKit, SwiftUI
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/datastruct/split_tree.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.518)
- **Top Global Matches:** file_cluster_4: 7.518, file_cluster_15: 8.738, file_cluster_12: 8.786
- **Magnitude:** 806.7 | **LOC:** 2368 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.509; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (64.0%), Mutation Surface (formerly State Flux) (50.5%), Guard Balance (formerly Safety Score) (37.3%), Debt Markers (formerly Tech Debt) (8.6%)
- **Documentation Coverage:** 44.186% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SplitTree` **(Many-Argument Workhorses)** (Impact: 242.5)
    * *Intent:* /// view. The Allocator will be the allocator provided to the tree /// operation. /// /// - `fn eql(...
  * `formatDiagram` **(Many-Argument Workhorses)** (Impact: 46.4)
  * `split` **(Many-Argument Workhorses)** (Impact: 27.1)
    * *Intent:* /// Insert another tree into this tree at the given node in the /// specified direction. The other t...
  * `nearest` **(Many-Argument Workhorses)** (Impact: 26.8)
    * *Intent:* /// Returns the nearest leaf node (view) in the given direction. /// This does not handle wrapping a...
  * `findParentSplit` **(Many-Argument Workhorses)** (Impact: 21.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Cascading Flux:* 29 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 188`, Structural Keywords (return/def/void/export) `structural_boundaries: 377`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 49`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 283`, Documentation Blocks `doc: 155`, Test Assertions `test: 17`, Resource Cleanup (close/free/dispose) `cleanup: 107`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.509
  * `Betweenness (structural):` 0.000637 | `Closeness (structural):` 0.067044
  * `Imports (Out-Degree: 2):` build_config.zig, quirks.zig, glib, gobject, std
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/terminal/formatter.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.603)
- **Top Global Matches:** file_cluster_6: 7.603, file_cluster_4: 10.682, file_cluster_8: 16.646
- **Magnitude:** 796.02 | **LOC:** 6280 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **16**; blast radius 1.033; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (61.0%), Mutation Surface (formerly State Flux) (50.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.3%), Guard Balance (formerly Safety Score) (32.9%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `formatWithState` **(Many-Argument Workhorses)** (Impact: 175.0)
  * `format` **(Many-Argument Workhorses)** (Impact: 67.6)
  * `format` **(Many-Argument Workhorses)** (Impact: 56.4)
  * `format` **(Defensive Guards)** (Impact: 23.6)
  * `writeCodepointWithReplacement` **(Defensive Guards)** (Impact: 18.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 262
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 278`, Structural Keywords (return/def/void/export) `structural_boundaries: 1022`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 83`, State Mutation `state_mutation: 202`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 33`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 971`, Documentation Blocks `doc: 166`, Test Assertions `test: 100`, Resource Cleanup (close/free/dispose) `cleanup: 399`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.033
  * `Betweenness (structural):` 0.000722 | `Closeness (structural):` 0.083404
  * `Imports (Out-Degree: 15):` quirks.zig, PageList.zig, Screen.zig, Selection.zig, Terminal.zig, charsets.zig, color.zig, hyperlink.zig...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/input/Binding.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.891)
- **Top Global Matches:** file_cluster_12: 7.891, file_cluster_15: 7.95, file_cluster_4: 7.979
- **Magnitude:** 779.72 | **LOC:** 4848 | **CtrlFlow:** 6.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **9**; blast radius 1.692; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (72.2%), Guard Balance (formerly Safety Score) (29.6%), Mutation Surface (formerly State Flux) (23.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (12.2%)
- **Documentation Coverage:** 34.2466% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseAndPutRecurse` **(Many-Argument Workhorses)** (Impact: 44.4)
    * *Intent:* /// Returns the set that was ultimately updated if a binding was /// added. Unbind does not return a...
  * `parse` **(Defensive Guards)** (Impact: 38.8)
    * *Intent:* /// Parse a single trigger. The input is expected to be ONLY the trigger /// (i.e. in the sequence `...
  * `lessThan` **(Many-Argument Workhorses)** (Impact: 27.9)
    * *Intent:* /// Returns true if lhs should be sorted before rhs
  * `parseParameter` **(Defensive Guards)** (Impact: 24.9)
  * `putFlags` **(Many-Argument Workhorses)** (Impact: 23.3)
    * *Intent:* /// Add a binding to the set with explicit flags.
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 28 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 199`, Structural Keywords (return/def/void/export) `structural_boundaries: 352`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 34`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 43`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 90`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 661`, Documentation Blocks `doc: 667`, Test Assertions `test: 85`, Resource Cleanup (close/free/dispose) `cleanup: 82`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.692
  * `Betweenness (structural):` 0.001513 | `Closeness (structural):` 0.071704
  * `Imports (Out-Degree: 6):` build_config.zig, formatter.zig, comparison.zig, quirks.zig, gobject, key.zig, key_mods.zig, std...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/terminal/hash_map.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.176)
- **Top Global Matches:** file_cluster_12: 8.176, file_cluster_5: 8.481, file_cluster_7: 10.375
- **Magnitude:** 774.74 | **LOC:** 1541 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 0.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (76.9%), Guard Balance (formerly Safety Score) (46.4%)
- **Documentation Coverage:** 65.1685% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HashMapUnmanaged` **(Many-Argument Workhorses)** (Impact: 187.1)
    * *Intent:* /// Fork of stdlib.HashMap as of Zig 0.12 modified to use offsets for /// the key/values pointer. Th...
  * `getOrPutAssumeCapacityAdapted` **(Many-Argument Workhorses)** (Impact: 27.1)
  * `getIndex` **(Many-Argument Workhorses)** (Impact: 20.1)
    * *Intent:* /// Find the index containing the data for the given key. /// Whether this function returns null is ...
  * `next` **(Compute Cores)** (Impact: 6.8)
  * `init` **(Type Conversions)** (Impact: 6.1)
    * *Intent:* /// Initialize a hash map with a given capacity and a buffer. The /// buffer must fit within the siz...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 178
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 42`, State Mutation `state_mutation: 70`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 82`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 171`, Documentation Blocks `doc: 106`, Test Assertions `test: 24`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.806
  * `Betweenness (structural):` 0.000135 | `Closeness (structural):` 0.08098
  * `Imports (Out-Degree: 2):` quirks.zig, size.zig, std
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/apprt/embedded.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.784)
- **Top Global Matches:** file_cluster_12: 6.784, file_cluster_15: 9.098, file_cluster_7: 9.722
- **Magnitude:** 762.12 | **LOC:** 2232 | **CtrlFlow:** 7.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **16**; blast radius 1.173; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (92.6%), Guard Balance (formerly Safety Score) (42.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (30.9%), Mutation Surface (formerly State Flux) (26.4%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `performPreAction` **(Many-Argument Workhorses)** (Impact: 19.6)
  * `pin` **(Defensive Guards)** (Impact: 15.9)
  * `init` **(Defensive Guards)** (Impact: 14.8)
    * *Intent:* /// Initialize a Platform a tag and configuration from the C ABI.
  * `keyEvent` **(Defensive Guards)** (Impact: 13.3)
    * *Intent:* /// See CoreApp.keyEvent.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 56
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 182`, Calls & Signatures With Arguments `args: 148`, Function Declarations `func_start: 142`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 28`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 142`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 186`, Documentation Blocks `doc: 185`, Locks & Synchronization `sync_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 33`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.173
  * `Betweenness (structural):` 0.004644 | `Closeness (structural):` 0.077596
  * `Imports (Out-Degree: 15):` App.zig, Surface.zig, apprt.zig, config.zig, main.zig, global.zig, input.zig, main.zig...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `macos/Sources/Features/Terminal/TerminalController.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.332)
- **Top Global Matches:** file_cluster_4: 6.332, file_cluster_16: 9.81, file_cluster_15: 10.064
- **Magnitude:** 726.22 | **LOC:** 1665 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 85.7%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **5**; blast radius 1.038; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.0%), Debt Markers (formerly Tech Debt) (62.2%), Concurrency Surface (formerly Concurrency) (58.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (57.4%)
- **Documentation Coverage:** 87.6404% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `newTab` **(Many-Argument Workhorses)** (Impact: 44.1)
  * `onGotoTab` **(Defensive Guards)** (Impact: 36.5)
  * `onMoveTab` **(Defensive Guards)** (Impact: 28.6)
    * *Intent:* // MARK: - Notifications
  * `newWindow` **(Many-Argument Workhorses)** (Impact: 28.0)
    * *Intent:* /// The "new window" action.
  * `newWindow` **(Many-Argument Workhorses)** (Impact: 25.3)
    * *Intent:* /// Create a new window with an existing split tree. /// The window will be sized to match the tree'...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 40 instances
* *Async & Concurrency (weighted view):* 33
* *State Mutation (weighted view):* 147
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 256`, Structural Keywords (return/def/void/export) `structural_boundaries: 238`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 67`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 159`, Documentation Blocks `doc: 40`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.038
  * `Betweenness (structural):` 3.9e-05 | `Closeness (structural):` 0.005305
  * `Imports (Out-Degree: 4):` Cocoa, Combine, Foundation, GhosttyKit, SwiftUI
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `macos/Sources/App/macOS/AppDelegate.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 8.113)
- **Top Global Matches:** file_cluster_16: 8.113, file_cluster_15: 8.397, file_cluster_4: 8.579
- **Magnitude:** 660.86 | **LOC:** 1404 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.336; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (65.9%), Guard Balance (formerly Safety Score) (53.4%)
- **Documentation Coverage:** 83.1579% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ghosttyConfigDidChange` **(I/O & Config Routines)** (Impact: 32.6)
  * `applicationShouldTerminate` **(Defensive Guards)** (Impact: 25.5)
  * `application` **(Many-Argument Workhorses)** (Impact: 24.5)
  * `applicationDidFinishLaunching` **(I/O & Config Routines)** (Impact: 21.0)
  * `localEventKeyDown` **(Defensive Guards)** (Impact: 17.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 45 instances
* *Async & Concurrency (weighted view):* 33
* *State Mutation (weighted view):* 167
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 152`, Structural Keywords (return/def/void/export) `structural_boundaries: 230`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 77`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 83`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Documentation Blocks `doc: 43`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.336
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` AppKit, GhosttyKit, OSLog, Sparkle, SwiftUI, UserNotifications
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/apprt/gtk/class/window.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.293)
- **Top Global Matches:** file_cluster_15: 6.293, file_cluster_12: 7.057, file_cluster_16: 8.123
- **Magnitude:** 622.78 | **LOC:** 2112 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **29**; blast radius 1.325; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.7%), Guard Balance (formerly Safety Score) (45.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (39.5%)
- **Documentation Coverage:** 65.1786% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `syncAppearance` **(I/O & Config Routines)** (Impact: 21.3)
    * *Intent:* /// Updates various appearance properties. This should always be safe /// to call multiple times. Th...
  * `newTabPage` **(Many-Argument Workhorses)** (Impact: 20.1)
  * `selectTab` **(Defensive Guards)** (Impact: 19.7)
    * *Intent:* /// Select the tab as requested. Returns true if the tab selection /// changed.
  * `moveTab` **(Many-Argument Workhorses)** (Impact: 15.9)
    * *Intent:* /// Move the tab containing the given surface by the given amount. /// Returns if this affected any ...
  * `actionRingBell` **(Defensive Guards)** (Impact: 15.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 150`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 95`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 7`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* Public / Exported Surface `api: 52`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 86`, Documentation Blocks `doc: 66`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.325
  * `Betweenness (structural):` 0.002856 | `Closeness (structural):` 0.054276
  * `Imports (Out-Degree: 22):` Surface.zig, apprt.zig, build_config.zig, config.zig, input.zig, main.zig, quirks.zig, adw_version.zig...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/termio/stream_handler.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.359)
- **Top Global Matches:** file_cluster_4: 7.359, file_cluster_12: 8.768, file_cluster_15: 10.298
- **Magnitude:** 567.14 | **LOC:** 1557 | **CtrlFlow:** 12.6% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 0.491; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (77.7%), Connectivity (formerly Api Exposure) (56.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.3%), Guard Balance (formerly Safety Score) (42.3%)
- **Documentation Coverage:** 85.1351% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setMode` **(Many-Argument Workhorses)** (Impact: 66.5)
  * `colorOperation` **(Many-Argument Workhorses)** (Impact: 55.8)
  * `dcsCommand` **(Many-Argument Workhorses)** (Impact: 46.0)
  * `kittyColorReport` **(Defensive Guards)** (Impact: 30.5)
  * `reportPwd` **(Defensive Guards)** (Impact: 25.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 29 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 141`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 47`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 29`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 170`, Documentation Blocks `doc: 40`, Locks & Synchronization `sync_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.491
  * `Betweenness (structural):` 0.000802 | `Closeness (structural):` 0.052734
  * `Imports (Out-Degree: 12):` apprt.zig, build_config.zig, config.zig, global.zig, main.zig, quirks.zig, renderer.zig, main.zig...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/terminal/stream_terminal.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.738)
- **Top Global Matches:** file_cluster_15: 7.738, file_cluster_12: 8.267, file_cluster_16: 9.236
- **Magnitude:** 563.3 | **LOC:** 2072 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 0.606; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.2%), Mutation Surface (formerly State Flux) (96.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (59.3%), Guard Balance (formerly Safety Score) (35.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setMode` **(Many-Argument Workhorses)** (Impact: 51.9)
  * `vtFallible` **(Many-Argument Workhorses)** (Impact: 33.6)
  * `colorOperation` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `kittyColorOperation` **(Defensive Guards)** (Impact: 17.3)
  * `deviceStatus` **(Defensive Guards)** (Impact: 13.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 19 instances
* *Mitigated Memory Allocs:* 39 instances
* *Amplified Cascading Flux:* 56 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 227
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 388`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 19`, State Mutation `state_mutation: 115`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 30`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 324`, Documentation Blocks `doc: 41`, Test Assertions `test: 62`, Resource Cleanup (close/free/dispose) `cleanup: 169`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.606
  * `Betweenness (structural):` 0.004153 | `Closeness (structural):` 0.079083
  * `Imports (Out-Degree: 11):` Screen.zig, Terminal.zig, csi.zig, device_attributes.zig, device_status.zig, color.zig, modes.zig, color.zig...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `macos/Sources/Features/Command Palette/CommandPalette.swift` (SWIFT) | Magnitude: 72.74 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 329), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Branches & Conditionals (branch: 51), UI Components (ui_framework: 37)
- `macos/Sources/Helpers/Extensions/NSMenu+Extension.swift` (SWIFT) | Magnitude: 13.88 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Documentation Blocks (doc: 14), Branches & Conditionals (branch: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `macos/Sources/Helpers/ExpiringUndoManager.swift` (SWIFT) | Magnitude: 38.88 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Documentation Blocks (doc: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 19), State Mutation (state_mutation: 10)
- `macos/Sources/Helpers/Extensions/NSColor+Extension.swift` (SWIFT) | Magnitude: 12.22 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Variable Declarations (core_var_decl: 10), Math & Scientific Calls (scientific: 7)
- `macos/Sources/Ghostty/Surface View/SurfaceView+Image.swift` (SWIFT) | Magnitude: 15.5 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 8), UI Components (ui_framework: 6), Variable Declarations (core_var_decl: 3)
- `macos/Sources/Features/AppleScript/AppDelegate+AppleScript.swift` (SWIFT) | Magnitude: 148.0 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 187), Documentation Blocks (doc: 77), Structural Keywords (return/def/void/export) (structural_boundaries: 69), Branches & Conditionals (branch: 36)
- `macos/Sources/Features/About/AboutViewModel.swift` (SWIFT) | Magnitude: 14.48 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 7), Event Channels (emit/subscribe/poll) (events: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `.github/workflows/test.yml` (YAML) | Magnitude: 174.58 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1355), Structural Keywords (return/def/void/export) (structural_boundaries: 197), Calls & Signatures With Arguments (args: 178), Imports & Includes (import: 158)
- `.github/workflows/release-tag.yml` (YAML) | Magnitude: 56.74 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 323), Global State (globals: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Calls & Signatures With Arguments (args: 29)
- `example/c-vt-build-info/src/main.c` (C) | Magnitude: 11.72 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Pointers & Addressing (pointers: 11), Print / Console Output (debug_prints: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/apprt/ipc.zig` (ZIG) | Magnitude: 63.78 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 109), Variable Declarations (core_var_decl: 23), Documentation Blocks (doc: 21), Public / Exported Surface (api: 16)
- `src/apprt/gtk/class/clipboard_confirmation_dialog.zig` (ZIG) | Magnitude: 97.1 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 275), Variable Declarations (core_var_decl: 60), snake_case Names (design_snake_case: 48), Public / Exported Surface (api: 32)
- `src/input/Binding.zig` (ZIG) | Magnitude: 779.72 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2912), Documentation Blocks (doc: 667), Defensive Checks (assert/try/guards) (safety: 661), Variable Declarations (core_var_decl: 526)
- `src/apprt/gtk/class/dialog.zig` (ZIG) | Magnitude: 33.98 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Variable Declarations (core_var_decl: 25), snake_case Names (design_snake_case: 16), Public / Exported Surface (api: 13)
- `pkg/macos/graphics/bitmap_context.zig` (ZIG) | Magnitude: 16.3 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 8), Global State (globals: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `macos/Sources/Features/App Intents/CloseTerminalIntent.swift` (SWIFT) | Magnitude: 8.4 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 5), Defensive Checks (assert/try/guards) (safety: 4)
- `macos/Sources/Features/App Intents/FocusTerminalIntent.swift` (SWIFT) | Magnitude: 8.4 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 5), Defensive Checks (assert/try/guards) (safety: 4)
- `macos/Sources/Features/About/AboutController.swift` (SWIFT) | Magnitude: 20.66 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `pkg/macos/text/run.zig` (ZIG) | Magnitude: 47.88 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Variable Declarations (core_var_decl: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 20)
- `pkg/fontconfig/font_set.zig` (ZIG) | Magnitude: 18.7 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Variable Declarations (core_var_decl: 9), Pointers & Addressing (pointers: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `pkg/glslang/test.zig` (ZIG) | Magnitude: 3.32 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Documentation Blocks (doc: 2), Global State (globals: 2), Space Indentation (indent_spaces: 2)
- `macos/Sources/Features/Custom App Icon/ColorizedGhosttyIconImage.swift` (SWIFT) | Magnitude: 5.56 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 7), UI Components (ui_framework: 7), Defensive Checks (assert/try/guards) (safety: 4)
- `src/terminal/osc/parsers/mouse_shape.zig` (ZIG) | Magnitude: 14.72 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `macos/Sources/Features/Command Palette/TerminalCommandPalette.swift` (SWIFT) | Magnitude: 42.48 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Branches & Conditionals (branch: 18), Variable Declarations (core_var_decl: 18)
- `pkg/oniguruma/testing.zig` (ZIG) | Magnitude: 3.34 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 6), Global State (globals: 3), Variable Declarations (core_var_decl: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `macos/Sources/Ghostty/Surface View/SurfaceView.swift` (SWIFT) | Magnitude: 271.22 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 956), Structural Keywords (return/def/void/export) (structural_boundaries: 210), UI Components (ui_framework: 130), Branches & Conditionals (branch: 108)
- `macos/Sources/Features/QuickTerminal/QuickTerminalController.swift` (SWIFT) | Magnitude: 424.12 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 458), Structural Keywords (return/def/void/export) (structural_boundaries: 99), Branches & Conditionals (branch: 85), State Mutation (state_mutation: 73)
- `macos/Sources/Helpers/TabGroupCloseCoordinator.swift` (SWIFT) | Magnitude: 36.4 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Documentation Blocks (doc: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Variable Declarations (core_var_decl: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `pkg/fontconfig/main.zig` (ZIG) | Magnitude: 39.84 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 37), Global State (globals: 36), Public / Exported Surface (api: 24), PascalCase Names (design_pascal_case: 18)
- `pkg/opengl/main.zig` (ZIG) | Magnitude: 42.56 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Global State (globals: 28), Variable Declarations (core_var_decl: 28), Public / Exported Surface (api: 27), Imports & Includes (import: 14)
- `src/input.zig` (ZIG) | Magnitude: 43.82 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 36), Global State (globals: 35), Public / Exported Surface (api: 28), PascalCase Names (design_pascal_case: 20)
- `src/terminal/osc/parsers.zig` (ZIG) | Magnitude: 30.38 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Global State (globals: 16), Imports & Includes (import: 16), Variable Declarations (core_var_decl: 16), snake_case Names (design_snake_case: 16)
- `src/renderer.zig` (ZIG) | Magnitude: 37.9 | Delta: **0.127** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 33), Global State (globals: 26), Public / Exported Surface (api: 22), PascalCase Names (design_pascal_case: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/config.zig` (ZIG) | Magnitude: 57.98 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Global State (globals: 46), Variable Declarations (core_var_decl: 46), Public / Exported Surface (api: 42), PascalCase Names (design_pascal_case: 34)
- `pkg/macos/text.zig` (ZIG) | Magnitude: 37.72 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Global State (globals: 33), Variable Declarations (core_var_decl: 33), Public / Exported Surface (api: 22), PascalCase Names (design_pascal_case: 18)
- `.github/workflows/clean-artifacts.yml` (YAML) | Magnitude: 15.32 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Calls & Signatures With Arguments (args: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Event Channels (emit/subscribe/poll) (events: 2)
- `pkg/afl++/build.zig` (ZIG) | Magnitude: 11.54 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Documentation Blocks (doc: 8), Variable Declarations (core_var_decl: 7), Pointers & Addressing (pointers: 5)
- `src/os/kernel_info.zig` (ZIG) | Magnitude: 4.78 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/font/sprite/draw/box.zig` (ZIG) | Magnitude: 247.22 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 590), Variable Declarations (core_var_decl: 89), snake_case Names (design_snake_case: 72), Explicit Casts & Conversions (explicit_casts: 66)
- `src/datastruct/circ_buf.zig` (ZIG) | Magnitude: 251.36 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 550), Defensive Checks (assert/try/guards) (safety: 182), Variable Declarations (core_var_decl: 137), snake_case Names (design_snake_case: 106)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `pkg/macos/foundation/number.zig` (ZIG) | Magnitude: 20.52 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `src/font/sprite/canvas.zig` (ZIG) | Magnitude: 188.92 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 380), Variable Declarations (core_var_decl: 57), snake_case Names (design_snake_case: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/input/mouse_encode.zig` (ZIG) | Magnitude: 111.3 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 534), Structural Keywords (return/def/void/export) (structural_boundaries: 81), Defensive Checks (assert/try/guards) (safety: 81), Documentation Blocks (doc: 43)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `src/cli/boo.zig` (ZIG) | Magnitude: 99.14 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 159), Variable Declarations (core_var_decl: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 33), snake_case Names (design_snake_case: 32)
- `include/ghostty/vt/grid_ref.h` (CPP) | Magnitude: 15.6 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 13), Space Indentation (indent_spaces: 10), Documentation Blocks (doc: 8), Imports & Includes (import: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/test.yml` -> Churn: **87.22%** | Cog Load: 5.2878% | Debt: 63.0723%
- `src/terminal/c/terminal.zig` -> Churn: **87.22%** | Cog Load: 7.599% | Debt: 59.3409%
- `src/terminal/stream_terminal.zig` -> Churn: **59.31%** | Cog Load: 20.0168% | Debt: 99.1889%
- `macos/Sources/Features/Terminal/TerminalController.swift` -> Churn: **57.39%** | Cog Load: 24.9066% | Debt: 62.1819%
- `src/shell-integration/bash/ghostty.bash` -> Churn: **54.79%** | Cog Load: 74.7343% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/terminal/PageList.zig` -> **Mitchell Hashimoto** (100.0% isolated ownership) | Magnitude: 3336.06
- `src/renderer/generic.zig` -> **Mitchell Hashimoto** (100.0% isolated ownership) | Magnitude: 1926.58
- `src/terminal/stream.zig` -> **Mitchell Hashimoto** (100.0% isolated ownership) | Magnitude: 1833.22
- `src/terminal/Terminal.zig` -> **Mitchell Hashimoto** (100.0% isolated ownership) | Magnitude: 1474.46
- `src/terminal/page.zig` -> **Mitchell Hashimoto** (100.0% isolated ownership) | Magnitude: 933.98

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/font/discovery.zig` -> **Severity: 0.982** (Bridge: 0.0127 * Flux: 77.403%)
- `src/global.zig` -> **Severity: 0.725** (Bridge: 0.0075 * Flux: 95.9835%)
- `src/config/Config.zig` -> **Severity: 0.573** (Bridge: 0.0186 * Flux: 30.8096%)
- `src/Surface.zig` -> **Severity: 0.498** (Bridge: 0.0089 * Flux: 56.1634%)
- `src/renderer/generic.zig` -> **Severity: 0.485** (Bridge: 0.0053 * Flux: 91.6437%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/quirks.zig` -> **Severity: 7.457** (Embedded: 0.1563 * Error Risk: 47.7159%)
- `pkg/macos/foundation/string.zig` -> **Severity: 6.96** (Embedded: 0.087 * Error Risk: 80.0%)
- `pkg/macos/text/font.zig` -> **Severity: 6.712** (Embedded: 0.0839 * Error Risk: 80.0%)
- `src/lib/allocator.zig` -> **Severity: 6.257** (Embedded: 0.0782 * Error Risk: 80.0%)
- `src/terminal/device_status.zig` -> **Severity: 5.925** (Embedded: 0.0785 * Error Risk: 75.4545%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/quirks.zig` -> **Severity: 1098.932** (Blast Radius: 32.968 * Doc Risk: 33.3333%)
- `src/lib/allocator/convenience.zig` -> **Severity: 522.5** (Blast Radius: 5.225 * Doc Risk: 100.0%)
- `macos/Sources/Helpers/Extensions/String+Extension.swift` -> **Severity: 492.1** (Blast Radius: 4.921 * Doc Risk: 100.0%)
- `src/config/Config.zig` -> **Severity: 378.093** (Blast Radius: 8.923 * Doc Risk: 42.3729%)
- `src/lib/allocator.zig` -> **Severity: 325.772** (Blast Radius: 5.701 * Doc Risk: 57.1429%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`memory_alloc`:** 1042 literal sites + 44 sites through wrappers = 1086
- **`panics_and_aborts`:** 496 literal sites + 2 sites through wrappers = 498

- `stbi__malloc` (function, memory_alloc, via STBI_MALLOC): 20 call sites in 1 files -- `src/stb/stb_image.h`
- `stbi__malloc_mad3` (function, memory_alloc, via stbi__malloc): 10 call sites in 1 files -- `src/stb/stb_image.h`
- `STBI_REALLOC_SIZED` (macro, memory_alloc, via STBI_REALLOC): 4 call sites in 1 files -- `src/stb/stb_image.h`
- `stbi__malloc_mad2` (function, memory_alloc, via stbi__malloc): 4 call sites in 1 files -- `src/stb/stb_image.h`
- `stbi__malloc_mad4` (function, memory_alloc, via stbi__malloc): 3 call sites in 1 files -- `src/stb/stb_image.h`
- `STBIR_MALLOC` (macro, memory_alloc, primitive): 1 call sites in 1 files -- `src/stb/stb_image_resize.h`
- `STBI_MALLOC` (macro, memory_alloc, primitive): 1 call sites in 1 files -- `src/stb/stb_image.h`
- `fmtScope` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `src/apprt/gtk/cgroup.zig`
- `formatToken` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `src/apprt/gtk/portal.zig`
- `stbi__jpeg_info` (function, memory_alloc, via stbi__malloc): 1 call sites in 1 files -- `src/stb/stb_image.h`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 24888 call pairs -- scoped 22.6%, unique 0.8%, ambiguous 19.5%, external 57.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| zig | 19387 | 21.4% | 0.0% | 21.8% | 56.7% |
| swift | 3894 | 21.0% | 4.9% | 16.1% | 58.0% |
| cpp | 1080 | 53.1% | 0.0% | 0.6% | 46.3% |
| c | 208 | 6.7% | 0.0% | 0.0% | 93.3% |
| html | 123 | 13.8% | 0.0% | 0.0% | 86.2% |
| shell | 106 | 17.9% | 0.0% | 0.0% | 82.1% |
| python | 88 | 15.9% | 0.0% | 0.0% | 84.1% |
| objective-c | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 726 source files by call graph, 45 headers by include count, 360 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/quirks.zig` | 130 | 364 | 182 |
| `src/terminal/osc.zig` | 43 (+5 possible) | 54 | 12 |
| `src/fastmem.zig` | 33 (+6 possible) | 42 | 47 |
| `src/apprt/gtk/class.zig` | 24 (+124 possible) | 27 | 13 |
| `src/cli/diagnostics.zig` | 22 (+21 possible) | 38 | 18 |

| Header | Files that include it |
|---|---|
| `include/ghostty/vt/types.h` | 20 |
| `include/ghostty/vt.h` | 19 |
| `include/ghostty/vt/allocator.h` | 10 |
| `include/ghostty/vt/color.h` | 5 |
| `include/ghostty/vt/terminal.h` | 5 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| coretext | 1 | 2 | 1 |
| fontTools | 1 | 2 | 0 |
| nerd_font_codepoint_tables | 1 | 1 | 0 |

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
