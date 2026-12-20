# ARCHITECTURAL_BRIEF: kivy
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/kivy/kivy.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 665 analyzed artifact(s), 86566 LOC.
- **Load-bearing artifact:** `kivy/app.py` -- 158 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `doc/autobuild.py` -- pulls in 45 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `kivy/uix/textinput.py` at magnitude 3894.32 (structural weight, not risk).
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
| Total Artifacts | 1207 |
| Analyzed Artifacts (Scanned) | 665 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 542 |
| Total LOC | 86566 |
| Volatility Index | 0.005 |
| % Scanned of codebase = | 55.1% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3595 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1688 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 11.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.0999 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 41 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 570 | 81680 | 85.7% |
| XML | 18 | 6 | 2.7% |
| PLAINTEXT | 16 | 0 | 2.4% |
| YAML | 15 | 1092 | 2.3% |
| MARKDOWN | 12 | 0 | 1.8% |
| JSON | 11 | 842 | 1.7% |
| CPP | 11 | 1331 | 1.7% |
| OBJECTIVE-C | 5 | 818 | 0.8% |
| SHELL | 4 | 519 | 0.6% |
| MAKEFILE | 2 | 249 | 0.3% |
| GLSL | 1 | 29 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 665 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Parameter Forwarders Files 30%, Large Core Modules (3) 18%, Data / Markup / Trivial 18%, Encapsulated Accessors Files 7%, Declarative / Non-Code 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 633 | 95.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 29 | 4.4% |
| Static: Minified & Vendor Opaque Mass | 3 | 0.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 542*

