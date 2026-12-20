# ARCHITECTURAL_BRIEF: sokol-zig
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/floooh/sokol-zig.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 79 analyzed artifact(s), 60738 LOC.
- **Load-bearing artifact:** `src/sokol/sokol.zig` -- 21 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/sokol/c/sokol_app.h` -- pulls in 46 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/sokol/c/sokol_gfx.h` at magnitude 17179.52 (structural weight, not risk).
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
| Total Artifacts | 96 |
| Analyzed Artifacts (Scanned) | 79 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 17 |
| Total LOC | 60738 |
| Volatility Index | 0.025 |
| % Scanned of codebase = | 82.3% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5144 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.5447 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.7436 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 6 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| ZIG | 37 | 7968 | 46.8% |
| C | 25 | 52234 | 31.6% |
| GLSL | 13 | 464 | 16.5% |
| MARKDOWN | 2 | 0 | 2.5% |
| YAML | 1 | 20 | 1.3% |
| HTML | 1 | 52 | 1.3% |

## 4.1 SOURCE ENCODINGS
All 79 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 23%, Large Core Modules 23%, Data / Markup / Trivial 19%, State Mutators Files 18%, Large Core Modules (3) 11%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 77 | 97.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 2.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 17*

**Composition by Extension & Reason:**
- `.zig`: 3x Excluded (Machine-Generated Source Code Signature: 701 LOC), 2x Excluded (Machine-Generated Source Code Signature: 823 LOC), 1x Excluded (Machine-Generated Source Code Signature: 1639 LOC)
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 71.5 | 10.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 30.0 | 47.5 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 97.1 | 4.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 20.4 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 23.2 | 6.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 28.2 | 0.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 15.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 23.1 | 1.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.8 | 0.3 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 7.2 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 57.5 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 900 | 23 | 19 | `src/sokol/c/sokol_gfx.h` |
| cleanup | 13 | 9 | 1 | `src/sokol/c/sokol_app.h` |
| guards | 2957 | 28 | 63 | `src/sokol/c/sokol_gfx.h` |
| danger | 369 | 24 | 6 | `src/sokol/c/sokol_app.h` |
| concurrency | 72 | 5 | 0 | `src/sokol/c/sokol_fetch.h` |
| connectivity | 3859 | 49 | 100 | `src/sokol/c/sokol_gfx.h` |
| io | 10 | 5 | 0 | `src/sokol/c/sokol_fetch.h` |
| crypto | 0 | 0 | 0 | - |
| ipc | 32 | 4 | 0 | `src/sokol/c/sokol_gfx.h` |
| time | 8 | 2 | 0 | `src/sokol/c/sokol_app.h` |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 9 | 4 | 0 | `src/sokol/c/sokol_app.h` |
| tests | 7 | 1 | 0 | `examples/math.zig` |
| docs | 1771 | 12 | 14 | `src/sokol/gfx.zig` |
| debt | 155 | 19 | 3 | `src/sokol/c/sokol_gfx.h` |
| mutation | 12959 | 62 | 299 | `src/sokol/c/sokol_gfx.h` |
| dead_code | 112 | 27 | 1 | `src/sokol/app.zig` |
| credential | 1 | 1 | 0 | `build.zig.zon` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 620 | 35 | 9 | `src/sokol/gl.zig` |
| ui | 6 | 2 | 0 | `src/sokol/c/sokol_app.h` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/sokol/c/sokol_fetch.h` (Hits: 4)
- `.github/workflows/main.yml` (Hits: 2)
- `src/sokol/c/sokol_app.h` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **sokol.zig** (`src/sokol/sokol.zig`) — 21 inbound connections
2. **sokol_defines.h** (`src/sokol/c/sokol_defines.h`) — 12 inbound connections
3. **sokol_gfx.h** (`src/sokol/c/sokol_gfx.h`) — 11 inbound connections
4. **math.zig** (`examples/math.zig`) — 10 inbound connections
5. **gfx.zig** (`src/sokol/gfx.zig`) — 6 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **sokol_app.h** (`src/sokol/c/sokol_app.h`) — 46 outbound dependencies
2. **sokol_gfx.h** (`src/sokol/c/sokol_gfx.h`) — 23 outbound dependencies
3. **sokol_audio.h** (`src/sokol/c/sokol_audio.h`) — 21 outbound dependencies
4. **sokol.zig** (`src/sokol/sokol.zig`) — 12 outbound dependencies
5. **sokol_fetch.h** (`src/sokol/c/sokol_fetch.h`) — 10 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_sapp_x11_translate_keysyms` **(Compute Cores)** (@ `src/sokol/c/sokol_app.h`) -> Impact: **253.9** | LOC: 159
  * *Intent:* // translate the X11 KeySyms for a key to sokol-app key code // NOTE: this is only used as a fallback, in case the XBK method fails // it is layout-de...
