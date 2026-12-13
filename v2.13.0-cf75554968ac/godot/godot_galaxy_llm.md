# ARCHITECTURAL_BRIEF: godot
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/godotengine/godot.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 6916 analyzed artifact(s), 1293554 LOC.
- **Load-bearing artifact:** `core/error/error_macros.cpp` -- 1283 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `scene/register_scene_types.cpp` -- pulls in 313 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `servers/rendering/shader_language.cpp` at magnitude 15537.62 (structural weight, not risk).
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
| Total Artifacts | 14219 |
| Analyzed Artifacts (Scanned) | 6916 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 7303 |
| Total LOC | 1293554 |
| Volatility Index | 0.002 |
| % Scanned of codebase = | 48.6% |
| Dominant Lang | CPP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3774 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1348 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 30.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 117 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CPP | 3583 | 1146665 | 51.8% |
| XML | 1420 | 34 | 20.5% |
| PLAINTEXT | 680 | 2 | 9.8% |
| PYTHON | 334 | 16397 | 4.8% |
| CSHARP | 291 | 35292 | 4.2% |
| JAVA | 190 | 29359 | 2.7% |
| GLSL | 141 | 27129 | 2.0% |
| OBJECTIVE-C | 108 | 17500 | 1.6% |
| KOTLIN | 50 | 7194 | 0.7% |
| MARKDOWN | 26 | 0 | 0.4% |
| JAVASCRIPT | 26 | 6336 | 0.4% |
| YAML | 25 | 1324 | 0.4% |
| C | 17 | 4119 | 0.2% |
| GROOVY | 11 | 1411 | 0.2% |
| SHELL | 6 | 306 | 0.1% |
| JSON | 3 | 363 | 0.0% |
| CSV | 2 | 11 | 0.0% |
| MAKEFILE | 1 | 25 | 0.0% |
| SWIFT | 1 | 21 | 0.0% |
| BATCH | 1 | 66 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 6914 |
| unknown | unknown | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 36%, Large Core Modules (3) 18%, Declarative / Non-Code 16%, Interface Declarations Files 7%, Parameter Forwarders Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 6193 | 89.5% |
| Unknown | 2 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 704 | 10.2% |
| Static: Minified & Vendor Opaque Mass | 17 | 0.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 7303*