**Composition by Extension & Reason:**
- `.png`: 252x Excluded (Explicitly Denied Extension: '.png')
- `.kv`: 90x Excluded (Unsupported Extension: '.kv')
- `.rst`: 47x Excluded (Unsupported Extension: '.rst')
- `.jpg`: 44x Excluded (Explicitly Denied Extension: '.jpg')
- `.wav`: 18x Excluded (Explicitly Denied Extension: '.wav')
- `.gif`: 15x Excluded (Explicitly Denied Extension: '.gif')
- `.c`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.h`: 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.zip`: 7x Excluded (Explicitly Denied Extension: '.zip')
- `no_extension`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.ttf`: 6x Excluded (Explicitly Denied Extension: '.ttf')
- `.spec`: 5x Excluded (Unsupported Extension: '.spec')
- `.sh`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.js`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 94.2 | 29.0 | 29.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 96.0 | 53.8 | 59.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 15.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 17.6 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 18.8 | 8.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 4.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 42.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 84.7 | 0.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.3 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 6.1 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 68.2 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1300 | 219 | 5 | `kivy/core/camera/camera_avfoundation_implem.mm` |
| cleanup | 1026 | 226 | 3 | `kivy/graphics/cgl_backend/cgl_debug.pyx` |
| guards | 4471 | 329 | 21 | `kivy/uix/textinput.py` |
| danger | 1731 | 273 | 7 | `kivy/properties.pyx` |
| concurrency | 511 | 90 | 1 | `kivy/tools/pep8checker/pep8.py` |
| connectivity | 6326 | 525 | 25 | `kivy/graphics/opengl.pyx` |
| io | 441 | 113 | 2 | `tools/build_macos_dependencies.sh` |
| crypto | 2 | 2 | 0 | `kivy/loader.py` |
| ipc | 62 | 16 | 0 | `kivy/tests/pyinstaller/test_pyinstaller.py` |
| time | 64 | 29 | 0 | `kivy/tests/async_common.py` |
| serialization | 24 | 14 | 0 | `kivy/tests/test_graphics_svg.py` |
| regex | 106 | 21 | 0 | `kivy/tools/pep8checker/pep8.py` |
| events | 583 | 89 | 2 | `kivy/properties.pyx` |
| tests | 2483 | 92 | 5 | `kivy/tests/test_properties.py` |
| docs | 3597 | 403 | 17 | `kivy/graphics/opengl.pyx` |
| debt | 992 | 197 | 4 | `setup.py` |
| mutation | 41867 | 537 | 171 | `kivy/uix/textinput.py` |
| dead_code | 1924 | 308 | 7 | `kivy/lib/sdl3.pxi` |
| credential | 96 | 6 | 0 | `examples/gestures/my_gestures.py` |
| threat | 46 | 15 | 0 | `kivy/tests/test_imageloader.py` |
| ml_ai | 10 | 6 | 0 | `kivy/core/camera/camera_opencv.py` |
| ui | 122 | 31 | 0 | `kivy/tests/test_graphics.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tools/build_macos_dependencies.sh` (Hits: 21)
- `kivy/tests/test_provider_registry.py` (Hits: 19)
- `tools/build_ios_dependencies.sh` (Hits: 17)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **app.py** (`kivy/app.py`) — 158 inbound connections
2. **builder.py** (`kivy/lang/builder.py`) — 113 inbound connections
3. **logger.py** (`kivy/logger.py`) — 108 inbound connections
4. **widget.py** (`kivy/uix/widget.py`) — 108 inbound connections
5. **clock.py** (`kivy/clock.py`) — 104 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **autobuild.py** (`doc/autobuild.py`) — 45 outbound dependencies
2. **__init__.py** (`kivy/core/window/__init__.py`) — 31 outbound dependencies
3. **textinput.py** (`kivy/uix/textinput.py`) — 29 outbound dependencies
4. **common.py** (`kivy/tests/common.py`) — 28 outbound dependencies
5. **settings.py** (`kivy/uix/settings.py`) — 25 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `layout_text` **(Many-Argument Workhorses)** (@ `kivy/core/text/text_layout.pyx`) -> Impact: **304.2** | LOC: 324
- `shorten_post` **(Many-Argument Workhorses)** (@ `kivy/core/text/markup.py`) -> Impact: **219.7** | LOC: 376
  * *Intent:* ''' Shortens the text to a single line according to the label options. This function operates on a text that has already been laid out because for mar...
- `continued_indentation` **(Many-Argument Workhorses)** (@ `kivy/tools/pep8checker/pep8.py`) -> Impact: **213.5** | LOC: 197
- `layout_text_unrestricted` **(Many-Argument Workhorses)** (@ `kivy/core/text/text_layout.pyx`) -> Impact: **184.7** | LOC: 103
- `_thread_run` **(Many-Argument Workhorses)** (@ `kivy/input/providers/hidinput.py`) -> Impact: **178.4** | LOC: 346
- `dispatch_visit` **(Many-Argument Workhorses)** (@ `kivy/uix/rst.py`) -> Impact: **157.2** | LOC: 372
- `layout_hint_with_bounds` **(Many-Argument Workhorses)** (@ `kivy/uix/layout.py`) -> Impact: **149.4** | LOC: 216
- `_pre_render` **(Stateful Encapsulated Methods)** (@ `kivy/core/text/markup.py`) -> Impact: **145.5** | LOC: 307
  * *Intent:* # split markup, words, and lines # result: list of word with position and width/height # during the first pass, we don't care about h/valign self._cac...
- `log_cgl_funcs` **(I/O & Config Routines)** (@ `kivy/graphics/cgl.pyx`) -> Impact: **142.9** | LOC: 259
- `upload_uniform` **(Many-Argument Workhorses)** (@ `kivy/graphics/shader.pyx`) -> Impact: **141.8** | LOC: 237
  * *Intent:* '''Pass a uniform variable to the shader. '''

*Function archetypes referenced above:*
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `kivy/uix` | 50 | 21930.02 | 37.28% | 18.88% |
| `kivy/graphics` | 47 | 12561.36 | 27.42% | 41.48% |
| `kivy` | 34 | 11114.84 | 37.55% | 7.55% |
| `kivy/tests` | 83 | 10722.2 | 18.42% | 0.0% |
| `kivy/core/text` | 9 | 4731.04 | 57.3% | 32.04% |
| `kivy/core/window` | 8 | 3730.12 | 43.99% | 64.55% |
| `kivy/input/providers` | 13 | 3497.3 | 68.15% | 11.33% |
| `kivy/modules` | 13 | 2555.54 | 40.36% | 8.75% |
| `kivy/uix/behaviors` | 11 | 2111.46 | 38.06% | 2.87% |
| `kivy/lang` | 3 | 1882.82 | 44.78% | 9.28% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/workflows/test_ubuntu_python.yml` -> **100.0%** Exposure
- `kivy/core/spelling/spelling_osxappkit.py` -> **100.0%** Exposure
- `kivy/core/window/window_info.pxd` -> **100.0%** Exposure
- `kivy/core/window/window_info.pyx` -> **100.0%** Exposure
- `kivy/graphics/context_instructions.pxd` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `doc/autobuild.py` -> **100.0%** Exposure
- `doc/sources/conf.py` -> **100.0%** Exposure
- `doc/sources/sphinxext/preprocess.py` -> **100.0%** Exposure
- `examples/settings/main.py` -> **100.0%** Exposure
- `kivy/__init__.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `kivy/lib/sdl3.pxi` -> **277** Orphaned Functions | **14** Duplicates
- `kivy/tests/test_properties.py` -> **40** Orphaned Functions | **27** Duplicates
- `kivy/tests/test_provider_registry.py` -> **45** Orphaned Functions | **0** Duplicates
- `kivy/tests/test_utils.py` -> **43** Orphaned Functions | **0** Duplicates
- `kivy/tests/test_vector.py` -> **42** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `11` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3091` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `kivy/uix/textinput.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.88)
- **Top Global Matches:** file_cluster_4: 5.88, file_cluster_16: 9.047, file_cluster_12: 9.234
- **Magnitude:** 3894.32 | **LOC:** 4018 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **29**; blast radius 0.885; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.5%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (53.1%)
- **Documentation Coverage:** 72.4138% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_cursor_movement` **(Many-Argument Workhorses)** (Impact: 106.5)
    * *Intent:* '''Move the cursor relative to its current position. Action can be one of : - cursor_left: move the ...
  * `keyboard_on_key_down` **(Stateful Encapsulated Methods)** (Impact: 64.9)
  * `_draw_line` **(Many-Argument Workhorses)** (Impact: 63.0)
  * `_key_down` **(Stateful Encapsulated Methods)** (Impact: 55.4)
  * `_show_cut_copy_paste` **(Many-Argument Workhorses)** (Impact: 54.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 645 instances
* *State Mutation (weighted view):* 2250
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 444`, Structural Keywords (return/def/void/export) `structural_boundaries: 354`, Calls & Signatures With Arguments `args: 147`, Function Declarations `func_start: 138`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 960`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 70`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 92`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.885
  * `Betweenness (structural):` 0.004286 | `Closeness (structural):` 0.118556
  * `Imports (Out-Degree: 23):` itertools, kivy.animation, kivy.app, kivy.base, kivy.cache, kivy.clock, kivy.config, kivy.core.clipboard...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `kivy/uix/scrollview.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.599)
- **Top Global Matches:** file_cluster_4: 5.599, file_cluster_6: 8.274, file_cluster_16: 12.258
- **Magnitude:** 2354.78 | **LOC:** 3544 | **CtrlFlow:** 31.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **16**; blast radius 0.833; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (59.7%)
- **Documentation Coverage:** 89.6552% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_scroll_initialize` **(Stateful Encapsulated Methods)** (Impact: 56.3)
    * *Intent:* # This is the first phase of the scroll gesture, call from on_touch_down # it is used to determine i...
  * `on_touch_down` **(Many-Argument Workhorses)** (Impact: 48.1)
    * *Intent:* # -------------------------------------------------- # - in_bar_x: bool - Touch started on horizonta...
  * `_change_touch_mode` **(Stateful Encapsulated Methods)** (Impact: 48.1)
    * *Intent:* # SCROLL TIMEOUT HANDLER - GESTURE DETECTION TIMEOUT # =============================================...
  * `on_touch_move` **(Many-Argument Workhorses)** (Impact: 46.5)
    * *Intent:* # SCROLLVIEW TOUCH HANDLING WITH ARBITRARY DEPTH HIERARCHY # =======================================...
  * `_check_nested_delegation` **(Many-Argument Workhorses)** (Impact: 44.8)
    * *Intent:* # Check if this ScrollView should delegate to its parent in hierarchy. # # Uses the hierarchy to fin...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 338 instances
* *State Mutation (weighted view):* 1133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 324`, Structural Keywords (return/def/void/export) `structural_boundaries: 321`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 457`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 35`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.833
  * `Betweenness (structural):` 0.004106 | `Closeness (structural):` 0.119536
  * `Imports (Out-Degree: 15):` enum, functools, kivy.animation, kivy.app, kivy.clock, kivy.config, kivy.effects.dampedscroll, kivy.factory...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `kivy/graphics/vertex_instructions_line.pxi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.491)