- `_sfetch_channel_thread_func` **(Compute Cores)** (@ `src/sokol/c/sokol_fetch.h`) -> Impact: **204.9** | LOC: 647
- `_simgui_map_keycode` **(Compute Cores)** (@ `src/sokol/c/sokol_imgui.h`) -> Impact: **158.2** | LOC: 110
- `_sgimgui_capture_item_string` **(Many-Argument Workhorses)** (@ `src/sokol/c/sokol_gfx_imgui.h`) -> Impact: **144.9** | LOC: 419
- `_sapp_win32_wndproc` **(Many-Argument Workhorses)** (@ `src/sokol/c/sokol_app.h`) -> Impact: **134.3** | LOC: 226
- `_sg_d3d11_create_view` **(Many-Argument Workhorses)** (@ `src/sokol/c/sokol_gfx.h`) -> Impact: **113.0** | LOC: 216
- `_sg_d3d11_create_shader` **(Many-Argument Workhorses)** (@ `src/sokol/c/sokol_gfx.h`) -> Impact: **110.5** | LOC: 166
- `_sg_validate_apply_bindings` **(Compute Cores)** (@ `src/sokol/c/sokol_gfx.h`) -> Impact: **105.8** | LOC: 220
- `_sg_mtl_apply_bindings` **(Compute Cores)** (@ `src/sokol/c/sokol_gfx.h`) -> Impact: **103.5** | LOC: 203
- `_sg_wgpu_textureformat` **(Compute Cores)** (@ `src/sokol/c/sokol_gfx.h`) -> Impact: **102.8** | LOC: 77

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/sokol/c` | 25 | 35456.28 | 20.66% | 9.48% |
| `src/sokol` | 13 | 2275.36 | 1.21% | 7.23% |
| `examples` | 22 | 783.66 | 12.3% | 0.0% |
| `__monolith__` | 4 | 290.76 | 3.85% | 2.46% |
| `examples/shaders` | 13 | 204.28 | 0.0% | 0.0% |
| `src/sokol/web` | 1 | 8.74 | 0.0% | 0.0% |
| `.github/workflows` | 1 | 4.7 | 5.13% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/sokol/c/sokol_defines.h` -> **97.0688%** Exposure
- `src/sokol/c/sokol_audio.h` -> **36.3378%** Exposure
- `src/sokol/app.zig` -> **31.1318%** Exposure
- `src/sokol/audio.zig` -> **23.8538%** Exposure
- `src/sokol/c/sokol_glue.h` -> **23.4296%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/sokol/c/sokol_log.h` -> **99.9997%** Exposure
- `src/sokol/c/sokol_glue.h` -> **99.9927%** Exposure
- `src/sokol/c/sokol_gfx.h` -> **99.9803%** Exposure
- `src/sokol/c/sokol_app.h` -> **99.9741%** Exposure
- `src/sokol/c/sokol_fetch.h` -> **99.9641%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/sokol/c/sokol_audio.h` -> **0** Orphaned Functions | **8** Duplicates
- `src/sokol/c/sokol_fetch.h` -> **0** Orphaned Functions | **2** Duplicates
- `examples/blend.zig` -> **1** Orphaned Functions | **0** Duplicates
- `examples/bufferoffsets.zig` -> **1** Orphaned Functions | **0** Duplicates
- `examples/clear.zig` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `288` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/sokol/c/sokol_gfx.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.738)
- **Top Global Matches:** file_cluster_4: 5.738, file_cluster_15: 10.143, file_cluster_16: 10.339
- **Magnitude:** 17179.52 | **LOC:** 26678 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **23**; blast radius 46.272; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (93.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (89.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_sg_d3d11_create_view` **(Many-Argument Workhorses)** (Impact: 113.0)
  * `_sg_d3d11_create_shader` **(Many-Argument Workhorses)** (Impact: 110.5)
  * `_sg_validate_apply_bindings` **(Compute Cores)** (Impact: 105.8)
  * `_sg_mtl_apply_bindings` **(Compute Cores)** (Impact: 103.5)
  * `_sg_wgpu_textureformat` **(Compute Cores)** (Impact: 102.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1698 instances
* *State Mutation (weighted view):* 6349
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3792`, Structural Keywords (return/def/void/export) `structural_boundaries: 4516`, Calls & Signatures With Arguments `args: 2634`, Function Declarations `func_start: 928`, Class / Struct Declarations `class_start: 313`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 63`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 2953`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 45`
* *Architecture:* Public / Exported Surface `api: 1290`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 1242`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 46.272
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.141026
  * `Imports (Out-Degree: 0):` AvailabilityMacros.h, gl.h, gl3.h, gl31.h, gl32.h, gl3ext.h, gl3.h, gl.h...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `src/sokol/c/sokol_app.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.507)
- **Top Global Matches:** file_cluster_4: 10.507, file_cluster_12: 11.776, file_cluster_15: 11.89
- **Magnitude:** 7610.34 | **LOC:** 14397 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **46**; blast radius 28.061; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (84.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_sapp_x11_translate_keysyms` **(Compute Cores)** (Impact: 253.9)
    * *Intent:* // translate the X11 KeySyms for a key to sokol-app key code // NOTE: this is only used as a fallbac...
  * `_sapp_win32_wndproc` **(Many-Argument Workhorses)** (Impact: 134.3)
  * `_sapp_gl_choose_fbconfig` **(Many-Argument Workhorses)** (Impact: 54.0)
    * *Intent:* // NOTE: this is used only in the GLX code path
  * `_sapp_gl_select_fbconfig` **(Many-Argument Workhorses)** (Impact: 51.8)
    * *Intent:* // NOTE: this is used only in the WGL code path
  * `_sapp_emsc_mouse_cb` **(Many-Argument Workhorses)** (Impact: 51.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 858 instances
* *Async & Concurrency (weighted view):* 29
* *State Mutation (weighted view):* 3518
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1428`, Structural Keywords (return/def/void/export) `structural_boundaries: 2243`, Calls & Signatures With Arguments `args: 1552`, Function Declarations `func_start: 464`, Class / Struct Declarations `class_start: 87`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 110`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 1802`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 36`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 593`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 53`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 467`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 28.061
  * `Betweenness (structural):` 0.001166 | `Closeness (structural):` 0.078526
  * `Imports (Out-Degree: 1):` AvailabilityMacros.h, egl.h, gl.h, gl3.h, gl3ext.h, gl3.h, gl.h, TargetConditionals.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/sokol/c/sokol_gfx_imgui.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.405)
- **Top Global Matches:** file_cluster_4: 7.405, file_cluster_12: 8.395, file_cluster_15: 9.321
- **Magnitude:** 3623.24 | **LOC:** 5178 | **CtrlFlow:** 20.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 8.529; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (77.8%), Guard Balance (formerly Safety Score) (63.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_sgimgui_capture_item_string` **(Many-Argument Workhorses)** (Impact: 144.9)
  * `_sgimgui_pixelformat_string` **(Compute Cores)** (Impact: 102.6)
  * `_sgimgui_draw_shader_panel` **(Many-Argument Workhorses)** (Impact: 99.0)
  * `_sgimgui_draw_capture_panel` **(Compute Cores)** (Impact: 76.2)
  * `_sgimgui_draw_passaction_panel` **(Compute Cores)** (Impact: 52.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 311 instances
* *State Mutation (weighted view):* 1059
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 894`, Structural Keywords (return/def/void/export) `structural_boundaries: 1058`, Calls & Signatures With Arguments `args: 348`, Function Declarations `func_start: 244`, Class / Struct Declarations `class_start: 78`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 78`, State Mutation `state_mutation: 437`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* Public / Exported Surface `api: 355`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 217`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.012821
  * `Imports (Out-Degree: 2):` assert.h, stdbool.h, stddef.h, stdint.h, stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sokol/c/sokol_gl.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.269)
- **Top Global Matches:** file_cluster_16: 6.269, file_cluster_15: 6.944, file_cluster_11: 8.089
- **Magnitude:** 1811.84 | **LOC:** 5019 | **CtrlFlow:** 7.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 9.355; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.5%), Connectivity (formerly Api Exposure) (49.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_sgl_init_pipeline` **(Many-Argument Workhorses)** (Impact: 41.9)
  * `_sgl_draw` **(Many-Argument Workhorses)** (Impact: 29.5)
  * `sgl_end` **(Compute Cores)** (Impact: 22.1)
  * `_sgl_vtx` **(Stateful Encapsulated Methods)** (Impact: 18.1)
  * `_sgl_setup_common` **(I/O & Config Routines)** (Impact: 11.5)
    * *Intent:* // create resources which are shared between all contexts
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 180 instances
* *State Mutation (weighted view):* 775
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 203`, Structural Keywords (return/def/void/export) `structural_boundaries: 508`, Calls & Signatures With Arguments `args: 368`, Function Declarations `func_start: 163`, Class / Struct Declarations `class_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 415`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 209`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 82`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.355
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.012821
  * `Imports (Out-Degree: 1):` assert.h, math.h, stdbool.h, stddef.h, stdint.h, stdlib.h, string.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sokol/c/sokol_fetch.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.9)
- **Top Global Matches:** file_cluster_4: 7.9, file_cluster_15: 8.136, file_cluster_12: 9.153
- **Magnitude:** 1434.84 | **LOC:** 2811 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 10.388; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.9%), Complexity Load (formerly Cognitive Load) (67.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_sfetch_channel_thread_func` **(Compute Cores)** (Impact: 204.9)
  * `_sfetch_request_handler` **(Many-Argument Workhorses)** (Impact: 49.5)
  * `_sfetch_channel_dowork` **(Many-Argument Workhorses)** (Impact: 49.1)
    * *Intent:* /* per-frame channel stuff: move requests in and out of the IO threads, call response callbacks */
  * `_sfetch_validate_request` **(Compute Cores)** (Impact: 20.8)
  * `_sfetch_channel_init` **(Many-Argument Workhorses)** (Impact: 16.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 120 instances
* *Async & Concurrency (weighted view):* 25
* *State Mutation (weighted view):* 419
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 158`, Structural Keywords (return/def/void/export) `structural_boundaries: 341`, Calls & Signatures With Arguments `args: 212`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 179`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 135`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Locks & Synchronization `sync_locks: 29`, Immutability (const/readonly/final) `immutability_locks: 57`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.012821
  * `Imports (Out-Degree: 0):` assert.h, emscripten.h, pthread.h, stdbool.h, stddef.h, stdint.h, stdio.h, stdlib.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sokol/c/sokol_debugtext.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.461)
- **Top Global Matches:** file_cluster_16: 5.461, file_cluster_15: 6.15, file_cluster_11: 7.092
- **Magnitude:** 962.2 | **LOC:** 5174 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 9.355; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (84.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.8%), Connectivity (formerly Api Exposure) (37.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_sdtx_set_layer` **(Stateful Encapsulated Methods)** (Impact: 15.2)
  * `_sdtx_setup_common` **(I/O & Config Routines)** (Impact: 13.0)
  * `_sdtx_draw_layer` **(Compute Cores)** (Impact: 11.9)
  * `_sdtx_ctrl_char` **(Stateful Encapsulated Methods)** (Impact: 11.2)
  * `_sdtx_unpack_font` **(Stateful Encapsulated Methods)** (Impact: 11.1)
    * *Intent:* // ███ ███ ██ ███████ ██████ // ████ ████ ██ ██ ██ // ██ ████ ██ ██ ███████ ██ // ██ ██ ██ ██ ██ ██ ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 89 instances
* *State Mutation (weighted view):* 435
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 216`, Calls & Signatures With Arguments `args: 212`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 257`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 102`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 76`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.355
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.012821
  * `Imports (Out-Degree: 1):` assert.h, math.h, stdarg.h, stdbool.h, stddef.h, stdint.h, stdio.h, stdlib.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sokol/c/sokol_audio.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.772)
- **Top Global Matches:** file_cluster_12: 6.772, file_cluster_15: 7.292, file_cluster_11: 8.239
- **Magnitude:** 874.26 | **LOC:** 2664 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **21**; blast radius 10.388; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (68.6%), Guard Balance (formerly Safety Score) (61.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_saudio_fifo_write` **(Many-Argument Workhorses)** (Impact: 20.4)
    * *Intent:* /* write new data to the write queue, this is called from main thread */
  * `_saudio_wasapi_backend_init` **(I/O & Config Routines)** (Impact: 16.9)
  * `_saudio_n3ds_cb` **(Compute Cores)** (Impact: 15.1)
    * *Intent:* /* NDSP triggers a callback for _saudio_n3ds_cb on the main thread */
  * `_saudio_vita_cb` **(Type Conversions)** (Impact: 12.6)
    * *Intent:* /* the streaming callback runs in a separate thread */
  * `_saudio_alsa_backend_init` **(Type Conversions)** (Impact: 12.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 81 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 320
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 155`, Structural Keywords (return/def/void/export) `structural_boundaries: 376`, Calls & Signatures With Arguments `args: 279`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 158`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 152`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 52`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.012821
  * `Imports (Out-Degree: 0):` 3ds.h, AVFoundation.h, AudioToolbox.h, TargetConditionals.h, AAudio.h, alloca.h, asoundlib.h, assert.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sokol/gfx.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 10.938)
- **Top Global Matches:** file_cluster_15: 10.938, file_cluster_11: 11.41, file_cluster_16: 11.948
- **Magnitude:** 833.08 | **LOC:** 6024 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 71.552; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (91.9%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.8%), Guard Balance (formerly Safety Score) (44.4%)
- **Documentation Coverage:** 68.709% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `asRange` **(Defensive Guards)** (Impact: 10.9)
    * *Intent:* // helper function to convert "anything" to a Range struct
  * `applyViewport` **(State Mutators)** (Impact: 2.6)
  * `applyViewportf` **(State Mutators)** (Impact: 2.6)
  * `applyScissorRect` **(State Mutators)** (Impact: 2.6)
  * `applyScissorRectf` **(State Mutators)** (Impact: 2.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 365`, Function Declarations `func_start: 302`, Class / Struct Declarations `class_start: 149`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Commented-Out Code `dead_code: 22`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 316`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1303`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 71.552
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.194712
  * `Imports (Out-Degree: 0):` builtin, std
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/sokol/c/sokol_imgui.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.605)
- **Top Global Matches:** file_cluster_4: 6.605, file_cluster_16: 8.665, file_cluster_15: 9.412
- **Magnitude:** 802.8 | **LOC:** 3620 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 13.703; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (74.2%), Guard Balance (formerly Safety Score) (55.3%), Connectivity (formerly Api Exposure) (29.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_simgui_map_keycode` **(Compute Cores)** (Impact: 158.2)
  * `simgui_handle_event` **(Compute Cores)** (Impact: 59.5)
  * `simgui_render` **(I/O & Config Routines)** (Impact: 29.4)
  * `simgui_new_frame` **(Compute Cores)** (Impact: 26.0)
  * `simgui_setup` **(Compute Cores)** (Impact: 21.7)
    * *Intent:* // ██████ ██ ██ ██████ ██ ██ ██████ // ██ ██ ██ ██ ██ ██ ██ ██ ██ // ██████ ██ ██ ██████ ██ ██ ██ //...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 250
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 197`, Structural Keywords (return/def/void/export) `structural_boundaries: 349`, Calls & Signatures With Arguments `args: 175`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 170`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 56`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 68`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.703
  * `Betweenness (structural):` 0.000333 | `Closeness (structural):` 0.038462
  * `Imports (Out-Degree: 2):` assert.h, emscripten.h, stdbool.h, stddef.h, stdint.h, stdlib.h, string.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/sokol/c/sokol_shape.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.721)
- **Top Global Matches:** file_cluster_16: 6.721, file_cluster_15: 7.895, file_cluster_11: 9.089
- **Magnitude:** 679.68 | **LOC:** 1432 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 9.355; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.5%), Guard Balance (formerly Safety Score) (66.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sshape_build_box` **(Many-Argument Workhorses)** (Impact: 53.4)
  * `sshape_build_cylinder` **(Many-Argument Workhorses)** (Impact: 22.8)
  * `sshape_build_sphere` **(Many-Argument Workhorses)** (Impact: 22.6)
    * *Intent:* */
  * `sshape_build_torus` **(Many-Argument Workhorses)** (Impact: 18.7)
    * *Intent:* */
  * `sshape_build_plane` **(Compute Cores)** (Impact: 18.0)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 76 instances
* *State Mutation (weighted view):* 293
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 154`, Calls & Signatures With Arguments `args: 115`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 141`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 66`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 187`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.355
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.012821
  * `Imports (Out-Degree: 0):` assert.h, math.h, stdbool.h, stddef.h, stdint.h, string.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sokol/gl.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 7.63)
- **Top Global Matches:** file_cluster_2: 7.63, file_cluster_15: 7.643, file_cluster_11: 7.696
- **Magnitude:** 440.98 | **LOC:** 1331 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 14.827; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (72.6%), Debt Markers (formerly Tech Debt) (8.5%)
- **Documentation Coverage:** 84.9624% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lookat` **(State Mutators)** (Impact: 3.3)
  * `v3fT2fC4f` **(State Mutators)** (Impact: 3.3)
  * `v3fT2fC4b` **(State Mutators)** (Impact: 3.3)
  * `sgl_lookat` **(State Mutators)** (Impact: 3.2)
  * `sgl_v3f_t2f_c4f` **(State Mutators)** (Impact: 3.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 180`, Function Declarations `func_start: 177`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 97`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 41`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.827
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.144305
  * `Imports (Out-Degree: 1):` builtin, gfx.zig, std
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `build.zig` (ZIG | Tier 1)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.627)
- **Top Global Matches:** file_cluster_6: 6.627, file_cluster_4: 7.303, file_cluster_15: 14.642
- **Magnitude:** 262.44 | **LOC:** 618 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.29; role: Isolated/Orphan
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (66.3%), Guard Balance (formerly Safety Score) (42.6%), Complexity Load (formerly Cognitive Load) (15.4%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buildLibSokol` **(Many-Argument Workhorses)** (Impact: 94.7)
  * `build` **(Defensive Guards)** (Impact: 32.1)
  * `emLinkStep` **(Many-Argument Workhorses)** (Impact: 28.9)
  * `resolveSokolBackend` **(Compute Cores)** (Impact: 19.8)
    * *Intent:* // helper function to resolve .auto backend based on target platform
  * `buildExample` **(Many-Argument Workhorses)** (Impact: 14.0)
    * *Intent:* // build one of the examples
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 106`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 15`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.29
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` builtin, shdc, std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/sokol/app.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.064)
- **Top Global Matches:** file_cluster_11: 6.064, file_cluster_2: 7.196, file_cluster_15: 7.199
- **Magnitude:** 251.04 | **LOC:** 2476 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 21.13; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (72.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.9%), Guard Balance (formerly Safety Score) (47.5%)
- **Documentation Coverage:** 0.6024% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bindMouseCursorImage` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* /// associate a custom mouse cursor image to a sapp_mouse_cursor enum entry
  * `sapp_bind_mouse_cursor_image` **(State Mutators)** (Impact: 1.8)
    * *Intent:* /// associate a custom mouse cursor image to a sapp_mouse_cursor enum entry
  * `cStrToZig` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* // helper function to convert a C string to a Zig string slice
  * `showKeyboard` **(State Mutators)** (Impact: 1.6)
    * *Intent:* /// show or hide the mobile device onscreen keyboard
  * `showMouse` **(State Mutators)** (Impact: 1.6)
    * *Intent:* /// show or hide the mouse cursor
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 123`, Function Declarations `func_start: 111`, Class / Struct Declarations `class_start: 34`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Commented-Out Code `dead_code: 38`, TODO / Stub Markers `planned_debt: 23`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 100`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 227`, Locks & Synchronization `sync_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.154138
  * `Imports (Out-Degree: 0):` builtin, std
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/sokol/debugtext.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.837)
- **Top Global Matches:** file_cluster_12: 7.837, file_cluster_11: 9.074, file_cluster_15: 9.091
- **Magnitude:** 184.84 | **LOC:** 887 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 14.827; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (65.6%), Guard Balance (formerly Safety Score) (47.9%), Complexity Load (formerly Cognitive Load) (4.0%)
- **Documentation Coverage:** 65.0407% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `asRange` **(Defensive Guards)** (Impact: 10.9)
    * *Intent:* // helper function to convert "anything" to a Range struct
  * `print` **(Defensive Guards)** (Impact: 3.8)
    * *Intent:* // std.fmt-style formatted print
  * `color4b` **(State Mutators)** (Impact: 2.4)
  * `color4f` **(State Mutators)** (Impact: 2.4)
  * `sdtx_color4b` **(State Mutators)** (Impact: 2.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* Public / Exported Surface `api: 49`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 59`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.827
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.144305
  * `Imports (Out-Degree: 1):` builtin, gfx.zig, std
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sokol/c/sokol_log.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.871)
- **Top Global Matches:** file_cluster_8: 6.871, file_cluster_6: 17.217, file_cluster_3: 20.16
- **Magnitude:** 158.2 | **LOC:** 335 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 34.239; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.6%), Complexity Load (formerly Cognitive Load) (54.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `slog_func` **(Many-Argument Workhorses)** (Impact: 52.2)
  * `_slog_itoa` **(Compute Cores)** (Impact: 8.7)
  * `_slog_append` **(Compute Cores)** (Impact: 8.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 32`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 7`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 34.239
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.061086
  * `Imports (Out-Degree: 0):` log.h, assert.h, emscripten.h, stddef.h, stdint.h, stdio.h, stdlib.h, syslog.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/sokol/shape.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.053)
- **Top Global Matches:** file_cluster_15: 7.053, file_cluster_11: 7.52, file_cluster_16: 8.817
- **Magnitude:** 135.56 | **LOC:** 653 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 14.827; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (64.8%), Complexity Load (formerly Cognitive Load) (4.2%)
- **Documentation Coverage:** 74.6835% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `asRange` **(Defensive Guards)** (Impact: 10.9)
    * *Intent:* // helper function to convert "anything" to a Range struct
  * `color4f` **(Parameter Forwarders)** (Impact: 2.4)
    * *Intent:* /// helper functions to build packed color value from floats or bytes
  * `color4b` **(Parameter Forwarders)** (Impact: 2.4)
  * `sshape_color_4f` **(State Mutators)** (Impact: 2.3)
    * *Intent:* /// helper functions to build packed color value from floats or bytes
  * `sshape_color_4b` **(State Mutators)** (Impact: 2.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.827
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.144305
  * `Imports (Out-Degree: 1):` builtin, gfx.zig, std
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sokol/sgimgui.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.945)
- **Top Global Matches:** file_cluster_7: 7.945, file_cluster_14: 9.567, file_cluster_12: 11.007
- **Magnitude:** 124.52 | **LOC:** 388 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 14.827; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (26.3%)
- **Documentation Coverage:** 98.9474% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cStrToZig` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* // helper function to convert a C string to a Zig string slice
  * `setup` **(State Mutators)** (Impact: 1.6)
  * `drawMenu` **(Type Conversions)** (Impact: 1.6)
  * `drawBufferWindow` **(Type Conversions)** (Impact: 1.6)
  * `drawImageWindow` **(Type Conversions)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.827
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.144305
  * `Imports (Out-Degree: 0):` builtin, std
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `examples/math.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.194)
- **Top Global Matches:** file_cluster_15: 5.194, file_cluster_11: 5.901, file_cluster_2: 7.547
- **Magnitude:** 107.7 | **LOC:** 291 | **CtrlFlow:** 7.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **1**; blast radius 38.27; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (81.7%), Guard Balance (formerly Safety Score) (54.6%), Complexity Load (formerly Cognitive Load) (29.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mul` **(Defensive Guards)** (Impact: 5.8)
  * `norm` **(Compute Cores)** (Impact: 4.6)
  * `eq` **(Parameter Forwarders)** (Impact: 3.7)
  * `lookat` **(Many-Argument Workhorses)** (Impact: 3.3)
  * `persp` **(Parameter Forwarders)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 38.27
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.128205
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/sokol/imgui.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.207)
- **Top Global Matches:** file_cluster_15: 7.207, file_cluster_12: 7.769, file_cluster_2: 7.809
- **Magnitude:** 91.3 | **LOC:** 601 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 14.827; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (58.6%), Guard Balance (formerly Safety Score) (50.1%), Debt Markers (formerly Tech Debt) (22.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `imtextureidWithSampler` **(Parameter Forwarders)** (Impact: 1.9)
  * `addMousePosEvent` **(State Mutators)** (Impact: 1.9)
  * `addTouchPosEvent` **(State Mutators)** (Impact: 1.9)
  * `addMouseButtonEvent` **(State Mutators)** (Impact: 1.9)
  * `addMouseWheelEvent` **(State Mutators)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.827
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.144305
  * `Imports (Out-Degree: 2):` app.zig, builtin, gfx.zig, std
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sokol/c/sokol_time.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.096)
- **Top Global Matches:** file_cluster_15: 6.096, file_cluster_17: 7.181, file_cluster_16: 7.936
- **Magnitude:** 81.06 | **LOC:** 320 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 10.388; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.8%), Connectivity (formerly Api Exposure) (62.0%), Guard Balance (formerly Safety Score) (53.8%), Complexity Load (formerly Cognitive Load) (13.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stm_round_to_common_refresh_rate` **(Compute Cores)** (Impact: 6.3)
  * `stm_diff` **(Compute Cores)** (Impact: 5.6)
  * `stm_laptime` **(Compute Cores)** (Impact: 3.3)
  * `_stm_int64_muldiv` **(Parameter Forwarders)** (Impact: 2.2)
  * `stm_now` **(Type Conversions)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.012821
  * `Imports (Out-Degree: 0):` assert.h, emscripten.h, mach_time.h, stdint.h, string.h, time.h, windows.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/sokol/fetch.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.78)
- **Top Global Matches:** file_cluster_15: 6.78, file_cluster_11: 6.837, file_cluster_2: 8.156
- **Magnitude:** 79.2 | **LOC:** 1166 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 14.827; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (52.5%), Dead Code Surface (formerly Dead Code) (19.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (11.4%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `asRange` **(Defensive Guards)** (Impact: 10.9)
    * *Intent:* // helper function to convert "anything" to a Range struct
  * `bindBuffer` **(State Mutators)** (Impact: 1.9)
    * *Intent:* /// bind a data buffer to a request (request must not currently have a buffer bound, must be called ...
  * `sfetch_bind_buffer` **(State Mutators)** (Impact: 1.8)
    * *Intent:* /// bind a data buffer to a request (request must not currently have a buffer bound, must be called ...
  * `cStrToZig` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* // helper function to convert a C string to a Zig string slice
  * `setup` **(State Mutators)** (Impact: 1.6)
    * *Intent:* /// setup sokol-fetch (can be called on multiple threads)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Commented-Out Code `dead_code: 15`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 48`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.827
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.144305
  * `Imports (Out-Degree: 0):` builtin, std
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `examples/mrt.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.38)
- **Top Global Matches:** file_cluster_15: 6.38, file_cluster_2: 7.138, file_cluster_11: 7.857
- **Magnitude:** 74.26 | **LOC:** 314 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 7.29; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.1%), Complexity Load (formerly Cognitive Load) (17.3%), Connectivity (formerly Api Exposure) (6.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(I/O & Config Routines)** (Impact: 9.0)
  * `recreateOffscreenAttachments` **(Many-Argument Workhorses)** (Impact: 5.5)
    * *Intent:* // helper function to create or re-create attachment resources
  * `event` **(Generic / Templated Code)** (Impact: 3.1)
  * `frame` **(I/O & Config Routines)** (Impact: 3.0)
  * `computeMVP` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* // compute model-view-projection matrix
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 27`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.29
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` math.zig, mrt.glsl.zig, sokol, std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/sokol/c/sokol_glue.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.054)
- **Top Global Matches:** file_cluster_15: 7.054, file_cluster_17: 7.53, file_cluster_16: 7.779
- **Magnitude:** 64.48 | **LOC:** 208 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 8.839; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.4%), Connectivity (formerly Api Exposure) (46.8%), Complexity Load (formerly Cognitive Load) (37.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_sglue_to_sgpixelformat` **(Compute Cores)** (Impact: 14.8)
  * `sglue_swapchain` **(I/O & Config Routines)** (Impact: 2.5)
  * `sglue_environment` **(I/O & Config Routines)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 35`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.839
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.012821
  * `Imports (Out-Degree: 1):` assert.h, string.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `examples/instancing.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.546)
- **Top Global Matches:** file_cluster_12: 6.546, file_cluster_15: 7.687, file_cluster_11: 7.927
- **Magnitude:** 63.92 | **LOC:** 186 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.29; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (61.8%), Complexity Load (formerly Cognitive Load) (54.2%), Connectivity (formerly Api Exposure) (6.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `frame` **(I/O & Config Routines)** (Impact: 8.3)
  * `init` **(I/O & Config Routines)** (Impact: 2.5)
  * `computeVsParams` **(Parameter Forwarders)** (Impact: 2.1)
  * `rand` **(Type Conversions)** (Impact: 1.9)
  * `xorshift32` **(Interface Declarations)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.29
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` math.zig, instancing.glsl.zig, sokol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/shapes.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.538)
- **Top Global Matches:** file_cluster_12: 6.538, file_cluster_2: 8.058, file_cluster_15: 8.606
- **Magnitude:** 52.78 | **LOC:** 200 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 7.29; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (59.2%), Complexity Load (formerly Cognitive Load) (17.1%), Connectivity (formerly Api Exposure) (6.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `input` **(State Mutators)** (Impact: 6.2)
  * `init` **(I/O & Config Routines)** (Impact: 4.5)
  * `frame` **(I/O & Config Routines)** (Impact: 3.0)
  * `main` **(I/O & Config Routines)** (Impact: 1.5)
  * `cleanup` **(State Mutators)** (Impact: 1.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 24`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.29
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` math.zig, shapes.glsl.zig, sokol, std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `examples/texcube.zig` (ZIG) | Magnitude: 28.46 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 117), Variable Declarations (core_var_decl: 22), snake_case Names (design_snake_case: 21), State Mutation (state_mutation: 12)
- `examples/cube.zig` (ZIG) | Magnitude: 22.98 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 94), Variable Declarations (core_var_decl: 20), snake_case Names (design_snake_case: 20), Global State (globals: 9)
- `src/sokol/fetch.zig` (ZIG) | Magnitude: 79.2 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Documentation Blocks (doc: 48), Variable Declarations (core_var_decl: 43), Calls & Signatures With Arguments (args: 34)
- `examples/noninterleaved.zig` (ZIG) | Magnitude: 24.86 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Variable Declarations (core_var_decl: 22), snake_case Names (design_snake_case: 22), State Mutation (state_mutation: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/sokol/sokol.zig` (ZIG) | Magnitude: 27.24 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Public / Exported Surface (api: 12), Global State (globals: 12), Imports & Includes (import: 12), Variable Declarations (core_var_decl: 12)
- `src/sokol/gl.zig` (ZIG) | Magnitude: 440.98 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Math & Scientific Calls (scientific: 346), Calls & Signatures With Arguments (args: 180), Function Declarations (func_start: 177), Space Indentation (indent_spaces: 125)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/sokol/c/sokol_app.h` -> Churn: **100.0%** | Cog Load: 60.9612% | Debt: 11.5726%
- `src/sokol/c/sokol_gfx.h` -> Churn: **89.79%** | Cog Load: 69.389% | Debt: 10.1964%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/sokol/c/sokol_gfx.h` -> **GH Action** (100.0% isolated ownership) | Magnitude: 17179.52
- `src/sokol/c/sokol_app.h` -> **GH Action** (100.0% isolated ownership) | Magnitude: 7610.34
- `src/sokol/c/sokol_gfx_imgui.h` -> **GH Action** (100.0% isolated ownership) | Magnitude: 3623.24
- `src/sokol/c/sokol_gl.h` -> **GH Action** (100.0% isolated ownership) | Magnitude: 1811.84
- `src/sokol/c/sokol_fetch.h` -> **GH Action** (100.0% isolated ownership) | Magnitude: 1434.84

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/sokol/c/sokol_app.h` -> **Severity: 0.117** (Bridge: 0.0012 * Flux: 99.9741%)
- `src/sokol/c/sokol_imgui.h` -> **Severity: 0.025** (Bridge: 0.0003 * Flux: 74.1925%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/sokol/sgimgui.zig` -> **Severity: 11.544** (Embedded: 0.1443 * Error Risk: 80.0%)
- `src/sokol/c/sokol_gfx.h` -> **Severity: 9.181** (Embedded: 0.141 * Error Risk: 65.0996%)
- `src/sokol/gfx.zig` -> **Severity: 8.649** (Embedded: 0.1947 * Error Risk: 44.4192%)
- `src/sokol/app.zig` -> **Severity: 7.319** (Embedded: 0.1541 * Error Risk: 47.4829%)
- `src/sokol/imgui.zig` -> **Severity: 7.226** (Embedded: 0.1443 * Error Risk: 50.0714%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/sokol/gfx.zig` -> **Severity: 4916.266** (Blast Radius: 71.552 * Doc Risk: 68.709%)
- `src/sokol/c/sokol_gfx.h` -> **Severity: 4627.2** (Blast Radius: 46.272 * Doc Risk: 100.0%)
- `examples/math.zig` -> **Severity: 3827.0** (Blast Radius: 38.27 * Doc Risk: 100.0%)
- `src/sokol/c/sokol_log.h` -> **Severity: 3423.9** (Blast Radius: 34.239 * Doc Risk: 100.0%)
- `src/sokol/c/sokol_app.h` -> **Severity: 2806.1** (Blast Radius: 28.061 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`memory_alloc`:** 8 literal sites + 18 sites through wrappers = 26

- `_sgimgui_malloc_clear` (function, memory_alloc, via _sgimgui_malloc): 6 call sites in 1 files -- `src/sokol/c/sokol_gfx_imgui.h`
- `_sgimgui_malloc` (function, memory_alloc, primitive): 5 call sites in 1 files -- `src/sokol/c/sokol_gfx_imgui.h`
- `_sgimgui_bin_dup` (function, memory_alloc, via _sgimgui_malloc): 2 call sites in 1 files -- `src/sokol/c/sokol_gfx_imgui.h`
- `_sgimgui_str_dup` (function, memory_alloc, via _sgimgui_malloc): 2 call sites in 1 files -- `src/sokol/c/sokol_gfx_imgui.h`
- `_sgimgui_capture_grow_ubuf` (function, memory_alloc, via _sgimgui_realloc): 1 call sites in 1 files -- `src/sokol/c/sokol_gfx_imgui.h`
- `_sgimgui_capture_init` (function, memory_alloc, via _sgimgui_malloc): 1 call sites in 1 files -- `src/sokol/c/sokol_gfx_imgui.h`
- `_sgimgui_realloc` (function, memory_alloc, via _sgimgui_malloc): 1 call sites in 1 files -- `src/sokol/c/sokol_gfx_imgui.h`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 9300 call pairs -- scoped 42.2%, unique 1.5%, ambiguous 0.6%, external 55.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 8029 | 42.2% | 1.8% | 0.4% | 55.6% |
| zig | 1264 | 42.1% | 0.0% | 1.7% | 56.2% |
| html | 7 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 37 source files by call graph, 13 headers by include count, 29 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/sokol/debugtext.zig` | 1 | 1 | 2 |

| Header | Files that include it |
|---|---|
| `src/sokol/c/sokol_defines.h` | 12 |
| `src/sokol/c/sokol_gfx.h` | 7 |
| `src/sokol/c/sokol_app.h` | 4 |
| `src/sokol/c/sokol_imgui.h` | 2 |
| `src/sokol/c/sokol_log.h` | 2 |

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