**Composition by Extension & Reason:**
- `.h`: 2357x Excluded (ignored directory: thirdparty), 1x Excluded (Machine-Generated Source Code Signature: 5103 LOC), 1x Excluded (Machine-Generated Source Code Signature: 1423 LOC)
- `.xml`: 917x Excluded (ignored directory: classes), 27x Excluded (ignored directory: thirdparty), 2x Excluded (ignored directory: dist)
- `.c`: 902x Excluded (ignored directory: thirdparty), 2x Excluded (Machine-Generated Source Code Signature: 68 LOC), 1x Excluded (Machine-Generated Source Code Signature: 14005 LOC)
- `.gd`: 754x Unsupported Format (.gd), 39x Excluded: Neighborhood Micro-Mass Limit Exceeded, 10x Excluded (Unsupported Extension: '.gd')
- `.cpp`: 670x Excluded (ignored directory: thirdparty), 1x Excluded (Embedded Hex Payload: 7192 hex tokens in 3653 LOC), 1x Excluded (ignored directory: dist)
- `.hh`: 267x Excluded (ignored directory: thirdparty)
- `.hpp`: 201x Excluded (ignored directory: thirdparty)
- `.out`: 136x Excluded: Neighborhood Micro-Mass Limit Exceeded, 1x Excluded (Saturation: Line 3 exceeds 500 chars)
- `.cfg`: 131x Unsupported Format (.cfg)
- `no_extension`: 74x Excluded (ignored directory: thirdparty), 26x Excluded (ignored directory: dist), 23x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.po`: 113x Excluded (Unsupported Extension: '.po')
- `.cc`: 113x Excluded (ignored directory: thirdparty)
- `.patch`: 80x Excluded (ignored directory: thirdparty), 2x Excluded (Unsupported Extension: '.patch')
- `.strings`: 69x Excluded (ignored directory: dist)
- `.txt`: 34x Excluded (ignored directory: thirdparty), 1x Excluded (Embedded Array/Matrix Payload: 47748 commas in 2223 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 18.2 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 97.0 | 28.7 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 23.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 19.1 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 10.8 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 29.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.1 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 30.8 | 0.5 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 8.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 51.1 | 80.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 99.8 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 18115 | 1680 | 4 | `scene/resources/animation.cpp` |
| cleanup | 1357 | 504 | 0 | `drivers/d3d12/rendering_device_driver_d3d12.cpp` |
| guards | 134809 | 3733 | 49 | `scene/resources/visual_shader_nodes.h` |
| danger | 6101 | 1056 | 1 | `modules/mono/glue/runtime_interop.cpp` |
| concurrency | 2758 | 305 | 0 | `modules/text_server_adv/text_server_adv.cpp` |
| connectivity | 19881 | 2417 | 6 | `servers/physics_3d/physics_server_3d_dummy.h` |
| io | 1450 | 314 | 0 | `doc/tools/make_rst.py` |
| crypto | 1 | 1 | 0 | `methods.py` |
| ipc | 166 | 43 | 0 | `methods.py` |
| time | 49 | 17 | 0 | `platform/android/java/lib/src/main/java/com/google/android/vending/expansion/downloader/impl/HttpDateTime.java` |
| serialization | 27 | 15 | 0 | `modules/mono/editor/GodotTools/GodotTools/Ides/MessagingServer.cs` |
| regex | 82 | 30 | 0 | `platform/windows/detect.py` |
| events | 4412 | 483 | 0 | `editor/inspector/editor_properties_array_dict.cpp` |
| tests | 13029 | 230 | 0 | `tests/scene/test_text_edit.cpp` |
| docs | 14498 | 634 | 0 | `modules/mono/glue/GodotSharp/GodotSharp/Core/Mathf.cs` |
| debt | 2355 | 618 | 0 | `tests/scene/test_control.cpp` |
| mutation | 352919 | 3732 | 114 | `servers/rendering/shader_language.cpp` |
| dead_code | 34431 | 1969 | 12 | `scene/resources/visual_shader_nodes.cpp` |
| credential | 20 | 15 | 0 | `drivers/gles3/storage/material_storage.cpp` |
| threat | 36 | 4 | 0 | `scene/resources/font.cpp` |
| ml_ai | 1595 | 91 | 0 | `modules/mono/glue/GodotSharp/GodotSharp/Core/Vector3.cs` |
| ui | 143 | 28 | 0 | `platform/android/java/editor/src/main/java/org/godotengine/editor/embed/GameMenuFragment.kt` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `doc/tools/make_rst.py` (Hits: 172)
- `methods.py` (Hits: 62)
- `platform/linuxbsd/wayland/wayland_embedder.cpp` (Hits: 59)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **error_macros.cpp** (`core/error/error_macros.cpp`) — 1283 inbound connections
2. **ustring.h** (`core/string/ustring.h`) — 1221 inbound connections
3. **vector.h** (`core/templates/vector.h`) — 1071 inbound connections
4. **object.h** (`core/object/object.h`) — 975 inbound connections
5. **ustring.cpp** (`core/string/ustring.cpp`) — 908 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **register_scene_types.cpp** (`scene/register_scene_types.cpp`) — 313 outbound dependencies
2. **editor_node.cpp** (`editor/editor_node.cpp`) — 156 outbound dependencies
3. **register_editor_types.cpp** (`editor/register_editor_types.cpp`) — 111 outbound dependencies
4. **node_3d_editor_plugin.cpp** (`editor/scene/3d/node_3d_editor_plugin.cpp`) — 84 outbound dependencies
5. **main.cpp** (`main/main.cpp`) — 84 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `ShaderLanguage::_parse_expression` **(Many-Argument Workhorses)** (@ `servers/rendering/shader_language.cpp`) -> Impact: **1628.0** | LOC: 1880
- `ShaderLanguage::_parse_shader` **(Many-Argument Workhorses)** (@ `servers/rendering/shader_language.cpp`) -> Impact: **1381.8** | LOC: 1921
- `ShaderCompiler::_dump_node_code` **(Many-Argument Workhorses)** (@ `servers/rendering/shader_compiler.cpp`) -> Impact: **1184.9** | LOC: 1070
- `Main::setup` **(Many-Argument Workhorses)** (@ `main/main.cpp`) -> Impact: **1180.4** | LOC: 1606
  * *Intent:* * command line arguments to configure things accordingly. * If p_second_phase is true, it will chain into setup2() (default behavior). This is * disab...
- `DisplayServerWindows::WndProc` **(Many-Argument Workhorses)** (@ `platform/windows/display_server_windows.cpp`) -> Impact: **1156.3** | LOC: 1391
  * *Intent:* // The window procedure for our window class "Engine", used to handle processing of window-related system messages/events. // See: https://docs.micros...
- `RichTextLabel::_draw_line` **(Many-Argument Workhorses)** (@ `scene/gui/rich_text_label.cpp`) -> Impact: **1058.9** | LOC: 699
- `VisualShader::_write_node` **(Many-Argument Workhorses)** (@ `scene/resources/visual_shader.cpp`) -> Impact: **1039.5** | LOC: 560
- `TextServerAdvanced::_ensure_glyph` **(Many-Argument Workhorses)** (@ `modules/text_server_adv/text_server_adv.cpp`) -> Impact: **974.7** | LOC: 1367
  * *Intent:* /*************************************************************************/ /* Font Cache */ /********************************************************...
- `ShaderLanguage::_validate_operator` **(Many-Argument Workhorses)** (@ `servers/rendering/shader_language.cpp`) -> Impact: **969.1** | LOC: 491
- `GDScriptCompiler::_parse_expression` **(Many-Argument Workhorses)** (@ `modules/gdscript/gdscript_compiler.cpp`) -> Impact: **940.7** | LOC: 1178

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `scene/gui` | 130 | 62819.64 | 34.18% | 32.05% |
| `scene/resources` | 139 | 54379.8 | 30.38% | 38.45% |
| `servers/rendering` | 62 | 48636.84 | 36.48% | 32.17% |
| `modules/gdscript` | 39 | 35818.5 | 40.8% | 15.39% |
| `core/io` | 106 | 24076.1 | 29.16% | 34.23% |
| `scene/3d` | 117 | 23829.16 | 31.22% | 34.33% |
| `core/math` | 89 | 21409.22 | 41.57% | 28.09% |
| `servers/rendering/renderer_rd/storage_rd` | 21 | 17717.7 | 36.49% | 36.8% |
| `editor/animation` | 21 | 17105.36 | 36.87% | 29.27% |
| `core/variant` | 38 | 16197.06 | 30.36% | 40.92% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/ISSUE_TEMPLATE/bug_report.yml` -> **100.0%** Exposure
- `misc/utility/godot_gdb_pretty_print.py` -> **100.0%** Exposure
- `core/config/engine.cpp` -> **100.0%** Exposure
- `core/crypto/crypto_core.cpp` -> **100.0%** Exposure
- `core/debugger/script_debugger.cpp` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `SConstruct` -> **100.0%** Exposure
- `core/core_builders.py` -> **100.0%** Exposure
- `core/crypto/SCsub` -> **100.0%** Exposure
- `core/extension/make_interface_header.py` -> **100.0%** Exposure
- `core/extension/make_wrappers.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `scene/resources/visual_shader_nodes.cpp` -> **867** Orphaned Functions | **0** Duplicates
- `modules/text_server_adv/text_server_adv.cpp` -> **265** Orphaned Functions | **0** Duplicates
- `servers/text/text_server_extension.cpp` -> **252** Orphaned Functions | **0** Duplicates
- `modules/mono/glue/GodotSharp/GodotSharp/Core/NativeInterop/NativeFuncs.cs` -> **237** Orphaned Functions | **0** Duplicates
- `modules/jolt_physics/jolt_physics_server_3d.cpp` -> **235** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `platform/android/java/editor/src/main/java/com/android/apksig/internal/util/X509CertificateUtils.java` -> **99.7922%** Exposure
- `platform/android/java/lib/src/main/java/org/godotengine/godot/utils/GodotNetUtils.java` -> **99.7922%** Exposure
- `modules/mbedtls/crypto_mbedtls.cpp` -> **29.6661%** Exposure
- `platform/macos/os_macos.mm` -> **22.2134%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `14` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `22212` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `servers/rendering/shader_language.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.278)
- **Top Global Matches:** file_cluster_8: 7.278, file_cluster_6: 17.95, file_cluster_3: 19.428
- **Magnitude:** 15537.62 | **LOC:** 12235 | **CtrlFlow:** 38.2% | **Authorship Centralization:** 37.5%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **9**; blast radius 0.059; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ShaderLanguage::_parse_expression` **(Many-Argument Workhorses)** (Impact: 1628.0)
  * `ShaderLanguage::_parse_shader` **(Many-Argument Workhorses)** (Impact: 1381.8)
  * `ShaderLanguage::_validate_operator` **(Many-Argument Workhorses)** (Impact: 969.1)
  * `ShaderLanguage::_parse_block` **(Many-Argument Workhorses)** (Impact: 798.7)
  * `ShaderLanguage::complete` **(Many-Argument Workhorses)** (Impact: 570.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2049 instances
* *State Mutation (weighted view):* 6316
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3414`, Structural Keywords (return/def/void/export) `structural_boundaries: 738`, Calls & Signatures With Arguments `args: 535`, Function Declarations `func_start: 97`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2218`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 93`
* *Architecture:* Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 173`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 40):` engine.h, os.h, local_vector.h, rb_set.h, renderer_compositor.h, rendering_server.h, rendering_server_globals.h, shader_types.h...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `modules/text_server_adv/text_server_adv.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.824)
- **Top Global Matches:** file_cluster_4: 7.824, file_cluster_6: 11.809, file_cluster_15: 12.862
- **Magnitude:** 9918.78 | **LOC:** 8441 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 70.6%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 0.048; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.1%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (76.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TextServerAdvanced::_ensure_glyph` **(Many-Argument Workhorses)** (Impact: 974.7)
    * *Intent:* /*************************************************************************/ /* Font Cache */ /******...
  * `TextServerAdvanced::_shape_run` **(Many-Argument Workhorses)** (Impact: 574.6)
  * `TextServerAdvanced::_ensure_cache_for_size` **(Many-Argument Workhorses)** (Impact: 528.4)
  * `TextServerAdvanced::_shaped_text_overrun_trim_to_width` **(Many-Argument Workhorses)** (Impact: 243.0)
  * `TextServerAdvanced::_is_valid_identifier` **(Compute Cores)** (Impact: 223.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1174 instances
* *State Mutation (weighted view):* 3779
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1588`, Structural Keywords (return/def/void/export) `structural_boundaries: 481`, Calls & Signatures With Arguments `args: 459`, Function Declarations `func_start: 298`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 1431`, Unreferenced Definitions `unreferenced_by_name: 265`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Imports & Includes `import: 18`
* *Defense:* Locks & Synchronization `sync_locks: 362`, Immutability (const/readonly/final) `immutability_locks: 608`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.048
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 54):` EdgeHolder.h, ShapeDistanceFinder.h, project_settings.h, contour-combiners.h, edge-selectors.h, error_macros.h, file_access.h, math_funcs_binary.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `scene/gui/rich_text_label.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.258)
- **Top Global Matches:** file_cluster_4: 8.258, file_cluster_6: 11.186, file_cluster_15: 13.93
- **Magnitude:** 9346.52 | **LOC:** 8433 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 22.2%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **25**; blast radius 0.065; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RichTextLabel::_draw_line` **(Many-Argument Workhorses)** (Impact: 1058.9)
  * `RichTextLabel::append_text` **(Many-Argument Workhorses)** (Impact: 755.2)
  * `RichTextLabel::_find_click_in_line` **(Many-Argument Workhorses)** (Impact: 396.5)
  * `RichTextLabel::gui_input` **(Compute Cores)** (Impact: 186.9)
  * `RichTextLabel::_shape_line` **(Many-Argument Workhorses)** (Impact: 178.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1233 instances
* *State Mutation (weighted view):* 4007
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1825`, Structural Keywords (return/def/void/export) `structural_boundaries: 387`, Calls & Signatures With Arguments `args: 584`, Function Declarations `func_start: 254`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1541`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 105`
* *Architecture:* Imports & Includes `import: 25`
* *Defense:* Locks & Synchronization `sync_locks: 31`, Immutability (const/readonly/final) `immutability_locks: 222`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.065
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 90):` input_map.h, resource_loader.h, math_defs.h, callable_mp.h, class_db.h, keyboard.h, os.h, translation_server.h...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `scene/gui/text_edit.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.441)
- **Top Global Matches:** file_cluster_4: 10.441, file_cluster_15: 13.303, file_cluster_16: 14.183
- **Magnitude:** 7406.0 | **LOC:** 9390 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 23.8%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **21**; blast radius 0.066; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.5%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (73.0%)
- **Documentation Coverage:** 99.5349% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TextEdit::_notification` **(Many-Argument Workhorses)** (Impact: 765.4)
  * `TextEdit::gui_input` **(Compute Cores)** (Impact: 259.3)
  * `TextEdit::alt_input` **(Compute Cores)** (Impact: 153.1)
  * `TextEdit::menu_option` **(Compute Cores)** (Impact: 115.1)
  * `TextEdit::_offset_carets_after` **(Many-Argument Workhorses)** (Impact: 74.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 914 instances
* *State Mutation (weighted view):* 2894
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1738`, Structural Keywords (return/def/void/export) `structural_boundaries: 706`, Calls & Signatures With Arguments `args: 846`, Function Declarations `func_start: 426`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1066`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 156`
* *Architecture:* Imports & Includes `import: 21`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 350`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.066
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 83):` engine.h, project_settings.h, input.h, input_map.h, callable_mp.h, class_db.h, script_language.h, keyboard.h...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `editor/scene/3d/node_3d_editor_plugin.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.582)
- **Top Global Matches:** file_cluster_6: 9.582, file_cluster_4: 9.822, file_cluster_15: 16.692
- **Magnitude:** 7322.48 | **LOC:** 11167 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 41.1%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **84**; blast radius 0.089; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (96.5%), Complexity Load (formerly Cognitive Load) (90.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Node3DEditorViewport::_sinput` **(Compute Cores)** (Impact: 670.2)
  * `Node3DEditorViewport::_notification` **(Many-Argument Workhorses)** (Impact: 262.3)
  * `Node3DEditorViewport::_menu_option` **(Many-Argument Workhorses)** (Impact: 177.6)
  * `Node3DEditorViewport::update_transform` **(Compute Cores)** (Impact: 153.5)
    * *Intent:* // Update the current transform operation in response to an input.
  * `Node3DEditorViewport::_transform_gizmo_select` **(Many-Argument Workhorses)** (Impact: 125.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 921 instances
* *State Mutation (weighted view):* 3149
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1953`, Structural Keywords (return/def/void/export) `structural_boundaries: 378`, Calls & Signatures With Arguments `args: 1465`, Function Declarations `func_start: 262`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 1307`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 171`
* *Architecture:* Imports & Includes `import: 84`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 378`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.089
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 200):` project_settings.h, input.h, input_map.h, resource_loader.h, geometry_3d.h, math_funcs.h, projection.h, callable_mp.h...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `modules/gltf/gltf_document.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.198)
- **Top Global Matches:** file_cluster_6: 6.198, file_cluster_4: 9.25, file_cluster_8: 16.247
- **Magnitude:** 7302.24 | **LOC:** 7268 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **36**; blast radius 0.063; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.9%)
- **Documentation Coverage:** 89.193% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GLTFDocument::_convert_animation_node_track` **(Many-Argument Workhorses)** (Impact: 334.2)
  * `GLTFDocument::_import_animation` **(Many-Argument Workhorses)** (Impact: 227.5)
  * `GLTFDocument::_parse_meshes` **(Many-Argument Workhorses)** (Impact: 203.5)
  * `GLTFDocument::export_object_model_property` **(Many-Argument Workhorses)** (Impact: 195.0)
  * `GLTFDocument::import_object_model_property` **(Many-Argument Workhorses)** (Impact: 180.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1106 instances
* *State Mutation (weighted view):* 3581
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1413`, Structural Keywords (return/def/void/export) `structural_boundaries: 293`, Calls & Signatures With Arguments `args: 347`, Function Declarations `func_start: 161`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1369`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 118`, Imports & Includes `import: 36`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 445`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.063
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 124):` engine.h, project_settings.h, crypto_core.h, config_file.h, dir_access.h, file_access.h, file_access_memory.h, json.h...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `editor/animation/animation_track_editor.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.7)
- **Top Global Matches:** file_cluster_4: 8.7, file_cluster_6: 9.278, file_cluster_15: 15.428
- **Magnitude:** 7175.06 | **LOC:** 9996 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 13.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **39**; blast radius 0.049; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (80.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AnimationTrackEditor::_edit_menu_pressed` **(Many-Argument Workhorses)** (Impact: 356.5)
  * `AnimationTrackEdit::_notification` **(Compute Cores)** (Impact: 167.5)
    * *Intent:* ////////////////////////////////////
  * `AnimationTrackEdit::gui_input` **(Compute Cores)** (Impact: 144.9)
  * `AnimationMultiTrackKeyEdit::_set` **(Many-Argument Workhorses)** (Impact: 137.6)
  * `AnimationTrackKeyEdit::_set` **(Many-Argument Workhorses)** (Impact: 119.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 903 instances
* *State Mutation (weighted view):* 2993
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1813`, Structural Keywords (return/def/void/export) `structural_boundaries: 511`, Calls & Signatures With Arguments `args: 1290`, Function Declarations `func_start: 305`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 1187`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 203`
* *Architecture:* Imports & Includes `import: 39`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 294`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.049
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 133):` animation_track_editor.h, project_settings.h, error_macros.h, input.h, resource_loader.h, callable_mp.h, class_db.h, translation_server.h...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `platform/windows/display_server_windows.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.278)
- **Top Global Matches:** file_cluster_4: 8.278, file_cluster_6: 12.534, file_cluster_15: 13.19
- **Magnitude:** 7141.7 | **LOC:** 8293 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 40.9%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **38**; blast radius 0.046; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.9%), Debt Markers (formerly Tech Debt) (91.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (80.6%)
- **Documentation Coverage:** 85.42% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DisplayServerWindows::WndProc` **(Many-Argument Workhorses)** (Impact: 1156.3)
    * *Intent:* // The window procedure for our window class "Engine", used to handle processing of window-related s...
  * `DisplayServerWindows::DisplayServerWindows` **(Many-Argument Workhorses)** (Impact: 497.8)
  * `DisplayServerWindows::_create_window` **(Many-Argument Workhorses)** (Impact: 195.8)
  * `DisplayServerWindows::_get_window_style` **(Many-Argument Workhorses)** (Impact: 140.1)
  * `DisplayServerWindows::window_set_flag` **(Many-Argument Workhorses)** (Impact: 97.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 775 instances
* *State Mutation (weighted view):* 2640
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1466`, Structural Keywords (return/def/void/export) `structural_boundaries: 502`, Calls & Signatures With Arguments `args: 637`, Function Declarations `func_start: 249`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, State Mutation `state_mutation: 1090`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 214`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 38`
* *Defense:* Locks & Synchronization `sync_locks: 7`, Immutability (const/readonly/final) `immutability_locks: 289`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.046
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 93):` avrt.h, engine.h, project_settings.h, input.h, dir_access.h, file_access.h, marshalls.h, xml_parser.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `scene/resources/2d/tile_set.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.919)
- **Top Global Matches:** file_cluster_4: 8.919, file_cluster_15: 11.603, file_cluster_16: 12.716
- **Magnitude:** 7126.64 | **LOC:** 7210 | **CtrlFlow:** 31.9% | **Authorship Centralization:** 30.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **13**; blast radius 0.062; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.8%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (79.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TileSet::get_neighbor_cell` **(Compute Cores)** (Impact: 614.0)
  * `TileSet::_set` **(Many-Argument Workhorses)** (Impact: 280.5)
  * `TileSet::transform_coords_layout` **(Many-Argument Workhorses)** (Impact: 144.0)
  * `TileSet::_get_half_offset_corner_or_side_terrain_peering_bit_polygon` **(Many-Argument Workhorses)** (Impact: 142.0)
  * `TileSet::_get` **(Compute Cores)** (Impact: 140.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 879 instances
* *State Mutation (weighted view):* 2832
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1619`, Structural Keywords (return/def/void/export) `structural_boundaries: 657`, Calls & Signatures With Arguments `args: 887`, Function Declarations `func_start: 364`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1074`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 155`
* *Architecture:* Imports & Includes `import: 13`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 275`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.062
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 59):` engine.h, marshalls.h, geometry_2d.h, callable_mp.h, class_db.h, local_vector.h, rb_set.h, control.h...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `modules/gdscript/gdscript_analyzer.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.135)
- **Top Global Matches:** file_cluster_8: 6.135, file_cluster_6: 12.722, file_cluster_4: 21.295
- **Magnitude:** 7080.34 | **LOC:** 6634 | **CtrlFlow:** 40.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **14**; blast radius 0.057; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GDScriptAnalyzer::reduce_call` **(Many-Argument Workhorses)** (Impact: 512.6)
  * `GDScriptAnalyzer::reduce_subscript` **(Many-Argument Workhorses)** (Impact: 364.5)
  * `GDScriptAnalyzer::reduce_identifier` **(Many-Argument Workhorses)** (Impact: 205.7)
  * `GDScriptAnalyzer::resolve_class_member` **(Many-Argument Workhorses)** (Impact: 187.0)
  * `GDScriptAnalyzer::resolve_function_signature` **(Many-Argument Workhorses)** (Impact: 174.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 746 instances
* *State Mutation (weighted view):* 2369
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1826`, Structural Keywords (return/def/void/export) `structural_boundaries: 409`, Calls & Signatures With Arguments `args: 379`, Function Declarations `func_start: 112`
* *Risk/State:* State Mutation `state_mutation: 877`, TODO / Stub Markers `planned_debt: 19`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 83`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 199`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.057
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 59):` engine.h, project_settings.h, core_constants.h, file_access.h, resource_loader.h, class_db.h, script_language.h, hash_map.h...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `servers/rendering/rendering_device.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.352)
- **Top Global Matches:** file_cluster_4: 6.352, file_cluster_6: 10.733, file_cluster_15: 11.932
- **Magnitude:** 6985.86 | **LOC:** 9463 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 29.4%
- **Blast Radius:** changing it is visible to **67** in-repo importer(s); it depends on **15**; blast radius 0.313; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RenderingDevice::uniform_set_create` **(Many-Argument Workhorses)** (Impact: 265.3)
  * `RenderingDevice::_render_pass_create` **(Many-Argument Workhorses)** (Impact: 145.5)
    * *Intent:* /*********************/ /**** FRAMEBUFFER ****/ /*********************/
  * `RenderingDevice::texture_create` **(Many-Argument Workhorses)** (Impact: 142.9)
    * *Intent:* /*****************/ /**** TEXTURE ****/ /*****************/
  * `RenderingDevice::initialize` **(Many-Argument Workhorses)** (Impact: 95.3)
  * `RenderingDevice::draw_list_begin` **(Many-Argument Workhorses)** (Impact: 82.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 913 instances
* *State Mutation (weighted view):* 3291
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1189`, Structural Keywords (return/def/void/export) `structural_boundaries: 351`, Calls & Signatures With Arguments `args: 1252`, Function Declarations `func_start: 273`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 1465`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 138`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Locks & Synchronization `sync_locks: 21`, Immutability (const/readonly/final) `immutability_locks: 264`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.313
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 64):` engine.h, project_settings.h, dir_access.h, file_access.h, class_db.h, os.h, profiling.h, fixed_vector.h...
  * `Imported By (In-Degree: 67):` (Excluded from Brief to save tokens)

### `scene/gui/tree.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.411)
- **Top Global Matches:** file_cluster_4: 7.411, file_cluster_15: 9.294, file_cluster_16: 10.676
- **Magnitude:** 6925.4 | **LOC:** 7477 | **CtrlFlow:** 29.2% | **Authorship Centralization:** 15.4%
- **Blast Radius:** changing it is visible to **71** in-repo importer(s); it depends on **22**; blast radius 0.162; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (81.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Tree::draw_item` **(Many-Argument Workhorses)** (Impact: 575.7)
  * `Tree::propagate_mouse_event` **(Many-Argument Workhorses)** (Impact: 335.4)
  * `Tree::gui_input` **(Compute Cores)** (Impact: 333.2)
  * `Tree::_notification` **(Many-Argument Workhorses)** (Impact: 259.9)
  * `Tree::_find_item_at_pos` **(Many-Argument Workhorses)** (Impact: 224.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 916 instances
* *State Mutation (weighted view):* 2867
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1381`, Structural Keywords (return/def/void/export) `structural_boundaries: 535`, Calls & Signatures With Arguments `args: 734`, Function Declarations `func_start: 325`
* *Risk/State:* State Mutation `state_mutation: 1035`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 99`
* *Architecture:* Imports & Includes `import: 22`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 291`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.162
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 77):` climits, project_settings.h, input.h, math_funcs.h, callable_mp.h, class_db.h, keyboard.h, os.h...
  * `Imported By (In-Degree: 71):` (Excluded from Brief to save tokens)

### `scene/resources/animation.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.835)
- **Top Global Matches:** file_cluster_6: 6.835, file_cluster_4: 12.389, file_cluster_8: 13.644
- **Magnitude:** 6875.74 | **LOC:** 6559 | **CtrlFlow:** 31.1% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **4**; blast radius 0.113; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Animation::track_get_key_indices_in_range` **(Many-Argument Workhorses)** (Impact: 489.5)
  * `Animation::cubic_interpolate_in_time_variant` **(Many-Argument Workhorses)** (Impact: 262.3)
  * `Animation::_interpolate` **(Many-Argument Workhorses)** (Impact: 258.9)
  * `Animation::_set` **(Many-Argument Workhorses)** (Impact: 218.8)
  * `Animation::track_find_key` **(Many-Argument Workhorses)** (Impact: 217.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 790 instances
* *State Mutation (weighted view):* 2490
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1555`, Structural Keywords (return/def/void/export) `structural_boundaries: 518`, Calls & Signatures With Arguments `args: 334`, Function Declarations `func_start: 165`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 910`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 61`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 414`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.113
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 49):` animation.compat.inc, animation.h, marshalls.h, class_db.h
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `scene/resources/visual_shader_nodes.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.928)
- **Top Global Matches:** file_cluster_15: 8.928, file_cluster_11: 9.84, file_cluster_4: 10.001
- **Magnitude:** 6427.04 | **LOC:** 8589 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 0.057; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (99.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `VisualShaderNodeTexture::generate_code` **(Many-Argument Workhorses)** (Impact: 153.6)
  * `get_sampler_hint` **(Many-Argument Workhorses)** (Impact: 151.2)
    * *Intent:* //////////////
  * `VisualShaderNodeVectorOp::generate_code` **(Many-Argument Workhorses)** (Impact: 87.2)
  * `VisualShaderNodeIntOp::generate_code` **(Many-Argument Workhorses)** (Impact: 76.3)
  * `VisualShaderNodeUIntOp::generate_code` **(Many-Argument Workhorses)** (Impact: 76.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 521 instances
* *State Mutation (weighted view):* 1770
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1503`, Structural Keywords (return/def/void/export) `structural_boundaries: 1330`, Calls & Signatures With Arguments `args: 1218`, Function Declarations `func_start: 1039`
* *Risk/State:* State Mutation `state_mutation: 728`, Unreferenced Definitions `unreferenced_by_name: 867`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 981`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.057
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 32):` class_db.h, os.h, rendering_server.h, visual_shader_nodes.compat.inc, visual_shader_nodes.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `modules/gdscript/gdscript_parser.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.776)
- **Top Global Matches:** file_cluster_8: 7.776, file_cluster_6: 9.967, file_cluster_4: 18.181
- **Magnitude:** 6212.44 | **LOC:** 6541 | **CtrlFlow:** 34.6% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **11**; blast radius 0.057; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GDScriptParser::export_annotations` **(Many-Argument Workhorses)** (Impact: 240.7)
  * `GDScriptParser::DataType::to_property_info` **(Compute Cores)** (Impact: 153.8)
  * `_process_doc_line` **(Many-Argument Workhorses)** (Impact: 113.7)
  * `GDScriptParser::parse_statement` **(I/O & Config Routines)** (Impact: 101.0)
  * `GDScriptParser::parse_class_body` **(Compute Cores)** (Impact: 97.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 782 instances
* *State Mutation (weighted view):* 2471
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1707`, Structural Keywords (return/def/void/export) `structural_boundaries: 360`, Calls & Signatures With Arguments `args: 639`, Function Declarations `func_start: 177`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 907`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 116`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Immutability (const/readonly/final) `immutability_locks: 107`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.057
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 41):` project_settings.h, resource_loader.h, math_defs.h, class_db.h, string_builder.h, editor_settings.h, gdscript.h, gdscript_parser.h...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `drivers/vulkan/rendering_device_driver_vulkan.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.282)
- **Top Global Matches:** file_cluster_4: 6.282, file_cluster_6: 9.108, file_cluster_15: 12.811
- **Magnitude:** 6186.52 | **LOC:** 7438 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 26.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 0.048; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (90.4%), Complexity Load (formerly Cognitive Load) (90.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RenderingDeviceDriverVulkan::shader_create_from_container` **(Many-Argument Workhorses)** (Impact: 186.6)
  * `RenderingDeviceDriverVulkan::render_pipeline_create` **(Many-Argument Workhorses)** (Impact: 159.5)
  * `RenderingDeviceDriverVulkan::uniform_set_create` **(Many-Argument Workhorses)** (Impact: 154.1)
  * `RenderingDeviceDriverVulkan::swap_chain_resize` **(Many-Argument Workhorses)** (Impact: 115.8)
  * `RenderingDeviceDriverVulkan::_check_device_capabilities` **(I/O & Config Routines)** (Impact: 92.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 899 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 3626
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 932`, Structural Keywords (return/def/void/export) `structural_boundaries: 352`, Calls & Signatures With Arguments `args: 670`, Function Declarations `func_start: 185`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 1828`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 174`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 147`, Locks & Synchronization `sync_locks: 21`, Immutability (const/readonly/final) `immutability_locks: 390`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.048
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 42):` engine.h, project_settings.h, file_access.h, os.h, fixed_vector.h, vulkan_hooks.h, java_godot_wrapper.h, os_android.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `editor/editor_node.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.348)
- **Top Global Matches:** file_cluster_4: 8.348, file_cluster_6: 11.568, file_cluster_15: 13.729
- **Magnitude:** 5967.8 | **LOC:** 9612 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **117** in-repo importer(s); it depends on **156**; blast radius 0.166; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Debt Markers (formerly Tech Debt) (86.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `EditorNode::_menu_option_confirm` **(Many-Argument Workhorses)** (Impact: 451.6)
  * `EditorNode::_edit_current` **(Many-Argument Workhorses)** (Impact: 128.1)
  * `EditorNode::_notification` **(Compute Cores)** (Impact: 125.0)
  * `EditorNode::load_scene` **(Many-Argument Workhorses)** (Impact: 116.6)
  * `EditorNode::_dialog_action` **(Compute Cores)** (Impact: 114.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 560 instances
* *State Mutation (weighted view):* 1877
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1764`, Structural Keywords (return/def/void/export) `structural_boundaries: 467`, Calls & Signatures With Arguments `args: 1114`, Function Declarations `func_start: 300`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 757`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 212`
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 156`
* *Defense:* Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 322`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.166
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 335):` engine.h, project_settings.h, gdextension_manager.h, input.h, config_file.h, file_access.h, image.h, resource_importer.h...
  * `Imported By (In-Degree: 117):` (Excluded from Brief to save tokens)

### `platform/linuxbsd/x11/display_server_x11.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.981)
- **Top Global Matches:** file_cluster_4: 7.981, file_cluster_6: 8.773, file_cluster_15: 14.956
- **Magnitude:** 5775.62 | **LOC:** 7571 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 38.5%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **43**; blast radius 0.046; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.6%), Debt Markers (formerly Tech Debt) (89.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 98.9744% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DisplayServerX11::DisplayServerX11` **(Many-Argument Workhorses)** (Impact: 549.5)
  * `DisplayServerX11::process_events` **(I/O & Config Routines)** (Impact: 284.2)
  * `DisplayServerX11::_handle_key_event` **(Many-Argument Workhorses)** (Impact: 207.8)
  * `DisplayServerX11::_create_window` **(Many-Argument Workhorses)** (Impact: 127.5)
  * `DisplayServerX11::screen_get_usable_rect` **(Many-Argument Workhorses)** (Impact: 119.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 727 instances
* *State Mutation (weighted view):* 2375
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1304`, Structural Keywords (return/def/void/export) `structural_boundaries: 361`, Calls & Signatures With Arguments `args: 266`, Function Declarations `func_start: 194`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 921`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 183`
* *Architecture:* Imports & Includes `import: 43`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 213`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.046
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 85):` XKBlib.h, Xatom.h, Xutil.h, Xext.h, Xinerama.h, Xrender.h, shape.h, climits...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `drivers/d3d12/rendering_device_driver_d3d12.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.557)
- **Top Global Matches:** file_cluster_6: 6.557, file_cluster_4: 8.017, file_cluster_15: 15.648
- **Magnitude:** 5734.7 | **LOC:** 6395 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 43.8%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 0.049; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (94.3%), Complexity Load (formerly Cognitive Load) (92.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RenderingDeviceDriverD3D12::render_pipeline_create` **(Many-Argument Workhorses)** (Impact: 164.2)
  * `RenderingDeviceDriverD3D12::_resource_transition_batch` **(Many-Argument Workhorses)** (Impact: 150.1)
  * `RenderingDeviceDriverD3D12::uniform_set_create` **(Many-Argument Workhorses)** (Impact: 139.8)
    * *Intent:* /*********************/ /**** UNIFORM SET ****/ /*********************/
  * `RenderingDeviceDriverD3D12::texture_create` **(Many-Argument Workhorses)** (Impact: 124.4)
  * `RenderingDeviceDriverD3D12::_texture_create_shared_from_slice` **(Many-Argument Workhorses)** (Impact: 111.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 753 instances
* *State Mutation (weighted view):* 2617
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1096`, Structural Keywords (return/def/void/export) `structural_boundaries: 295`, Calls & Signatures With Arguments `args: 341`, Function Declarations `func_start: 190`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 1111`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 180`
* *Architecture:* Imports & Includes `import: 12`
* *Defense:* Locks & Synchronization `sync_locks: 17`, Immutability (const/readonly/final) `immutability_locks: 266`, Resource Cleanup (close/free/dispose) `cleanup: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.049
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 38):` pix3.h, engine.h, project_settings.h, os.h, d3d12_hooks.h, godot_d3d12ma.h, godot_nir.h, rendering_context_driver_d3d12.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `scene/resources/visual_shader.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.162)
- **Top Global Matches:** file_cluster_4: 9.162, file_cluster_15: 11.152, file_cluster_16: 12.312
- **Magnitude:** 5703.38 | **LOC:** 5665 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 22.2%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **10**; blast radius 0.061; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.8%), Complexity Load (formerly Cognitive Load) (95.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `VisualShader::_write_node` **(Many-Argument Workhorses)** (Impact: 1039.5)
  * `VisualShader::_update_shader` **(I/O & Config Routines)** (Impact: 173.4)
  * `VisualShaderNode::set_input_port_default_value` **(Many-Argument Workhorses)** (Impact: 166.8)
  * `VisualShaderNodeParameter::get_warning` **(Compute Cores)** (Impact: 96.5)
  * `VisualShader::_set` **(Compute Cores)** (Impact: 96.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 689 instances
* *State Mutation (weighted view):* 2205
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1192`, Structural Keywords (return/def/void/export) `structural_boundaries: 496`, Calls & Signatures With Arguments `args: 443`, Function Declarations `func_start: 322`
* *Risk/State:* State Mutation `state_mutation: 827`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 217`
* *Architecture:* Imports & Includes `import: 10`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 364`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.061
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 47):` engine.h, callable_mp.h, class_db.h, rb_map.h, variant_utility.h, visual_shader_nodes.h, visual_shader_particle_nodes.h, rendering_server.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `core/string/ustring.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.712)
- **Top Global Matches:** file_cluster_4: 7.712, file_cluster_6: 11.163, file_cluster_15: 13.255
- **Magnitude:** 5685.96 | **LOC:** 5832 | **CtrlFlow:** 32.0% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **908** in-repo importer(s); it depends on **15**; blast radius 9.306; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.1%), Debt Markers (formerly Tech Debt) (87.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 97.6285% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `String::sprintf` **(Many-Argument Workhorses)** (Impact: 315.5)
    * *Intent:* // sprintf is implemented in GDScript via: // "fish %s pie" % "frog" // "fish %s %d pie" % ["frog", ...
  * `_xml_unescape` **(Many-Argument Workhorses)** (Impact: 153.7)
  * `String::append_utf8` **(Many-Argument Workhorses)** (Impact: 138.3)
  * `built_in_strtod` **(Many-Argument Workhorses)** (Impact: 80.1)
  * `String::append_utf16` **(Many-Argument Workhorses)** (Impact: 74.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 839 instances
* *State Mutation (weighted view):* 2567
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1226`, Structural Keywords (return/def/void/export) `structural_boundaries: 566`, Calls & Signatures With Arguments `args: 311`, Function Declarations `func_start: 250`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 889`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 135`
* *Architecture:* Imports & Includes `import: 15`
* *Defense:* Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 560`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.306
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 28):` crypto_core.h, ip_address.h, color.h, math_funcs.h, object.h, os.h, print_string.h, string_name.h...
  * `Imported By (In-Degree: 908):` (Excluded from Brief to save tokens)

### `servers/rendering/renderer_rd/storage_rd/texture_storage.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.095)
- **Top Global Matches:** file_cluster_4: 6.095, file_cluster_15: 10.043, file_cluster_16: 11.343
- **Magnitude:** 5675.92 | **LOC:** 4956 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 45.5%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **8**; blast radius 0.074; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.6%), Complexity Load (formerly Cognitive Load) (91.8%), Guard Balance (formerly Safety Score) (86.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TextureStorage::_validate_texture_format` **(Many-Argument Workhorses)** (Impact: 311.8)
  * `TextureStorage::texture_create_from_native_handle` **(Many-Argument Workhorses)** (Impact: 288.9)
    * *Intent:* // Note: We make some big assumptions about format and usage. If developers need more control, // th...
  * `TextureStorage::_texture_format_from_rd` **(Many-Argument Workhorses)** (Impact: 208.5)
  * `TextureStorage::texture_drawable_blit_rect` **(Many-Argument Workhorses)** (Impact: 70.3)
    * *Intent:* // Output textures in p_textures must ALL BE THE SAME SIZE
  * `TextureStorage::canvas_texture_get_info` **(Many-Argument Workhorses)** (Impact: 60.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1057 instances
* *State Mutation (weighted view):* 3661
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 746`, Structural Keywords (return/def/void/export) `structural_boundaries: 198`, Calls & Signatures With Arguments `args: 272`, Function Declarations `func_start: 162`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 1547`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 161`
* *Architecture:* Imports & Includes `import: 8`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 87`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.074
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 50):` engine.h, copy_effects.h, framebuffer_cache_rd.h, renderer_scene_render_rd.h, material_storage.h, uniform_set_cache_rd.h, rendering_server_globals.h, texture_storage.h
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `editor/shader/visual_shader_editor_plugin.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.866)
- **Top Global Matches:** file_cluster_4: 7.866, file_cluster_6: 9.783, file_cluster_15: 14.18
- **Magnitude:** 5650.28 | **LOC:** 8538 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 17.6%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **53**; blast radius 0.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `VisualShaderGraphPlugin::add_node` **(Many-Argument Workhorses)** (Impact: 426.6)
  * `VisualShaderEditor::_add_node` **(Many-Argument Workhorses)** (Impact: 224.7)
  * `VisualShaderEditor::_update_options_menu` **(I/O & Config Routines)** (Impact: 87.2)
  * `VisualShaderEditor::_graph_gui_input` **(Compute Cores)** (Impact: 83.6)
  * `VisualShaderEditor::_dup_paste_nodes` **(Many-Argument Workhorses)** (Impact: 77.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 535 instances
* *State Mutation (weighted view):* 2336
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1285`, Structural Keywords (return/def/void/export) `structural_boundaries: 376`, Calls & Signatures With Arguments `args: 1524`, Function Declarations `func_start: 236`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 1266`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 19`, Unreferenced Definitions `unreferenced_by_name: 98`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 53`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 237`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 151):` project_settings.h, input.h, resource_loader.h, resource_saver.h, math_defs.h, callable_mp.h, class_db.h, keyboard.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `modules/gdscript/gdscript_editor.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.28)
- **Top Global Matches:** file_cluster_8: 8.28, file_cluster_6: 9.804, file_cluster_4: 17.886
- **Magnitude:** 5491.36 | **LOC:** 4649 | **CtrlFlow:** 37.1% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **19**; blast radius 0.051; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_list_call_arguments` **(Many-Argument Workhorses)** (Impact: 385.6)
  * `_guess_expression_type` **(Many-Argument Workhorses)** (Impact: 365.9)
  * `_find_identifiers_in_base` **(Many-Argument Workhorses)** (Impact: 267.8)
  * `_guess_identifier_type` **(Many-Argument Workhorses)** (Impact: 218.2)
  * `_lookup_symbol_from_base` **(Many-Argument Workhorses)** (Impact: 213.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 743 instances
* *State Mutation (weighted view):* 2330
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1280`, Structural Keywords (return/def/void/export) `structural_boundaries: 247`, Calls & Signatures With Arguments `args: 147`, Function Declarations `func_start: 72`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 844`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 19`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 340`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.051
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 68):` engine.h, project_settings.h, core_constants.h, file_access.h, resource_loader.h, expression.h, class_db.h, container_type_validate.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `servers/rendering/renderer_rd/forward_clustered/render_forward_clustered.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.765)
- **Top Global Matches:** file_cluster_6: 6.765, file_cluster_4: 9.091, file_cluster_15: 16.863
- **Magnitude:** 5380.92 | **LOC:** 5202 | **CtrlFlow:** 26.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 0.047; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.0%)
- **Documentation Coverage:** 92.1739% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RenderForwardClustered::_render_scene` **(Many-Argument Workhorses)** (Impact: 477.9)
  * `RenderForwardClustered::_setup_render_pass_uniform_set` **(Many-Argument Workhorses)** (Impact: 305.0)
  * `RenderForwardClustered::_fill_render_list` **(Many-Argument Workhorses)** (Impact: 299.8)
  * `RenderForwardClustered::_render_list_template` **(Many-Argument Workhorses)** (Impact: 256.1)
    * *Intent:* /// RENDERING ///
  * `RenderForwardClustered::_pre_opaque_render` **(Many-Argument Workhorses)** (Impact: 132.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 676 instances
* *State Mutation (weighted view):* 2472
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 870`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 351`, Function Declarations `func_start: 106`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 1120`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 93`
* *Architecture:* Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 135`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.047
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 80):` project_settings.h, render_forward_clustered.h, fog.h, framebuffer_cache_rd.h, light_storage.h, mesh_storage.h, particles_storage.h, texture_storage.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `editor/editor_undo_redo_manager.h` (CPP) | Magnitude: 30.9 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 83), Pointers & Addressing (pointers: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Calls & Signatures With Arguments (args: 28)
- `platform/macos/editor/embedded_game_view_plugin.mm` (OBJECTIVE-C) | Magnitude: 42.44 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 75), Pointers & Addressing (pointers: 39), Function Declarations (func_start: 18), Variable Declarations (core_var_decl: 16)
- `core/object/method_info.h` (CPP) | Magnitude: 61.74 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 70), Variable Declarations (core_var_decl: 25), Immutability (const/readonly/final) (immutability_locks: 19), State Mutation (state_mutation: 18)
- `modules/mono/glue/GodotSharp/GodotSharp/Core/NativeInterop/VariantUtils.cs` (CSHARP) | Magnitude: 441.94 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 528), Structural Keywords (return/def/void/export) (structural_boundaries: 126), Public / Exported Surface (api: 124), Calls & Signatures With Arguments (args: 123)
- `modules/mono/editor/Godot.NET.Sdk/Godot.SourceGenerators.Tests/TestData/Sources/Methods.cs` (CSHARP) | Magnitude: 0.01 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 5), Private Scope (private/static/_name) (encapsulation: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `modules/mono/editor/GodotTools/GodotTools.IdeMessaging.CLI/ForwarderMessageHandler.cs` (CSHARP) | Magnitude: 54.44 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Async & Concurrency (concurrency: 27), Calls & Signatures With Arguments (args: 8)
- `platform/web/js/libs/library_godot_input.js` (JAVASCRIPT) | Magnitude: 535.42 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 593), Variable Declarations (core_var_decl: 117), snake_case Names (design_snake_case: 111), State Mutation (state_mutation: 94)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/signal_watcher.h` (CPP) | Magnitude: 2.64 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 21), Tab Indentation (indent_tabs: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 12)
- `scene/resources/camera_texture.cpp` (CPP) | Magnitude: 49.28 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 69), Pointers & Addressing (pointers: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Function Declarations (func_start: 15)
- `editor/audio/editor_audio_buses.h` (CPP) | Magnitude: 28.72 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 154), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Pointers & Addressing (pointers: 65), Calls & Signatures With Arguments (args: 47)
- `modules/openxr/extensions/openxr_valve_analog_threshold_extension.cpp` (CPP) | Magnitude: 65.38 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 71), Pointers & Addressing (pointers: 29), Calls & Signatures With Arguments (args: 19), State Mutation (state_mutation: 19)
- `modules/gdscript/gdscript.h` (CPP) | Magnitude: 168.42 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 420), Structural Keywords (return/def/void/export) (structural_boundaries: 261), Pointers & Addressing (pointers: 238), Immutability (const/readonly/final) (immutability_locks: 209)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `platform/android/java/lib/build.gradle` (GROOVY) | Magnitude: 41.66 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 133), Variable Declarations (core_var_decl: 28), camelCase Names (design_camel_case: 23), State Mutation (state_mutation: 20)
- `modules/webrtc/webrtc_data_channel_js.cpp` (CPP) | Magnitude: 77.94 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Pointers & Addressing (pointers: 39), Function Declarations (func_start: 25)
- `modules/multiplayer/multiplayer_debugger.h` (CPP) | Magnitude: 7.72 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Calls & Signatures With Arguments (args: 20), Pointers & Addressing (pointers: 16)
- `drivers/apple_embedded/godot_view_controller.mm` (OBJECTIVE-C) | Magnitude: 198.0 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 187), Branches & Conditionals (branch: 52), Explicit Casts & Conversions (explicit_casts: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 33)
- `drivers/xaudio2/audio_driver_xaudio2.cpp` (CPP) | Magnitude: 103.04 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 94), Pointers & Addressing (pointers: 55), State Mutation (state_mutation: 37), Variable Declarations (core_var_decl: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `modules/mono/editor/Godot.NET.Sdk/Godot.SourceGenerators.Tests/ScriptMethodsGeneratorTests.cs` (CSHARP) | Magnitude: 12.24 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Async & Concurrency (concurrency: 6), Public / Exported Surface (api: 3)
- `platform/android/java/editor/src/main/java/com/android/apksig/util/RunnablesProvider.java` (JAVA) | Magnitude: 2.18 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Class / Struct Declarations (class_start: 1)
- `modules/mono/editor/GodotTools/GodotTools.IdeMessaging/ILogger.cs` (CSHARP) | Magnitude: 14.04 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Public / Exported Surface (api: 6), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 5)
- `modules/mono/glue/GodotSharp/GodotSharp/Core/MathfEx.cs` (CSHARP) | Magnitude: 44.42 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Documentation Blocks (doc: 92), Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Public / Exported Surface (api: 17)
- `tests/core/io/test_ip.cpp` (CPP) | Magnitude: 6.46 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 6), Test Assertions (test: 3), Variable Declarations (core_var_decl: 3), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `modules/mono/editor/editor_internal_calls.h` (CPP) | Magnitude: 12.6 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), Imports & Includes (import: 1)
- `modules/mono/glue/runtime_interop.h` (CPP) | Magnitude: 12.6 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), Imports & Includes (import: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `editor/scene/2d/line_2d_editor_plugin.cpp` (CPP) | Magnitude: 12.22 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 11), Tab Indentation (indent_tabs: 10), Function Declarations (func_start: 7), Immutability (const/readonly/final) (immutability_locks: 7)
- `modules/godot_physics_3d/godot_collision_object_3d.h` (CPP) | Magnitude: 86.92 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 109), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Immutability (const/readonly/final) (immutability_locks: 33), Public / Exported Surface (api: 31)
- `scene/resources/physics_material.cpp` (CPP) | Magnitude: 12.98 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 20), Calls & Signatures With Arguments (args: 18), Pointers & Addressing (pointers: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `servers/physics_3d/physics_server_3d_dummy.h` (CPP) | Magnitude: 675.74 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 505), Tab Indentation (indent_tabs: 266), Public / Exported Surface (api: 254), Function Declarations (func_start: 252)
- `scene/gui/option_button.h` (CPP) | Magnitude: 15.64 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 87), Immutability (const/readonly/final) (immutability_locks: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Calls & Signatures With Arguments (args: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `modules/mono/editor/Godot.NET.Sdk/Godot.SourceGenerators.Tests/TestData/GeneratedSources/ScriptBoilerplate_ScriptSerialization.generated.cs` (CSHARP) | Magnitude: 0.01 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Branches & Conditionals (branch: 2), Calls & Signatures With Arguments (args: 2)
- `modules/mono/glue/GodotSharp/GodotSharp/Core/GodotUnhandledExceptionEvent.cs` (CSHARP) | Magnitude: 9.58 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 3), Calls & Signatures With Arguments (args: 2)
- `modules/mono/editor/GodotTools/GodotTools/Ides/GodotIdeManager.cs` (CSHARP) | Magnitude: 169.4 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 185), Branches & Conditionals (branch: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Calls & Signatures With Arguments (args: 21)
- `modules/mono/editor/Godot.NET.Sdk/Godot.SourceGenerators.Tests/TestData/GeneratedSources/ExportDiagnostics_GD0111_ScriptProperties.generated.cs` (CSHARP) | Magnitude: 0.06 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Documentation Blocks (doc: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 19), State Mutation (state_mutation: 13)
- `platform/android/java/editor/src/main/java/com/android/apksig/internal/util/ByteBufferUtils.java` (JAVA) | Magnitude: 5.0 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `modules/svg/register_types.cpp` (CPP) | Magnitude: 10.42 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 4), Preprocessor Directives & Macros (macros: 4)
- `servers/physics_2d/physics_server_2d_dummy.h` (CPP) | Magnitude: 515.06 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 387), Tab Indentation (indent_tabs: 207), Public / Exported Surface (api: 195), Function Declarations (func_start: 193)
- `platform/linuxbsd/x11/key_mapping_x11.h` (CPP) | Magnitude: 8.72 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 10), Function Declarations (func_start: 5)
- `core/string/alt_codes.h` (CPP) | Magnitude: 15.74 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Global State (globals: 2), Immutability (const/readonly/final) (immutability_locks: 2)
- `servers/rendering/renderer_rd/effects/sort_effects.h` (CPP) | Magnitude: 16.52 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Class / Struct Declarations (class_start: 2), Private Scope (private/static/_name) (encapsulation: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `servers/xr/xr_controller_tracker.h` (CPP) | Magnitude: 3.32 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 5), Imports & Includes (import: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1)
- `core/extension/gdextension_special_compat_hashes.cpp` (CPP) | Magnitude: 206.54 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 911), State Mutation (state_mutation: 149), Preprocessor Directives & Macros (macros: 47), Pointers & Addressing (pointers: 14)
- `.github/workflows/runner.yml` (YAML) | Magnitude: 16.88 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Short-Circuit Boolean Operators (short_circuit: 8), Class / Struct Declarations (class_start: 8), Documentation Blocks (doc: 8)
- `tests/core/math/test_geometry_2d.cpp` (CPP) | Magnitude: 318.6 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 685), Calls & Signatures With Arguments (args: 336), Test Assertions (test: 217), State Mutation (state_mutation: 165)
- `tests/scene/test_height_map_shape_3d.cpp` (CPP) | Magnitude: 25.38 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 47), Pointers & Addressing (pointers: 26), Test Assertions (test: 22), Variable Declarations (core_var_decl: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `modules/gdscript/gdscript_cache.cpp` (CPP) | Magnitude: 404.54 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 314), Pointers & Addressing (pointers: 136), State Mutation (state_mutation: 74), Branches & Conditionals (branch: 69)
- `editor/import/audio_stream_import_settings.cpp` (CPP) | Magnitude: 342.8 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 520), Pointers & Addressing (pointers: 340), Calls & Signatures With Arguments (args: 140), Variable Declarations (core_var_decl: 125)
- `scene/2d/skeleton_2d.cpp` (CPP) | Magnitude: 649.86 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 546), Branches & Conditionals (branch: 146), Pointers & Addressing (pointers: 135), State Mutation (state_mutation: 123)
- `modules/openxr/editor/openxr_interaction_profile_editor.cpp` (CPP) | Magnitude: 160.48 | Delta: **0.134** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 239), Pointers & Addressing (pointers: 175), Calls & Signatures With Arguments (args: 85), Branches & Conditionals (branch: 43)
- `glsl_builders.py` (PYTHON) | Magnitude: 358.26 | Delta: **0.151** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 177), State Mutation (state_mutation: 94), Branches & Conditionals (branch: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 30)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `platform/android/java/editor/src/main/java/com/android/apksig/internal/asn1/Asn1BerParser.java` (JAVA) | Magnitude: 402.54 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 521), Structural Keywords (return/def/void/export) (structural_boundaries: 159), Branches & Conditionals (branch: 98), Variable Declarations (core_var_decl: 78)
- `drivers/apple_embedded/rendering_context_driver_vulkan_apple_embedded.h` (OBJECTIVE-C) | Magnitude: 15.34 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 7), Immutability (const/readonly/final) (immutability_locks: 4), Preprocessor Directives & Macros (macros: 3), Function Declarations (func_start: 2)
- `platform/macos/rendering_context_driver_vulkan_macos.h` (OBJECTIVE-C) | Magnitude: 15.34 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 7), Immutability (const/readonly/final) (immutability_locks: 4), Preprocessor Directives & Macros (macros: 3), Function Declarations (func_start: 2)
- `modules/mono/editor/Godot.NET.Sdk/Godot.SourceGenerators.Sample/Generic1T.cs` (CSHARP) | Magnitude: 15.16 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Class / Struct Declarations (class_start: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)
- `modules/mono/editor/Godot.NET.Sdk/Godot.SourceGenerators.Sample/Generic2T.cs` (CSHARP) | Magnitude: 15.16 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Class / Struct Declarations (class_start: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `modules/theora/editor/movie_writer_ogv.cpp` (CPP) | Magnitude: 306.48 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 275), Pointers & Addressing (pointers: 110), State Mutation (state_mutation: 76), Branches & Conditionals (branch: 60)
- `modules/navigation_2d/2d/nav_map_builder_2d.cpp` (CPP) | Magnitude: 306.2 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 267), Pointers & Addressing (pointers: 106), State Mutation (state_mutation: 97), Variable Declarations (core_var_decl: 48)
- `modules/navigation_3d/3d/nav_map_builder_3d.cpp` (CPP) | Magnitude: 307.32 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 269), Pointers & Addressing (pointers: 106), State Mutation (state_mutation: 98), Variable Declarations (core_var_decl: 49)
- `editor/project_manager/project_dialog.cpp` (CPP) | Magnitude: 643.7 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 881), Pointers & Addressing (pointers: 373), Calls & Signatures With Arguments (args: 217), Branches & Conditionals (branch: 206)
- `scene/main/shader_globals_override.cpp` (CPP) | Magnitude: 343.68 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 214), Branches & Conditionals (branch: 88), State Mutation (state_mutation: 63), Pointers & Addressing (pointers: 47)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tests/test_tools.h` (CPP) | Magnitude: 13.12 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 17), Pointers & Addressing (pointers: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Function Declarations (func_start: 4)
- `drivers/windows/thread_windows.cpp` (CPP) | Magnitude: 10.2 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 8), Variable Declarations (core_var_decl: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 4)
- `core/io/stream_peer_gzip.h` (CPP) | Magnitude: 16.54 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Pointers & Addressing (pointers: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 9)
- `modules/webrtc/webrtc_peer_connection_js.cpp` (CPP) | Magnitude: 61.26 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 53), Pointers & Addressing (pointers: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Function Declarations (func_start: 20)
- `platform/macos/embedded_debugger.h` (CPP) | Magnitude: 17.56 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 17), Pointers & Addressing (pointers: 16), Calls & Signatures With Arguments (args: 11), Immutability (const/readonly/final) (immutability_locks: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `core/crypto/hashing_context.cpp` (CPP) | Magnitude: 0.88 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 80), Branches & Conditionals (branch: 31), Pointers & Addressing (pointers: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 12)
- `modules/gdscript/language_server/scene_cache.cpp` (CPP) | Magnitude: 108.56 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 104), Branches & Conditionals (branch: 27), Pointers & Addressing (pointers: 22), State Mutation (state_mutation: 16)
- `modules/objectdb_profiler/editor/data_viewers/summary_view.cpp` (CPP) | Magnitude: 169.7 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 174), Pointers & Addressing (pointers: 108), Calls & Signatures With Arguments (args: 51), State Mutation (state_mutation: 31)
- `platform/android/java/lib/src/main/java/org/godotengine/godot/utils/CommandLineFileParser.kt` (KOTLIN) | Magnitude: 23.6 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Bitwise Operations (bitwise_ops: 10), Variable Declarations (core_var_decl: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `editor/editor_node.cpp` -> Churn: **100.0%** | Cog Load: 74.8158% | Debt: 86.6895%
- `editor/scene/3d/node_3d_editor_plugin.cpp` -> Churn: **96.53%** | Cog Load: 90.1991% | Debt: 59.815%
- `editor/inspector/editor_properties.cpp` -> Churn: **86.52%** | Cog Load: 80.7352% | Debt: 99.5354%
- `editor/inspector/editor_inspector.cpp` -> Churn: **86.17%** | Cog Load: 94.9487% | Debt: 87.4165%
- `editor/docks/editor_dock_manager.cpp` -> Churn: **85.62%** | Cog Load: 48.4449% | Debt: 88.6508%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `core/variant/variant_parser.cpp` -> **StarryWorm** (100.0% isolated ownership) | Magnitude: 3581.22
- `servers/rendering/renderer_canvas_cull.cpp` -> **Rémi Verschelde** (100.0% isolated ownership) | Magnitude: 2734.1
- `core/io/marshalls.cpp` -> **Mikael Hermansson** (100.0% isolated ownership) | Magnitude: 2715.52
- `editor/scene/2d/tiles/tile_data_editors.cpp` -> **Rémi Verschelde** (100.0% isolated ownership) | Magnitude: 2527.48
- `core/math/convex_hull.cpp` -> **Rémi Verschelde** (100.0% isolated ownership) | Magnitude: 2417.48

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `core/typedefs.h` -> **Severity: 7924.1** (Blast Radius: 79.241 * Doc Risk: 100.0%)
- `core/os/mutex.cpp` -> **Severity: 3544.0** (Blast Radius: 35.44 * Doc Risk: 100.0%)
- `core/os/mutex.h` -> **Severity: 3303.0** (Blast Radius: 33.03 * Doc Risk: 100.0%)
- `core/error/error_macros.cpp` -> **Severity: 2717.7** (Blast Radius: 27.177 * Doc Risk: 100.0%)
- `core/error/error_macros.h` -> **Severity: 1721.9** (Blast Radius: 17.219 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 423 literal sites + 49 sites through wrappers = 472
- **`memory_alloc`:** 397 literal sites + 1807 sites through wrappers = 2204
- **`panics_and_aborts`:** 1038 literal sites + 4 sites through wrappers = 1042

- `memnew` (macro, memory_alloc, primitive): 1055 call sites in 181 files -- `core/os/memory.h`
- `SEND_GUI_MOUSE_MOTION_EVENT` (macro, memory_alloc, via instantiate): 243 call sites in 9 files -- `tests/display_server_mock.h`
- `memnew_placement` (macro, memory_alloc, primitive): 213 call sites in 17 files -- `core/os/memory.h`
- `SEND_GUI_MOUSE_BUTTON_EVENT` (macro, memory_alloc, via _CREATE_GUI_MOUSE_EVENT): 128 call sites in 7 files -- `tests/display_server_mock.h`
- `SEND_GUI_MOUSE_BUTTON_RELEASED_EVENT` (macro, memory_alloc, via _CREATE_GUI_MOUSE_EVENT): 96 call sites in 7 files -- `tests/display_server_mock.h`
- `print_error` (function, debug_prints, primitive): 35 call sites in 1 files -- `doc/tools/make_rst.py`
- `make_empty_stylebox` (function, memory_alloc, via memnew): 16 call sites in 1 files -- `scene/theme/default_theme.cpp`
- `SEND_GUI_DOUBLE_CLICK` (macro, memory_alloc, via _CREATE_GUI_MOUSE_EVENT): 14 call sites in 2 files -- `tests/display_server_mock.h`
- `print_warning` (function, debug_prints, primitive): 14 call sites in 1 files -- `doc/tools/make_rst.py`
- `memnew_allocator` (macro, memory_alloc, primitive): 11 call sites in 4 files -- `core/os/memory.h`
- `GLTF_REGISTER_DOCUMENT_EXTENSION` (macro, memory_alloc, via instantiate): 4 call sites in 1 files -- `modules/gltf/register_types.cpp`
- `ThrowArgCountMismatch` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `modules/mono/glue/GodotSharp/GodotSharp/Core/Callable.generics.cs`
*(+25 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 349813 call pairs -- scoped 60.5%, unique 0.4%, ambiguous 15.3%, external 23.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| cpp | 326778 | 62.8% | 0.0% | 15.3% | 21.9% |
| java | 6307 | 37.8% | 1.4% | 10.4% | 50.3% |
| csharp | 5011 | 42.6% | 2.4% | 24.3% | 30.6% |
| objective-c | 4898 | 14.8% | 20.4% | 24.0% | 40.8% |
| python | 3134 | 14.0% | 0.0% | 1.4% | 84.6% |
| kotlin | 1874 | 32.9% | 0.5% | 9.6% | 57.0% |
| javascript | 1385 | 12.1% | 0.0% | 3.8% | 84.0% |
| c | 286 | 11.9% | 15.7% | 41.3% | 31.1% |
| groovy | 91 | 3.3% | 0.0% | 4.4% | 92.3% |
| shell | 48 | 8.3% | 0.0% | 0.0% | 91.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2436 source files by call graph, 1841 headers by include count, 2639 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `core/error/error_macros.cpp` | 1283 | 13048 | 19361 |
| `core/string/ustring.cpp` | 861 (+47 possible) | 4211 | 9087 |
| `scene/main/node.cpp` | 275 (+274 possible) | 1227 | 2183 |
| `scene/gui/control.cpp` | 248 (+43 possible) | 1078 | 1376 |
| `core/object/object.cpp` | 217 (+234 possible) | 695 | 1171 |

| Header | Files that include it |
|---|---|
| `core/object/class_db.h` | 780 |
| `core/object/callable_mp.h` | 449 |
| `core/config/project_settings.h` | 303 |
| `core/os/os.h` | 276 |
| `core/config/engine.h` | 247 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| openssl | 1205 | 15397 | 44 |
| android.util | 35 | 40 | 0 |
| android.content | 31 | 71 | 0 |
| SCons | 15 | 42 | 0 |
| android.app | 14 | 21 | 0 |
| androidx.annotation | 13 | 19 | 0 |
| android.text | 12 | 16 | 0 |
| android.view | 12 | 38 | 0 |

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