- **Top Global Matches:** file_cluster_4: 5.491, file_cluster_16: 9.086, file_cluster_15: 9.785
- **Magnitude:** 1836.04 | **LOC:** 1785 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.412; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.0%)
- **Documentation Coverage:** 96.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_extended` **(Many-Argument Workhorses)** (Impact: 92.1)
  * `build_smooth` **(I/O & Config Routines)** (Impact: 56.9)
    * *Intent:* # FIXME: Some artifacts can be observed, depending on the line width, # overdraw_width and radius. T...
  * `build_legacy` **(I/O & Config Routines)** (Impact: 34.4)
  * `prebuild_rounded_rectangle` **(Stateful Encapsulated Methods)** (Impact: 32.5)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 27.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 359 instances
* *State Mutation (weighted view):* 1317
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 181`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 599`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 21`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.412
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` itertools, kivy.cache
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `kivy/graphics/vertex_instructions.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.002)
- **Top Global Matches:** file_cluster_12: 7.002, file_cluster_16: 7.571, file_cluster_15: 8.029
- **Magnitude:** 1732.68 | **LOC:** 2301 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 0.456; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.8%), Guard Balance (formerly Safety Score) (83.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 70.0565% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_triangle_strip` **(Many-Argument Workhorses)** (Impact: 31.6)
  * `build` **(I/O & Config Routines)** (Impact: 30.0)
  * `build` **(I/O & Config Routines)** (Impact: 27.8)
  * `build` **(I/O & Config Routines)** (Impact: 23.0)
  * `build` **(I/O & Config Routines)** (Impact: 22.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 262 instances
* *State Mutation (weighted view):* 1067
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 149`, Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 119`, Function Declarations `func_start: 119`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 543`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 29`
* *Architecture:* Public / Exported Surface `api: 60`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 52`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.456
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.001506
  * `Imports (Out-Degree: 6):` kivy.logger, kivy.utils, os
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `kivy/graphics/svg.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.95)
- **Top Global Matches:** file_cluster_4: 5.95, file_cluster_15: 9.099, file_cluster_12: 9.111
- **Magnitude:** 1652.9 | **LOC:** 1279 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 0.529; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.4%), Complexity Load (formerly Cognitive Load) (81.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 82.6087% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_element` **(Many-Argument Workhorses)** (Impact: 67.7)
  * `parse_path` **(Many-Argument Workhorses)** (Impact: 60.8)
    * *Intent:* # In the SVG specs, initial movetos are absolute, even if # specified as 'm'. This is the default be...
  * `parse_color` **(Type Conversions)** (Impact: 39.0)
  * `arc_to` **(Many-Argument Workhorses)** (Impact: 29.1)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 26.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 325 instances
* *State Mutation (weighted view):* 1116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 182`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 466`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 21`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 5e-05 | `Closeness (structural):` 0.001506
  * `Imports (Out-Degree: 7):` array, gzip, kivy.core.window, kivy.logger, kivy.properties, kivy.utils, math, re...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `kivy/core/text/markup.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.62)
- **Top Global Matches:** file_cluster_6: 6.62, file_cluster_4: 11.825, file_cluster_8: 14.564
- **Magnitude:** 1394.06 | **LOC:** 961 | **CtrlFlow:** 29.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 1.31; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.6%)
- **Documentation Coverage:** 35.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `shorten_post` **(Many-Argument Workhorses)** (Impact: 219.7)
    * *Intent:* ''' Shortens the text to a single line according to the label options. This function operates on a t...
  * `_pre_render` **(Stateful Encapsulated Methods)** (Impact: 145.5)
    * *Intent:* # split markup, words, and lines # result: list of word with position and width/height # during the ...
  * `render_lines` **(Many-Argument Workhorses)** (Impact: 58.7)
  * `n_restricted` **(Many-Argument Workhorses)** (Impact: 22.1)
    * *Intent:* ''' Similar to the function `n`, except it only returns the first occurrence and it's not an iterato...
  * `p_restricted` **(Compute Cores)** (Impact: 21.6)
    * *Intent:* ''' Similar to `n_restricted`, except it returns the first occurrence starting from the right, like ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 256 instances
* *State Mutation (weighted view):* 837
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 171`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 325`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.31
  * `Betweenness (structural):` 0.000893 | `Closeness (structural):` 0.130673
  * `Imports (Out-Degree: 3):` copy, functools, kivy.core.text, kivy.core.text.text_layout, kivy.logger, kivy.parser, kivy.properties, re
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `kivy/core/window/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.289)
- **Top Global Matches:** file_cluster_12: 7.289, file_cluster_16: 7.313, file_cluster_15: 7.737
- **Magnitude:** 1379.54 | **LOC:** 2600 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **57** in-repo importer(s); it depends on **31**; blast radius 6.346; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.7%), Connectivity (formerly Api Exposure) (60.8%)
- **Documentation Coverage:** 44.3478% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update_childsize` **(Compute Cores)** (Impact: 54.6)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 46.0)
  * `request_keyboard` **(Many-Argument Workhorses)** (Impact: 35.5)
  * `on_keyboard` **(Many-Argument Workhorses)** (Impact: 22.6)
  * `on_motion` **(Many-Argument Workhorses)** (Impact: 21.9)
    * *Intent:* '''Event called when a motion event is received. :Parameters: `etype`: str One of "begin", "update" ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 177 instances
* *State Mutation (weighted view):* 641
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 152`, Structural Keywords (return/def/void/export) `structural_boundaries: 320`, Calls & Signatures With Arguments `args: 144`, Function Declarations `func_start: 138`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 287`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 92`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 110`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.346
  * `Betweenness (structural):` 0.021883 | `Closeness (structural):` 0.241568
  * `Imports (Out-Degree: 24):` android, collections, ios, kivy.animation, kivy.base, kivy.cache, kivy.clock, kivy.config...
  * `Imported By (In-Degree: 57):` (Excluded from Brief to save tokens)

### `kivy/properties.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.179)
- **Top Global Matches:** file_cluster_12: 7.179, file_cluster_15: 7.682, file_cluster_16: 8.91
- **Magnitude:** 1379.24 | **LOC:** 2249 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 0.448; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (81.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.1%)
- **Documentation Coverage:** 81.1828% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convert` **(Many-Argument Workhorses)** (Impact: 59.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 35.8)
  * `set` **(Many-Argument Workhorses)** (Impact: 30.3)
    * *Intent:* # Takes the a python object of the type used by this property # (see :attr:`val_type`), and saves it...
  * `convert` **(Many-Argument Workhorses)** (Impact: 23.9)
  * `check` **(Many-Argument Workhorses)** (Impact: 23.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 142 instances
* *State Mutation (weighted view):* 528
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 188`, Structural Keywords (return/def/void/export) `structural_boundaries: 227`, Calls & Signatures With Arguments `args: 139`, Function Declarations `func_start: 139`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 244`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 38`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 37`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.448
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.001506
  * `Imports (Out-Degree: 5):` functools, kivy._metrics, kivy.clock, kivy.config, kivy.logger, kivy.utils, kivy.weakmethod, weakref
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `kivy/multistroke.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.368)
- **Top Global Matches:** file_cluster_12: 7.368, file_cluster_4: 8.463, file_cluster_7: 10.105
- **Magnitude:** 1283.76 | **LOC:** 1475 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 0.611; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.6%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (52.9%)
- **Documentation Coverage:** 55.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `filter` **(Many-Argument Workhorses)** (Impact: 67.1)
    * *Intent:* ''':meth:`filter` returns a subset of objects in :attr:`self.db`, according to given criteria. This ...
  * `recognize` **(Many-Argument Workhorses)** (Impact: 54.7)
    * *Intent:* '''Search for gestures matching `strokes`. Returns a :class:`ProgressTracker` instance. This method ...
  * `_recognize_tick` **(Stateful Encapsulated Methods)** (Impact: 23.5)
    * *Intent:* # This callback is scheduled once per frame until completed
  * `match_candidate` **(Many-Argument Workhorses)** (Impact: 21.3)
    * *Intent:* '''Match a given candidate against this MultistrokeGesture object. Will test against all templates a...
  * `_add_result` **(Stateful Encapsulated Methods)** (Impact: 20.8)
    * *Intent:* # Add a result; used internally by the recognize() function if tpl <= len(res): n = gesture.template...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 227 instances
* *State Mutation (weighted view):* 735
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 125`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 281`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 50`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 28`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.611
  * `Betweenness (structural):` 2e-05 | `Closeness (structural):` 0.004518
  * `Imports (Out-Degree: 4):` base64, collections, io, kivy.clock, kivy.event, kivy.properties, kivy.vector, math...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.053)
- **Top Global Matches:** file_cluster_4: 7.053, file_cluster_6: 10.316, file_cluster_12: 11.56
- **Magnitude:** 1173.22 | **LOC:** 1527 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **24**; blast radius 0.412; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Guard Balance (formerly Safety Score) (84.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 45.122% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `determine_sdl3` **(I/O & Config Routines)** (Impact: 24.6)
  * `determine_gl_flags` **(I/O & Config Routines)** (Impact: 23.3)
  * `get_extensions_from_sources` **(Compute Cores)** (Impact: 15.3)
  * `pkgconfig` **(Compute Cores)** (Impact: 13.7)
  * `build_extensions` **(Compute Cores)** (Impact: 13.7)
    * *Intent:* # build files config_h_fn = ('include', 'config.h') config_pxi_fn = ('include', 'config.pxi') config...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 280 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 936
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 188`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 376`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 22`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.412
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` Cython, collections, copy, kivy, kivy.tools.packaging.cython_cfg, kivy.tools.packaging.factory, kivy.tools.packaging.osx.build, kivy.tools.packaging.win32.build...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `kivy/core/window/_window_sdl3.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.194)
- **Top Global Matches:** file_cluster_4: 6.194, file_cluster_15: 7.633, file_cluster_16: 7.793
- **Magnitude:** 1110.08 | **LOC:** 1150 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.412; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.3%)
- **Documentation Coverage:** 98.1982% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setup_window` **(Many-Argument Workhorses)** (Impact: 127.3)
  * `poll` **(Compute Cores)** (Impact: 86.5)
  * `custom_titlebar_handler_callback` **(Compute Cores)** (Impact: 42.1)
  * `show_keyboard` **(Many-Argument Workhorses)** (Impact: 37.1)
  * `set_system_cursor` **(Compute Cores)** (Impact: 25.9)
    * *Intent:* # prevent the compiler to not be happy because of # an uninitialized value (return False in Cython i...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 152 instances
* *State Mutation (weighted view):* 496
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 189`, Structural Keywords (return/def/void/export) `structural_boundaries: 220`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 192`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.412
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` android, ctypes, kivy, kivy.app, kivy.config, kivy.logger, os
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `kivy/uix/rst.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 4.969)
- **Top Global Matches:** file_cluster_4: 4.969, file_cluster_12: 9.344, file_cluster_15: 9.512
- **Magnitude:** 1093.4 | **LOC:** 1489 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **21**; blast radius 0.763; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.1%)
- **Documentation Coverage:** 84.3137% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dispatch_visit` **(Many-Argument Workhorses)** (Impact: 157.2)
  * `dispatch_departure` **(Many-Argument Workhorses)** (Impact: 76.5)
  * `brute_refs` **(Compute Cores)** (Impact: 23.1)
    * *Intent:* # get foot/cit refs manually because the output from # docutils' parser doesn't contain any of these...
  * `get_refs` **(Compute Cores)** (Impact: 22.6)
    * *Intent:* # get foot/cit refs manually because the output from # docutils' parser doesn't contain any of these...
  * `goto` **(Many-Argument Workhorses)** (Impact: 13.3)
    * *Intent:* '''Scroll to the reference. If it's not found, nothing will be done. For this text:: .. _myref: This...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 188 instances
* *State Mutation (weighted view):* 653
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 139`, Structural Keywords (return/def/void/export) `structural_boundaries: 150`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 33`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 277`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 54`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 18`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.763
  * `Betweenness (structural):` 0.000272 | `Closeness (structural):` 0.003012
  * `Imports (Out-Degree: 16):` docutils, docutils.parsers, docutils.parsers.rst, docutils.parsers.rst.roles, kivy.animation, kivy.base, kivy.clock, kivy.lang...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `kivy/core/text/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.403)
- **Top Global Matches:** file_cluster_4: 7.403, file_cluster_12: 9.452, file_cluster_16: 11.113
- **Magnitude:** 1081.74 | **LOC:** 1241 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **16**; blast radius 2.822; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (54.8%)
- **Documentation Coverage:** 40.5405% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 93.2)
  * `shorten` **(Many-Argument Workhorses)** (Impact: 78.2)
    * *Intent:* ''' Shortens the text to fit into a single line by the width specified by :attr:`text_size` [0]. If ...
  * `render_lines` **(Many-Argument Workhorses)** (Impact: 62.1)
  * `render` **(Stateful Encapsulated Methods)** (Impact: 42.7)
    * *Intent:* '''Return a tuple (width, height) to create the image with the user constraints. (width, height) inc...
  * `resolve_font_name` **(Compute Cores)** (Impact: 20.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 188 instances
* *State Mutation (weighted view):* 599
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 223`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 33`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.822
  * `Betweenness (structural):` 0.001407 | `Closeness (structural):` 0.135811
  * `Imports (Out-Degree: 7):` ast, copy, functools, kivy, kivy.config, kivy.core, kivy.core.text.text_layout, kivy.core.text.text_pango...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `kivy/core/text/text_layout.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.56)
- **Top Global Matches:** file_cluster_8: 7.56, file_cluster_6: 9.347, file_cluster_4: 17.754
- **Magnitude:** 992.74 | **LOC:** 594 | **CtrlFlow:** 51.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (94.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.0%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `layout_text` **(Many-Argument Workhorses)** (Impact: 304.2)
  * `layout_text_unrestricted` **(Many-Argument Workhorses)** (Impact: 184.7)
  * `add_line` **(Many-Argument Workhorses)** (Impact: 26.9)
  * `final_strip` **(Compute Cores)** (Impact: 8.7)
    * *Intent:* ''' Ensures that the line does not end with trailing spaces. Given the line, it'll start from the la...
  * `__cinit__` **(Many-Argument Workhorses)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 145 instances
* *State Mutation (weighted view):* 443
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 153`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 3`
* *Defense:* Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.412
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `kivy/_event.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.248)
- **Top Global Matches:** file_cluster_4: 7.248, file_cluster_12: 7.302, file_cluster_15: 9.001
- **Magnitude:** 990.74 | **LOC:** 1343 | **CtrlFlow:** 32.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **54** in-repo importer(s); it depends on **5**; blast radius 9.859; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.6%), Complexity Load (formerly Cognitive Load) (48.2%)
- **Documentation Coverage:** 41.9355% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_dispatch` **(Many-Argument Workhorses)** (Impact: 114.8)
  * `dispatch` **(Many-Argument Workhorses)** (Impact: 65.6)
  * `__cinit__` **(Stateful Encapsulated Methods)** (Impact: 33.2)
  * `create_property` **(Many-Argument Workhorses)** (Impact: 32.8)
    * *Intent:* '''Create a new property at runtime. .. versionadded:: 1.0.9 .. versionchanged:: 1.8.0 `value` param...
  * `bind` **(Many-Argument Workhorses)** (Impact: 28.0)
    * *Intent:* '''Bind the observer to the event. If this observer has already been bound, we don't add it again. '...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 107 instances
* *State Mutation (weighted view):* 352
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 170`, Structural Keywords (return/def/void/export) `structural_boundaries: 129`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 138`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 38`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.859
  * `Betweenness (structural):` 0.001007 | `Closeness (structural):` 0.275156
  * `Imports (Out-Degree: 2):` collections, functools, kivy.utils, kivy.weakmethod, kivy.weakproxy
  * `Imported By (In-Degree: 54):` (Excluded from Brief to save tokens)

### `kivy/modules/console.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.691)
- **Top Global Matches:** file_cluster_12: 6.691, file_cluster_4: 8.114, file_cluster_15: 8.345
- **Magnitude:** 975.2 | **LOC:** 1054 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **24**; blast radius 0.421; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.9%), Complexity Load (formerly Cognitive Load) (67.1%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `show_property` **(Many-Argument Workhorses)** (Impact: 89.2)
    * *Intent:* # normal call: (tree node, focus, ) # nested call: (widget, prop value, prop key, index in dict/list...
  * `keyboard_shortcut` **(Many-Argument Workhorses)** (Impact: 46.9)
  * `on_widget` **(Many-Argument Workhorses)** (Impact: 17.4)
  * `highlight_at` **(Defensive Guards)** (Impact: 16.9)
    * *Intent:* """Select a widget from a x/y window coordinate. This is mostly used internally when Select mode is ...
  * `_update_widget_tree_node` **(Stateful Encapsulated Methods)** (Impact: 14.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 136 instances
* *State Mutation (weighted view):* 455
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 116`, Structural Keywords (return/def/void/export) `structural_boundaries: 178`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 183`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 75`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.421
  * `Betweenness (structural):` 4.5e-05 | `Closeness (structural):` 0.001506
  * `Imports (Out-Degree: 18):` functools, itertools, kivy, kivy.clock, kivy.graphics, kivy.graphics.context_instructions, kivy.graphics.texture, kivy.graphics.transformation...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `kivy/lang/builder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.504)
- **Top Global Matches:** file_cluster_4: 8.504, file_cluster_12: 11.443, file_cluster_6: 11.965
- **Magnitude:** 954.92 | **LOC:** 1024 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **113** in-repo importer(s); it depends on **17**; blast radius 17.559; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (59.5%)
- **Documentation Coverage:** 53.4483% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_apply_rule` **(Many-Argument Workhorses)** (Impact: 119.9)
  * `create_handler` **(Many-Argument Workhorses)** (Impact: 51.6)
  * `update_intermediates` **(Many-Argument Workhorses)** (Impact: 43.5)
    * *Intent:* ''' Function that is called when an intermediate property is updated and `rebind` of that property i...
  * `load_string` **(Many-Argument Workhorses)** (Impact: 28.1)
    * *Intent:* '''Insert a string into the Language Builder and return the root widget (if defined) of the kv strin...
  * `match_rule` **(Compute Cores)** (Impact: 24.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 142 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 463
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 144`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 179`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 24`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 16`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 17.559
  * `Betweenness (structural):` 0.008892 | `Closeness (structural):` 0.266308
  * `Imports (Out-Degree: 8):` atexit, copy, functools, html, kivy, kivy._event, kivy.cache, kivy.context...
  * `Imported By (In-Degree: 113):` (Excluded from Brief to save tokens)

### `kivy/graphics/texture.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.001)
- **Top Global Matches:** file_cluster_16: 7.001, file_cluster_15: 7.416, file_cluster_12: 8.068
- **Magnitude:** 939.42 | **LOC:** 1401 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.412; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.9%), Complexity Load (formerly Cognitive Load) (45.2%)
- **Documentation Coverage:** 41.4141% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `blit_buffer` **(Many-Argument Workhorses)** (Impact: 126.8)
  * `_texture_create` **(Many-Argument Workhorses)** (Impact: 47.8)
  * `reload` **(Stateful Encapsulated Methods)** (Impact: 23.8)
  * `texture_create_from_data` **(Compute Cores)** (Impact: 21.0)
    * *Intent:* '''Create a texture from an ImageData class. '''
  * `texture_create` **(Many-Argument Workhorses)** (Impact: 17.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 123 instances
* *State Mutation (weighted view):* 439
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 193`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 42`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.412
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` kivy.core.image, kivy.graphics, kivy.graphics.fbo, kivy.loader, kivy.utils, kivy.weakmethod, os
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `kivy/core/image/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.042)
- **Top Global Matches:** file_cluster_12: 7.042, file_cluster_4: 8.373, file_cluster_16: 8.643
- **Magnitude:** 938.12 | **LOC:** 1306 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **31** in-repo importer(s); it depends on **17**; blast radius 6.698; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (45.6%)
- **Documentation Coverage:** 28.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `save` **(Many-Argument Workhorses)** (Impact: 42.3)
    * *Intent:* '''Save image texture to file. The filename should have the '.png' extension because the texture dat...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 36.9)
    * *Intent:* # this event should be fired on animation of sequenced img's self.register_event_type('on_texture') ...
  * `_load_single` **(Many-Argument Workhorses)** (Impact: 31.5)
  * `_set_filename` **(Stateful Encapsulated Methods)** (Impact: 24.9)
  * `read_pixel` **(Many-Argument Workhorses)** (Impact: 22.4)
    * *Intent:* '''For a given local x/y position, return the pixel color at that position. .. warning:: This functi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 153 instances
* *State Mutation (weighted view):* 504
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 108`, Structural Keywords (return/def/void/export) `structural_boundaries: 163`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 198`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 49`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 56`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.698
  * `Betweenness (structural):` 0.005389 | `Closeness (structural):` 0.218117
  * `Imports (Out-Degree: 9):` base64, filetype, io, kivy.atlas, kivy.cache, kivy.clock, kivy.core, kivy.event...
  * `Imported By (In-Degree: 31):` (Excluded from Brief to save tokens)

### `kivy/lang/parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.783)
- **Top Global Matches:** file_cluster_4: 6.783, file_cluster_6: 10.707, file_cluster_12: 10.981
- **Magnitude:** 913.3 | **LOC:** 828 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **17**; blast radius 7.328; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.9%)
- **Documentation Coverage:** 86.4407% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_level` **(Many-Argument Workhorses)** (Impact: 113.0)
    * *Intent:* '''Parse the current level (level * spaces) indentation. '''
  * `get_names_from_expression` **(Defensive Guards)** (Impact: 41.6)
    * *Intent:* """ Look for all the symbols used in an ast node. """
  * `execute_directives` **(Defensive Guards)** (Impact: 36.8)
  * `precompile` **(Compute Cores)** (Impact: 23.8)
  * `_build_rule` **(Stateful Encapsulated Methods)** (Impact: 19.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 148 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 506
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 147`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 210`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.328
  * `Betweenness (structural):` 0.012577 | `Closeness (structural):` 0.184694
  * `Imports (Out-Degree: 8):` ast, collections, functools, importlib, kivy, kivy.app, kivy.cache, kivy.lang.builder...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `kivy/graphics/opengl.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.766)
- **Top Global Matches:** file_cluster_15: 4.766, file_cluster_11: 6.568, file_cluster_12: 7.21
- **Magnitude:** 877.6 | **LOC:** 1557 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.412; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (93.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.5%)
- **Documentation Coverage:** 4.9296% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `glReadPixels` **(Many-Argument Workhorses)** (Impact: 12.2)
  * `glVertexAttribPointer` **(Defensive Guards)** (Impact: 11.2)
    * *Intent:* '''See: `glVertexAttribPointer() on Kronos website <http://www.khronos.org/opengles/sdk/docs/man/xht...
  * `glDrawElements` **(Defensive Guards)** (Impact: 9.5)
    * *Intent:* '''See: `glDrawElements() on Kronos website <http://www.khronos.org/opengles/sdk/docs/man/xhtml/glDr...
  * `glGetFramebufferAttachmentParameteriv` **(Compute Cores)** (Impact: 6.7)
    * *Intent:* '''See: `glGetFramebufferAttachmentParameteriv() on Kronos website <http://www.khronos.org/opengles/...
  * `glGetBufferParameteriv` **(Compute Cores)** (Impact: 5.8)
    * *Intent:* '''See: `glGetBufferParameteriv() on Kronos website <http://www.khronos.org/opengles/sdk/docs/man/xh...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 365
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 201`, Calls & Signatures With Arguments `args: 143`, Function Declarations `func_start: 143`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 321`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 141`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 143`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.412
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` kivy.logger
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `kivy/clock.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.676)
- **Top Global Matches:** file_cluster_12: 6.676, file_cluster_16: 7.28, file_cluster_15: 8.149
- **Magnitude:** 868.82 | **LOC:** 1344 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **104** in-repo importer(s); it depends on **15**; blast radius 19.034; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 58.4158% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `async_idle` **(Stateful Encapsulated Methods)** (Impact: 19.2)
  * `idle` **(Stateful Encapsulated Methods)** (Impact: 16.0)
  * `_check_ready` **(Stateful Encapsulated Methods)** (Impact: 12.9)
  * `triggered` **(Many-Argument Workhorses)** (Impact: 11.1)
    * *Intent:* """Decorator that schedules the execution of a function after a specified timeout using :meth:`CyClo...
  * `on_schedule` **(Type Conversions)** (Impact: 11.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 20 instances
* *Amplified Cascading Flux:* 124 instances
* *Async & Concurrency (weighted view):* 124
* *State Mutation (weighted view):* 448
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 154`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 200`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 49`, Async & Concurrency `concurrency: 24`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 27`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 19.034
  * `Betweenness (structural):` 0.018577 | `Closeness (structural):` 0.287124
  * `Imports (Out-Degree: 5):` asyncio, ctypes, ctypes.util, functools, kivy._clock, kivy.base, kivy.config, kivy.context...
  * `Imported By (In-Degree: 104):` (Excluded from Brief to save tokens)

### `kivy/input/providers/hidinput.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.145)
- **Top Global Matches:** file_cluster_6: 8.145, file_cluster_8: 9.131, file_cluster_4: 16.292
- **Magnitude:** 867.22 | **LOC:** 779 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 0.459; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.2%), Complexity Load (formerly Cognitive Load) (71.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_thread_run` **(Many-Argument Workhorses)** (Impact: 178.4)
  * `process_as_mouse_or_keyboard` **(Many-Argument Workhorses)** (Impact: 98.6)
  * `process_as_multitouch` **(Many-Argument Workhorses)** (Impact: 41.3)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 23.0)
  * `process` **(Defensive Guards)** (Impact: 21.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 107 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 407
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 193`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.459
  * `Betweenness (structural):` 0.000202 | `Closeness (structural):` 0.116527
  * `Imports (Out-Degree: 6):` collections, fcntl, kivy.core.window, kivy.input.factory, kivy.input.motionevent, kivy.input.provider, kivy.input.shape, kivy.logger...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `kivy/core/window/window_sdl3.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.32)
- **Top Global Matches:** file_cluster_4: 6.32, file_cluster_16: 8.859, file_cluster_15: 9.527
- **Magnitude:** 830.54 | **LOC:** 884 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.412; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.5%), Complexity Load (formerly Cognitive Load) (90.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 98.6842% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mainloop` **(Stateful Encapsulated Methods)** (Impact: 101.9)
    * *Intent:* # for android/iOS, we don't want to have any event nor executing our # main loop while the pause is ...
  * `create_window` **(Stateful Encapsulated Methods)** (Impact: 38.8)
  * `_update_modifiers` **(Stateful Encapsulated Methods)** (Impact: 35.8)
  * `_event_filter` **(Stateful Encapsulated Methods)** (Impact: 26.2)
  * `do_pause` **(Compute Cores)** (Impact: 15.7)
    * *Intent:* # should go to app pause mode (desktop style) from kivy.app import App from kivy.base import stopTou...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 109 instances
* *State Mutation (weighted view):* 417
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 147`, Structural Keywords (return/def/void/export) `structural_boundaries: 139`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 199`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 30`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.412
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` android, collections, kivy, kivy.app, kivy.base, kivy.clock, kivy.config, kivy.core...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `kivy/uix/filechooser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.15)
- **Top Global Matches:** file_cluster_12: 6.15, file_cluster_15: 6.532, file_cluster_16: 6.559
- **Magnitude:** 795.28 | **LOC:** 1114 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **21**; blast radius 0.776; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.5%), Debt Markers (formerly Tech Debt) (54.8%)
- **Documentation Coverage:** 84.2105% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_generate_file_entries` **(Many-Argument Workhorses)** (Impact: 30.5)
    * *Intent:* # Generator that will create all the files entries. # the generator is used via _update_files() and ...
  * `entry_touched` **(Compute Cores)** (Impact: 29.4)
    * *Intent:* '''(internal) This method must be called by the template when an entry is touched by the user. '''
  * `_apply_filters` **(Stateful Encapsulated Methods)** (Impact: 21.4)
  * `entry_released` **(Compute Cores)** (Impact: 20.9)
    * *Intent:* '''(internal) This method must be called by the template when an entry is touched by the user. .. ve...
  * `_create_files_entries` **(Stateful Encapsulated Methods)** (Impact: 18.0)
    * *Intent:* # create maximum entries during 50ms max, or 10 minimum (slow system) # (on a "fast system" (core i7...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 101 instances
* *State Mutation (weighted view):* 355
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 153`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 60`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 41`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.776
  * `Betweenness (structural):` 0.00139 | `Closeness (structural):` 0.117413
  * `Imports (Out-Degree: 12):` collections.abc, fnmatch, kivy.app, kivy.clock, kivy.core.text, kivy.factory, kivy.lang, kivy.logger...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `kivy/graphics/cgl_backend/cgl_glew.pyx` (PYTHON) | Magnitude: 64.6 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), State Mutation (state_mutation: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Branches & Conditionals (branch: 7)
- `kivy/tools/pep8checker/pep8kivy.py` (PYTHON) | Magnitude: 0.06 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Branches & Conditionals (branch: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 19), State Mutation (state_mutation: 17)
- `kivy/graphics/cgl_backend/cgl_sdl3.pyx` (PYTHON) | Magnitude: 135.92 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 135), State Mutation (state_mutation: 129), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 2)
- `kivy/tests/test_resources.py` (PYTHON) | Magnitude: 34.84 | Delta: **0.151** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 35), State Mutation (state_mutation: 18), Variable Declarations (core_var_decl: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `kivy/graphics/tesselator.pyx` (PYTHON) | Magnitude: 129.7 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 104), State Mutation (state_mutation: 32), Variable Declarations (core_var_decl: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 22)
- `kivy/core/window/__init__.py` (PYTHON) | Magnitude: 1379.54 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 971), Structural Keywords (return/def/void/export) (structural_boundaries: 320), State Mutation (state_mutation: 287), Variable Declarations (core_var_decl: 208)
- `examples/canvas/mesh.py` (PYTHON) | Magnitude: 47.94 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 21), State Mutation (state_mutation: 14), Variable Declarations (core_var_decl: 10)
- `kivy/input/postproc/dejitter.py` (PYTHON) | Magnitude: 57.18 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 13), State Mutation (state_mutation: 13), Branches & Conditionals (branch: 9)
- `kivy/input/providers/androidjoystick.py` (PYTHON) | Magnitude: 109.16 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), State Mutation (state_mutation: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Variable Declarations (core_var_decl: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `kivy/core/audio_output/audio_avplayer.py` (PYTHON) | Magnitude: 67.72 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 26), State Mutation (state_mutation: 15), Calls & Signatures With Arguments (args: 11)
- `kivy/tests/test_clock.py` (PYTHON) | Magnitude: 137.8 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 180), Structural Keywords (return/def/void/export) (structural_boundaries: 103), Defensive Checks (assert/try/guards) (safety: 42), Public / Exported Surface (api: 37)
- `kivy/core/clipboard/clipboard_xsel.py` (PYTHON) | Magnitude: 21.12 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 8), State Mutation (state_mutation: 5), Processes, IPC & RPC (ipc_rpc_bridges: 5)
- `kivy/lib/vidcore_lite/bcm.pyx` (PYTHON) | Magnitude: 72.26 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 38), State Mutation (state_mutation: 18), Calls & Signatures With Arguments (args: 16)
- `kivy/tests/test_image.py` (PYTHON) | Magnitude: 36.1 | Delta: **0.145** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Test Assertions (test: 14), Variable Declarations (core_var_decl: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `kivy/uix/treeview.py` (PYTHON) | Magnitude: 356.74 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 218), State Mutation (state_mutation: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Branches & Conditionals (branch: 53)
- `kivy/modules/joycursor.py` (PYTHON) | Magnitude: 253.52 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 170), State Mutation (state_mutation: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 32)
- `kivy/tests/fixtures.py` (PYTHON) | Magnitude: 229.34 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 168), Structural Keywords (return/def/void/export) (structural_boundaries: 78), State Mutation (state_mutation: 52), Imports & Includes (import: 35)
- `kivy/lib/mtdev.py` (PYTHON) | Magnitude: 167.86 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 100), State Mutation (state_mutation: 75), Variable Declarations (core_var_decl: 65), UPPER_CASE Names (design_upper_case: 52)
- `kivy/tests/test_uix_relativelayout.py` (PYTHON) | Magnitude: 10.0 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Test Assertions (test: 6), Imports & Includes (import: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `kivy/core/video/video_android.py` (PYTHON) | Magnitude: 171.92 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 145), State Mutation (state_mutation: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Private Scope (private/static/_name) (encapsulation: 39)
- `kivy/core/text/text_pango.py` (PYTHON) | Magnitude: 58.82 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 20), State Mutation (state_mutation: 17), Variable Declarations (core_var_decl: 14)
- `kivy/uix/behaviors/button.py` (PYTHON) | Magnitude: 91.8 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 77), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Documentation Blocks (doc: 17), Branches & Conditionals (branch: 13)
- `kivy/support.py` (PYTHON) | Magnitude: 138.82 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 126), Structural Keywords (return/def/void/export) (structural_boundaries: 66), State Mutation (state_mutation: 25), Imports & Includes (import: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `kivy/uix/behaviors/__init__.py` (PYTHON) | Magnitude: 17.28 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 20), Imports & Includes (import: 10), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `kivy/_event.pyx` (PYTHON) | Magnitude: 990.74 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 562), Branches & Conditionals (branch: 170), State Mutation (state_mutation: 138), Structural Keywords (return/def/void/export) (structural_boundaries: 129)
- `kivy/tests/common.py` (PYTHON) | Magnitude: 429.8 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 362), Structural Keywords (return/def/void/export) (structural_boundaries: 140), State Mutation (state_mutation: 90), Variable Declarations (core_var_decl: 85)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `kivy/tools/benchmark.py` (PYTHON) | Magnitude: 0.22 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 167), Structural Keywords (return/def/void/export) (structural_boundaries: 59), State Mutation (state_mutation: 54), Variable Declarations (core_var_decl: 35)
- `kivy/input/providers/__init__.py` (PYTHON) | Magnitude: 35.06 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Imports & Includes (import: 15), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 10)
- `kivy/core/audio_output/__init__.py` (PYTHON) | Magnitude: 116.94 | Delta: **0.136** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 91), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Variable Declarations (core_var_decl: 29), snake_case Names (design_snake_case: 29)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `kivy/input/postproc/doubletap.py` (PYTHON) | Magnitude: 105.48 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), State Mutation (state_mutation: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Branches & Conditionals (branch: 18)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `kivy/core/window/window_sdl3.py` -> Churn: **68.26%** | Cog Load: 90.3416% | Debt: 99.4786%
- `kivy/__init__.py` -> Churn: **63.96%** | Cog Load: 59.859% | Debt: 9.9859%
- `kivy/modules/console.py` -> Churn: **53.07%** | Cog Load: 67.0827% | Debt: 30.5906%
- `.github/workflows/manylinux_wheels.yml` -> Churn: **51.88%** | Cog Load: 14.0804% | Debt: 99.9729%
- `.github/workflows/osx_wheels_app.yml` -> Churn: **51.88%** | Cog Load: 9.3463% | Debt: 98.7417%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `kivy/uix/scrollview.py` -> **Elliot Garbus** (100.0% isolated ownership) | Magnitude: 2354.78
- `kivy/core/text/markup.py` -> **Elliot Garbus** (100.0% isolated ownership) | Magnitude: 1394.06
- `kivy/uix/rst.py` -> **haosenwang1018** (100.0% isolated ownership) | Magnitude: 1093.4
- `kivy/core/text/__init__.py` -> **Elliot Garbus** (100.0% isolated ownership) | Magnitude: 1081.74
- `kivy/core/image/__init__.py` -> **Elliot Garbus** (100.0% isolated ownership) | Magnitude: 938.12

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `kivy/base.py` -> **Severity: 4.114** (Bridge: 0.0411 * Flux: 100.0%)
- `kivy/app.py` -> **Severity: 3.602** (Bridge: 0.036 * Flux: 100.0%)
- `kivy/core/window/__init__.py` -> **Severity: 2.188** (Bridge: 0.0219 * Flux: 100.0%)
- `kivy/uix/settings.py` -> **Severity: 2.093** (Bridge: 0.0209 * Flux: 100.0%)
- `kivy/clock.py` -> **Severity: 1.858** (Bridge: 0.0186 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `kivy/logger.py` -> **Severity: 27.876** (Embedded: 0.3691 * Error Risk: 75.5335%)
- `kivy/clock.py` -> **Severity: 24.337** (Embedded: 0.2871 * Error Risk: 84.7614%)
- `kivy/__init__.py` -> **Severity: 24.073** (Embedded: 0.3064 * Error Risk: 78.5644%)
- `kivy/utils.py` -> **Severity: 22.525** (Embedded: 0.3401 * Error Risk: 66.2392%)
- `kivy/lang/builder.py` -> **Severity: 22.108** (Embedded: 0.2663 * Error Risk: 83.0165%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `kivy/logger.py` -> **Severity: 12858.828** (Blast Radius: 154.306 * Doc Risk: 83.3333%)
- `kivy/utils.py` -> **Severity: 3670.14** (Blast Radius: 94.651 * Doc Risk: 38.7755%)
- `kivy/config.py` -> **Severity: 1368.593** (Blast Radius: 72.34 * Doc Risk: 18.9189%)
- `kivy/clock.py` -> **Severity: 1111.886** (Blast Radius: 19.034 * Doc Risk: 58.4158%)
- `kivy/context.py` -> **Severity: 994.622** (Blast Radius: 11.676 * Doc Risk: 85.1852%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 495 literal sites + 2 sites through wrappers = 497
- **`memory_alloc`:** 40 literal sites + 1 sites through wrappers = 41
- **`panics_and_aborts`:** 621 literal sites + 33 sites through wrappers = 654

- `raise_egl_error` (function, panics_and_aborts, primitive): 21 call sites in 1 files -- `kivy/lib/vidcore_lite/egl.pyx`
- `_color_fmt_to_gl` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `kivy/graphics/texture.pyx`
- `_buffer_fmt_to_gl` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `kivy/graphics/texture.pyx`
- `_buffer_type_to_gl_size` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `kivy/graphics/texture.pyx`
- `_stencil_op_to_gl` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `kivy/graphics/stencil_instructions.pyx`
- `run_wrapper` (function, debug_prints, primitive): 2 call sites in 1 files -- `examples/async/asyncio_advanced.py`
- `KivyImageIOProviderSupportedExtensionList` (function, memory_alloc, primitive): 1 call sites in 1 files -- `kivy/core/image/img_imageio_implem.mm`
- `_str_to_gl_texture_min_filter` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `kivy/graphics/texture.pyx`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 21860 call pairs -- scoped 36.4%, unique 0.0%, ambiguous 22.5%, external 41.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 21572 | 36.7% | 0.0% | 22.8% | 40.6% |
| objective-c | 184 | 13.6% | 1.6% | 0.0% | 84.8% |
| shell | 61 | 27.9% | 0.0% | 0.0% | 72.1% |
| cpp | 43 | 2.3% | 0.0% | 0.0% | 97.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 520 source files by call graph, 12 headers by include count, 133 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `kivy/logger.py` | 111 (+5 possible) | 232 | 470 |
| `kivy/lang/builder.py` | 110 | 120 | 135 |
| `kivy/base.py` | 68 (+15 possible) | 71 | 136 |
| `kivy/core/text/text_layout.pyx` | 63 | 138 | 124 |
| `kivy/config.py` | 51 (+36 possible) | 64 | 45 |

| Header | Files that include it |
|---|---|
| `kivy/include/gl2platform.h` | 2 |
| `kivy/include/common_subset.h` | 1 |
| `kivy/include/khrplatform.h` | 1 |
| `kivy/tools/gles_compat/gl2.h` | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 33 | 33 | 0 |
| jnius | 8 | 8 | 0 |
| PIL | 7 | 7 | 0 |
| certifi | 4 | 4 | 0 |
| pygments | 4 | 10 | 0 |
| requests | 4 | 4 | 0 |
| trio | 4 | 4 | 0 |
| ffpyplayer | 3 | 9 | 0 |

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
