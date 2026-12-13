# ARCHITECTURAL_BRIEF: flutter
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/flutter/flutter` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 12236 analyzed artifact(s), 2103543 LOC.
- **Load-bearing artifact:** `packages/flutter/lib/material.dart` -- 1858 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/flutter/lib/material.dart` -- pulls in 182 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `packages/flutter_localizations/lib/src/l10n/generated_material_localizations.dart` at magnitude 17880.74 (structural weight, not risk).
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
| Total Artifacts | 15526 |
| Analyzed Artifacts (Scanned) | 12236 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 3290 |
| Total LOC | 2103543 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 78.8% |
| Dominant Lang | DART |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6869 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1764 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 14.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 6.4667 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 470 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| DART | 5641 | 1504732 | 46.1% |
| CPP | 2926 | 370949 | 23.9% |
| JSON | 578 | 47703 | 4.7% |
| OBJECTIVE-C | 546 | 69197 | 4.5% |
| XML | 444 | 61 | 3.6% |
| MARKDOWN | 394 | 0 | 3.2% |
| JAVA | 308 | 54685 | 2.5% |
| YAML | 268 | 9245 | 2.2% |
| GLSL | 262 | 5667 | 2.1% |
| PYTHON | 211 | 20241 | 1.7% |
| PLAINTEXT | 196 | 1 | 1.6% |
| SWIFT | 108 | 3206 | 0.9% |
| GROOVY | 104 | 3367 | 0.8% |
| KOTLIN | 81 | 7185 | 0.7% |
| SHELL | 64 | 2187 | 0.5% |
| RUBY | 28 | 912 | 0.2% |
| HTML | 22 | 328 | 0.2% |
| JAVASCRIPT | 20 | 1451 | 0.2% |
| BATCH | 14 | 358 | 0.1% |
| C | 10 | 196 | 0.1% |
| POWERSHELL | 4 | 188 | 0.0% |
| CSS | 3 | 251 | 0.0% |
| CSV | 1 | 1041 | 0.0% |
| TYPESCRIPT | 1 | 66 | 0.0% |
| COBOL | 1 | 14 | 0.0% |
| LIVECODE | 1 | 312 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 12235 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 22%, Declarative / Non-Code 14%, State Mutators Files 11%, Large Core Modules (2) 11%, Large Core Modules (3) 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 11640 | 95.1% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 589 | 4.8% |
| Static: Minified & Vendor Opaque Mass | 6 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 3290*

**Composition by Extension & Reason:**
- `.dart`: 661x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 9x Excluded (ignored directory: third_party), 4x Excluded (Machine-Generated Source Code Signature: 1016 LOC)
- `.png`: 614x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 180x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 85x Excluded (Unsupported Extension: '.xcworkspacedata'), 37x Unsupported Format (.undeterminable)
- `.tmpl`: 159x Excluded (Unsupported Extension: '.tmpl'), 46x Excluded (ignored directory: .idea), 39x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.xcconfig`: 166x Excluded (Unsupported Extension: '.xcconfig'), 1x Unsupported Format (.xcconfig)
- `.h`: 147x Excluded (ignored directory: third_party), 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (ignored directory: build)
- `.cc`: 127x Excluded (ignored directory: third_party), 15x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Excluded (ignored directory: build)
- `.gni`: 71x Unsupported Format (.gni), 57x Excluded (ignored directory: build)
- `.gn`: 78x Excluded (ignored directory: build), 16x Excluded (ignored directory: third_party), 2x Excluded (ignored directory: dist)
- `.lockfile`: 86x Excluded (Unsupported Extension: '.lockfile')
- `.txt`: 75x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: third_party)
- `.pbxproj`: 51x Excluded (Unsupported Extension: '.pbxproj'), 4x Unsupported Format (.pbxproj)
- `.xcscheme`: 50x Excluded (Unsupported Extension: '.xcscheme'), 2x Unsupported Format (.xcscheme)
- `.py`: 47x Excluded (ignored directory: build)
- `.md`: 21x Excluded (ignored directory: docs), 9x Excluded (ignored directory: third_party), 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 11.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 96.2 | 27.1 | 36.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 17.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.0 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 10.2 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 23.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 17.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.5 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.7 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 3.2 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 60.4 | 85.7 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 24225 | 2680 | 3 | `engine/src/flutter/shell/platform/darwin/ios/framework/Source/FlutterPlatformViewsTest.mm` |
| cleanup | 5935 | 1579 | 1 | `dev/integration_tests/flutter_gallery/test/accessibility_test.dart` |
| guards | 266107 | 8131 | 46 | `packages/flutter/lib/src/material/icons.dart` |
| danger | 33872 | 3437 | 6 | `engine/src/flutter/lib/web_ui/test/engine/text_editing_test.dart` |
| concurrency | 110472 | 3495 | 12 | `packages/flutter/test/material/text_field_test.dart` |
| connectivity | 41898 | 7500 | 7 | `dev/integration_tests/new_gallery/lib/gallery_localizations.dart` |
| io | 4729 | 870 | 0 | `packages/flutter_tools/test/commands.shard/hermetic/build_swift_package_test.dart` |
| crypto | 2 | 2 | 0 | `engine/src/flutter/tools/fuchsia/copy_debug_symbols.py` |
| ipc | 435 | 136 | 0 | `engine/src/flutter/testing/android_systrace_test.py` |
| time | 7333 | 1025 | 0 | `packages/flutter/test/gestures/velocity_tracker_data.dart` |
| serialization | 1072 | 300 | 0 | `engine/src/flutter/shell/platform/windows/text_input_plugin_unittest.cc` |
| regex | 714 | 234 | 0 | `packages/flutter_tools/test/integration.shard/test_test.dart` |
| events | 2763 | 604 | 0 | `engine/src/flutter/shell/platform/windows/keyboard_key_embedder_handler_unittests.cc` |
| tests | 219594 | 2988 | 24 | `packages/flutter/test/material/input_decorator_test.dart` |
| docs | 231317 | 3579 | 17 | `packages/flutter/lib/src/material/icons.dart` |
| debt | 62225 | 2647 | 4 | `packages/flutter_localizations/lib/src/l10n/generated_material_localizations.dart` |
| mutation | 338898 | 8361 | 59 | `packages/flutter_localizations/lib/src/l10n/generated_material_localizations.dart` |
| dead_code | 26346 | 5687 | 5 | `engine/src/flutter/display_list/display_list_unittests.cc` |
| credential | 186 | 39 | 0 | `dev/integration_tests/wide_gamut_test/lib/main.dart` |
| threat | 1933 | 64 | 0 | `dev/benchmarks/macrobenchmarks/lib/src/fullscreen_textfield.dart` |
| ml_ai | 4276 | 610 | 0 | `engine/src/flutter/lib/web_ui/test/engine/semantics/semantics_test.dart` |
| ui | 50821 | 2455 | 9 | `packages/flutter/test/material/tabs_test.dart` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **2.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `packages/flutter_tools/test/commands.shard/hermetic/build_swift_package_test.dart` (Hits: 90)
- `packages/flutter_tools/test/commands.shard/permeable/create_test.dart` (Hits: 85)
- `packages/flutter/test/widgets/router_test.dart` (Hits: 83)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **material.dart** (`packages/flutter/lib/material.dart`) — 1858 inbound connections
2. **flutter_test.dart** (`packages/flutter_test/lib/flutter_test.dart`) — 1805 inbound connections
3. **foundation.dart** (`packages/flutter/lib/foundation.dart`) — 910 inbound connections
4. **widgets.dart** (`packages/flutter/lib/widgets.dart`) — 739 inbound connections
5. **logging.h** (`engine/src/flutter/fml/logging.h`) — 705 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **material.dart** (`packages/flutter/lib/material.dart`) — 182 outbound dependencies
2. **widgets.dart** (`packages/flutter/lib/widgets.dart`) — 173 outbound dependencies
3. **engine.dart** (`engine/src/flutter/lib/web_ui/lib/src/engine.dart`) — 159 outbound dependencies
4. **TextInputPluginTest.java** (`engine/src/flutter/shell/platform/android/test/io/flutter/plugin/editing/TextInputPluginTest.java`) — 86 outbound dependencies
5. **FlutterViewTest.java** (`engine/src/flutter/shell/platform/android/test/io/flutter/embedding/android/FlutterViewTest.java`) — 78 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `ThemeData` **(Many-Argument Workhorses)** (@ `packages/flutter/lib/src/material/theme_data.dart`) -> Impact: **1461.8** | LOC: 427
  * *Intent:* /// a component theme parameter like [sliderTheme], [toggleButtonsTheme], /// or [bottomNavigationBarTheme]. /// /// When [useSystemColors] is true an...
- `copyWith` **(Many-Argument Workhorses)** (@ `packages/flutter/lib/src/material/theme_data.dart`) -> Impact: **860.2** | LOC: 241
  * *Intent:* /// Creates a copy of this theme but with the given fields replaced with the new values. /// /// The [brightness] value is applied to the [colorScheme...
- `updateNode` **(Many-Argument Workhorses)** (@ `engine/src/flutter/lib/web_ui/test/engine/semantics/semantics_tester.dart`) -> Impact: **701.1** | LOC: 211
  * *Intent:* /// Updates one semantics node. /// /// Provides reasonable defaults for the missing attributes, and conveniences /// for specifying flags, such as [i...
- `main` **(I/O & Config Routines)** (@ `packages/flutter/test/cupertino/text_field_test.dart`) -> Impact: **649.6** | LOC: 10731
- `main` **(I/O & Config Routines)** (@ `packages/flutter/test/material/switch_test.dart`) -> Impact: **556.8** | LOC: 4375
- `main` **(I/O & Config Routines)** (@ `packages/flutter/test/material/tabs_test.dart`) -> Impact: **531.6** | LOC: 9672
- `copyWith` **(Many-Argument Workhorses)** (@ `packages/flutter/lib/src/material/input_decorator.dart`) -> Impact: **463.1** | LOC: 122
  * *Intent:* /// Creates a copy of this input decoration with the given fields replaced /// by the new values.
- `main` **(I/O & Config Routines)** (@ `packages/flutter/test/material/chip_test.dart`) -> Impact: **460.7** | LOC: 6233
- `getMaterialTranslation` **(Many-Argument Workhorses)** (@ `packages/flutter_localizations/lib/src/l10n/generated_material_localizations.dart`) -> Impact: **452.2** | LOC: 288
  * *Intent:* /// * `th` - Thai /// * `tl` - Tagalog /// * `tr` - Turkish /// * `ug` - Uighur Uyghur /// * `uk` - Ukrainian /// * `ur` - Urdu /// * `uz` - Uzbek ///...
- `getCupertinoTranslation` **(Many-Argument Workhorses)** (@ `packages/flutter_localizations/lib/src/l10n/generated_cupertino_localizations.dart`) -> Impact: **448.8** | LOC: 286
  * *Intent:* /// * `th` - Thai /// * `tl` - Tagalog /// * `tr` - Turkish /// * `ug` - Uighur Uyghur /// * `uk` - Ukrainian /// * `ur` - Urdu /// * `uz` - Uzbek ///...

*Function archetypes referenced above:*
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `packages/flutter/test/material` | 192 | 114330.26 | 17.32% | 0.0% |
| `packages/flutter/test/widgets` | 407 | 103114.4 | 12.31% | 0.0% |
| `packages/flutter/lib/src/material` | 182 | 52531.7 | 11.01% | 13.37% |
| `packages/flutter/lib/src/widgets` | 185 | 45715.78 | 13.69% | 12.03% |
| `packages/flutter_localizations/lib/src/l10n` | 352 | 32871.44 | 0.03% | 0.85% |
| `packages/flutter/test/cupertino` | 55 | 26107.36 | 22.16% | 0.0% |
| `packages/flutter/lib/src/rendering` | 48 | 22554.46 | 22.4% | 12.68% |
| `engine/src/flutter/shell/platform/darwin/ios/framework/Source` | 123 | 16540.58 | 16.65% | 45.14% |
| `engine/src/flutter/shell/platform/linux` | 166 | 13903.7 | 16.52% | 49.43% |
| `packages/flutter/lib/src/cupertino` | 51 | 11507.14 | 10.42% | 5.42% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `engine/src/flutter/shell/platform/darwin/common/framework/Headers/FlutterChannels.h` -> **100.0%** Exposure
- `engine/src/flutter/shell/platform/darwin/ios/framework/Headers/FlutterSceneLifeCycle.h` -> **100.0%** Exposure
- `engine/src/flutter/shell/platform/darwin/ios/framework/Source/FlutterEnginePlatformViewTest.mm` -> **100.0%** Exposure
- `engine/src/flutter/shell/platform/darwin/ios/framework/Source/FlutterSemanticsScrollView.mm` -> **100.0%** Exposure
- `engine/src/flutter/shell/platform/darwin/ios/framework/Source/SemanticsObjectTestMocks.h` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `bin/internal/content_aware_hash.sh` -> **100.0%** Exposure
- `bin/internal/update_dart_sdk.sh` -> **100.0%** Exposure
- `dev/bots/docs.sh` -> **100.0%** Exposure
- `dev/tools/repackage_gradle_wrapper.sh` -> **100.0%** Exposure
- `engine/src/flutter/bin/et` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `packages/flutter_localizations/lib/src/l10n/generated_material_localizations.dart` -> **0** Orphaned Functions | **6831** Duplicates
- `packages/flutter/test/material/text_field_test.dart` -> **8** Orphaned Functions | **2690** Duplicates
- `packages/flutter_localizations/lib/src/l10n/generated_cupertino_localizations.dart` -> **0** Orphaned Functions | **2652** Duplicates
- `packages/flutter/test/cupertino/text_field_test.dart` -> **11** Orphaned Functions | **1593** Duplicates
- `packages/flutter/test/widgets/editable_text_test.dart` -> **17** Orphaned Functions | **1226** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `examples/image_list/lib/main.dart` -> **99.9999%** Exposure
- `dev/packages_autoroller/test/packages_autoroller_test.dart` -> **20.5011%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `19` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `46754` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `packages/flutter_localizations/lib/src/l10n/generated_material_localizations.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 68.571)
- **Top Global Matches:** file_cluster_4: 68.571, file_cluster_16: 69.029, file_cluster_12: 69.068
- **Magnitude:** 17880.74 | **LOC:** 46987 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 0.073; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (54.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (7.4%)
- **Documentation Coverage:** 49.5929% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getMaterialTranslation` **(Many-Argument Workhorses)** (Impact: 452.2)
    * *Intent:* /// * `th` - Thai /// * `tl` - Tagalog /// * `tr` - Turkish /// * `ug` - Uighur Uyghur /// * `uk` - ...
  * `MaterialLocalizationAf` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* /// Create an instance of the translation bundle for Afrikaans. /// /// For details on the meaning o...
  * `MaterialLocalizationAm` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* /// Create an instance of the translation bundle for Amharic. /// /// For details on the meaning of ...
  * `MaterialLocalizationAr` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* /// Create an instance of the translation bundle for Arabic. /// /// For details on the meaning of t...
  * `MaterialLocalizationAs` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* /// Create an instance of the translation bundle for Assamese. /// /// For details on the meaning of...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 131`, Structural Keywords (return/def/void/export) `structural_boundaries: 14985`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 14860`, Class / Struct Declarations `class_start: 119`
* *Risk/State:* TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 6831`
* *Architecture:* Public / Exported Surface `api: 120`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2370`, Documentation Blocks `doc: 583`, Immutability (const/readonly/final) `immutability_locks: 120`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.073
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.041603
  * `Imports (Out-Degree: 2):` material_localizations.dart, dart:collection, material.dart, intl.dart
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/flutter/test/material/text_field_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 13.952)
- **Top Global Matches:** file_cluster_12: 13.952, file_cluster_11: 14.445, file_cluster_15: 14.587
- **Magnitude:** 9952.02 | **LOC:** 19564 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 20.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (44.0%), Guard Balance (formerly Safety Score) (38.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (33.5%)
- **Documentation Coverage:** 99.9389% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 90.2)
  * `async` **(I/O & Config Routines)** (Impact: 20.4)
  * `async` **(I/O & Config Routines)** (Impact: 20.1)
  * `async` **(I/O & Config Routines)** (Impact: 18.5)
  * `async` **(I/O & Config Routines)** (Impact: 17.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 68 instances
* *Amplified Cascading Flux:* 35 instances
* *Async & Concurrency (weighted view):* 4014
* *State Mutation (weighted view):* 373
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 228`, Structural Keywords (return/def/void/export) `structural_boundaries: 3436`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 3474`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 127`, State Mutation `state_mutation: 303`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2690`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 3674`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 143`, Documentation Blocks `doc: 1`, Test Assertions `test: 4147`, Immutability (const/readonly/final) `immutability_locks: 1158`, Resource Cleanup (close/free/dispose) `cleanup: 47`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 33):` clipboard_utils.dart, editable_text_utils.dart, feedback_tester.dart, live_text_utils.dart, process_text_utils.dart, semantics_tester.dart, text_selection_toolbar_utils.dart, dart:math...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/flutter/test/widgets/editable_text_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 11.645)
- **Top Global Matches:** file_cluster_12: 11.645, file_cluster_5: 12.467, file_cluster_0: 13.267
- **Magnitude:** 7058.7 | **LOC:** 18344 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 37.5%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 0.031; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (44.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.1%), Complexity Load (formerly Cognitive Load) (33.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 85.7)
  * `testTextEditing` **(Many-Argument Workhorses)** (Impact: 73.5)
  * `verifyVisibility` **(Many-Argument Workhorses)** (Impact: 29.7)
  * `verifyVisibility` **(Many-Argument Workhorses)** (Impact: 29.4)
  * `async` **(I/O & Config Routines)** (Impact: 23.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 163 instances
* *Amplified Cascading Flux:* 29 instances
* *Async & Concurrency (weighted view):* 2704
* *State Mutation (weighted view):* 594
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 265`, Structural Keywords (return/def/void/export) `structural_boundaries: 1833`, Calls & Signatures With Arguments `args: 148`, Function Declarations `func_start: 1895`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 272`, State Mutation `state_mutation: 536`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 1226`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 1889`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 231`, Test Assertions `test: 2677`, Immutability (const/readonly/final) `immutability_locks: 870`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.031
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.077252
  * `Imports (Out-Degree: 26):` clipboard_utils.dart, dart:convert, dart:math, dart:ui, editable_text_tester.dart, editable_text_utils.dart, live_text_utils.dart, cupertino.dart...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/flutter_localizations/lib/src/l10n/generated_cupertino_localizations.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 40.98)
- **Top Global Matches:** file_cluster_4: 40.98, file_cluster_16: 41.052, file_cluster_15: 41.12
- **Magnitude:** 6807.26 | **LOC:** 17846 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 0.08; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Connectivity (formerly Api Exposure) (59.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (7.4%), Complexity Load (formerly Cognitive Load) (2.9%)
- **Documentation Coverage:** 48.8359% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getCupertinoTranslation` **(Many-Argument Workhorses)** (Impact: 448.8)
    * *Intent:* /// * `th` - Thai /// * `tl` - Tagalog /// * `tr` - Turkish /// * `ug` - Uighur Uyghur /// * `uk` - ...
  * `CupertinoLocalizationAf` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* /// Create an instance of the translation bundle for Afrikaans. /// /// For details on the meaning o...
  * `CupertinoLocalizationAm` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* /// Create an instance of the translation bundle for Amharic. /// /// For details on the meaning of ...
  * `CupertinoLocalizationAr` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* /// Create an instance of the translation bundle for Arabic. /// /// For details on the meaning of t...
  * `CupertinoLocalizationAs` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* /// Create an instance of the translation bundle for Assamese. /// /// For details on the meaning of...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 130`, Structural Keywords (return/def/void/export) `structural_boundaries: 5277`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 5153`, Class / Struct Declarations `class_start: 118`
* *Risk/State:* TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2652`
* *Architecture:* Public / Exported Surface `api: 119`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3128`, Documentation Blocks `doc: 578`, Immutability (const/readonly/final) `immutability_locks: 119`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.08
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.041635
  * `Imports (Out-Degree: 2):` cupertino_localizations.dart, dart:collection, cupertino.dart, intl.dart
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/flutter/test/cupertino/text_field_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 24.792)
- **Top Global Matches:** file_cluster_12: 24.792, file_cluster_15: 25.48, file_cluster_11: 25.637
- **Magnitude:** 6322.1 | **LOC:** 10914 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 0.039; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (45.2%), Guard Balance (formerly Safety Score) (37.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (37.1%)
- **Documentation Coverage:** 92.401% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 649.6)
  * `async` **(I/O & Config Routines)** (Impact: 18.4)
  * `async` **(I/O & Config Routines)** (Impact: 12.8)
  * `describeMismatch` **(Defensive Guards)** (Impact: 12.3)
  * `async` **(I/O & Config Routines)** (Impact: 10.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 44 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 2358
* *State Mutation (weighted view):* 189
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 1983`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 2035`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 101`, State Mutation `state_mutation: 165`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 1593`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 2138`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 79`, Test Assertions `test: 2519`, Immutability (const/readonly/final) `immutability_locks: 731`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.039
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.069684
  * `Imports (Out-Degree: 24):` clipboard_utils.dart, editable_text_utils.dart, live_text_utils.dart, semantics_tester.dart, text_selection_toolbar_utils.dart, dart:ui, cupertino.dart, foundation.dart...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `engine/src/flutter/testing/android/native_activity/debug.keystore` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/flutter/test/widgets/selectable_region_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 20.203)
- **Top Global Matches:** file_cluster_12: 20.203, file_cluster_0: 20.717, file_cluster_5: 20.873
- **Magnitude:** 3949.3 | **LOC:** 6843 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (53.1%), Complexity Load (formerly Cognitive Load) (43.4%), Guard Balance (formerly Safety Score) (37.8%)
- **Documentation Coverage:** 99.9178% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 408.2)
  * `async` **(I/O & Config Routines)** (Impact: 18.1)
  * `async` **(I/O & Config Routines)** (Impact: 12.7)
  * `async` **(I/O & Config Routines)** (Impact: 12.1)
  * `async` **(I/O & Config Routines)** (Impact: 11.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 28 instances
* *Async & Concurrency (weighted view):* 1461
* *State Mutation (weighted view):* 152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 1382`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 1331`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 53`, State Mutation `state_mutation: 96`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 1051`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 1386`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Documentation Blocks `doc: 2`, Test Assertions `test: 1654`, Immutability (const/readonly/final) `immutability_locks: 546`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 24):` clipboard_utils.dart, editable_text_tester.dart, keyboard_utils.dart, foundation.dart, gestures.dart, material.dart, rendering.dart, services.dart...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/flutter/test/material/input_decorator_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 12.103)
- **Top Global Matches:** file_cluster_12: 12.103, file_cluster_15: 12.198, file_cluster_10: 12.396
- **Magnitude:** 3881.6 | **LOC:** 15774 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 20.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (48.9%), Guard Balance (formerly Safety Score) (34.8%), Complexity Load (formerly Cognitive Load) (16.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 40.5)
  * `buildInputDecorator` **(Many-Argument Workhorses)** (Impact: 19.0)
  * `buildInputDecoratorM2` **(Many-Argument Workhorses)** (Impact: 13.8)
    * *Intent:* // These tests are only relevant for Material 2. Once Material 2 // support is deprecated and the AP...
  * `buildInputDecoratorWithFloatingLabel` **(Defensive Guards)** (Impact: 8.4)
  * `buildInputDecoratorWithFloatingLabel` **(Defensive Guards)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 1552
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 1114`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 1132`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 73`, State Mutation `state_mutation: 51`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 7`, Duplicated Logic `duplicate_logic: 557`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 42`, Async & Concurrency `concurrency: 1522`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 76`, Test Assertions `test: 4159`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 1434`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` dart:async, dart:ui, foundation.dart, material.dart, rendering.dart, flutter_test.dart
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/flutter/test/material/tabs_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 17.277)
- **Top Global Matches:** file_cluster_12: 17.277, file_cluster_5: 17.886, file_cluster_0: 18.275
- **Magnitude:** 3425.64 | **LOC:** 9798 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 25.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (56.5%), Guard Balance (formerly Safety Score) (40.7%), Complexity Load (formerly Cognitive Load) (22.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 531.6)
  * `buildFrame` **(Many-Argument Workhorses)** (Impact: 10.3)
  * `buildTabBar` **(Callbacks & Closures)** (Impact: 7.4)
  * `tester.pumpWidget` **(Callbacks & Closures)** (Impact: 7.3)
  * `tester.pumpWidget` **(Callbacks & Closures)** (Impact: 7.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 1035
* *State Mutation (weighted view):* 345
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 994`, Calls & Signatures With Arguments `args: 133`, Function Declarations `func_start: 892`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 121`, State Mutation `state_mutation: 329`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 539`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 955`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 81`, Test Assertions `test: 2093`, Immutability (const/readonly/final) `immutability_locks: 812`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 24):` feedback_tester.dart, semantics_tester.dart, foundation.dart, gestures.dart, material.dart, rendering.dart, services.dart, flutter_test.dart...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/flutter/test/material/menu_anchor_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 18.879)
- **Top Global Matches:** file_cluster_0: 18.879, file_cluster_15: 19.098, file_cluster_11: 19.122
- **Magnitude:** 3330.04 | **LOC:** 7129 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (38.7%), Complexity Load (formerly Cognitive Load) (33.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (28.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 446.9)
  * `createTestMenus` **(Many-Argument Workhorses)** (Impact: 28.0)
  * `buildTestApp` **(Many-Argument Workhorses)** (Impact: 12.3)
  * `menuItemButton` **(Defensive Guards)** (Impact: 10.6)
  * `buildSimpleMenuAnchor` **(Generic / Templated Code)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 25 instances
* *Async & Concurrency (weighted view):* 1092
* *State Mutation (weighted view):* 167
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 1037`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 980`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 117`, Duplicated Logic `duplicate_logic: 733`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 1067`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 126`, Test Assertions `test: 1328`, Immutability (const/readonly/final) `immutability_locks: 432`, Resource Cleanup (close/free/dispose) `cleanup: 41`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 24):` semantics_tester.dart, foundation.dart, gestures.dart, material.dart, rendering.dart, services.dart, flutter_test.dart, leak_tracker.dart...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `dev/benchmarks/macrobenchmarks/lib/src/web/bench_paths_recording.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.846)
- **Top Global Matches:** file_cluster_2: 6.846, file_cluster_15: 7.545, file_cluster_17: 7.566
- **Magnitude:** 3266.7 | **LOC:** 6742 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.04; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (82.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createPaths` **(I/O & Config Routines)** (Impact: 1.5)
  * `pathOps0` **(I/O & Config Routines)** (Impact: 1.5)
  * `pathOps1` **(I/O & Config Routines)** (Impact: 1.5)
  * `pathOps2` **(I/O & Config Routines)** (Impact: 1.5)
  * `pathOps3` **(I/O & Config Routines)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 212`, Calls & Signatures With Arguments `args: 582`, Function Declarations `func_start: 612`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 1764`
* *Architecture:* Public / Exported Surface `api: 581`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 211`, Immutability (const/readonly/final) `immutability_locks: 427`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.04
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000122
  * `Imports (Out-Degree: 2):` dart:ui
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/flutter/lib/src/material/input_decorator.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.105)
- **Top Global Matches:** file_cluster_4: 8.105, file_cluster_12: 9.632, file_cluster_5: 10.895
- **Magnitude:** 3217.96 | **LOC:** 6108 | **CtrlFlow:** 24.5% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **17**; blast radius 0.276; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (71.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (37.8%), Guard Balance (formerly Safety Score) (28.4%), Complexity Load (formerly Cognitive Load) (19.5%)
- **Documentation Coverage:** 77.5591% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `copyWith` **(Many-Argument Workhorses)** (Impact: 463.1)
    * *Intent:* /// Creates a copy of this input decoration with the given fields replaced /// by the new values.
  * `InputDecorationTheme` **(Many-Argument Workhorses)** (Impact: 294.2)
    * *Intent:* /// Creates a [InputDecorationTheme] that controls visual parameters for /// descendant [InputDecora...
  * `copyWith` **(Many-Argument Workhorses)** (Impact: 238.2)
    * *Intent:* /// Creates a copy of this object but with the given fields replaced with the /// new values. /// //...
  * `copyWith` **(Many-Argument Workhorses)** (Impact: 238.2)
    * *Intent:* /// Creates a copy of this object but with the given fields replaced with the /// new values.
  * `build` **(Defensive Guards)** (Impact: 139.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 96 instances
* *State Mutation (weighted view):* 349
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 749`, Structural Keywords (return/def/void/export) `structural_boundaries: 392`, Calls & Signatures With Arguments `args: 131`, Function Declarations `func_start: 238`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 90`, State Mutation `state_mutation: 157`, TODO / Stub Markers `planned_debt: 7`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1044`, Documentation Blocks `doc: 1634`, Immutability (const/readonly/final) `immutability_locks: 59`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.276
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.098606
  * `Imports (Out-Degree: 26):` button_style.dart, color_scheme.dart, colors.dart, constants.dart, dart:math, dart:ui, icon_button_theme.dart, input_border.dart...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `packages/flutter/lib/src/material/theme_data.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.095)
- **Top Global Matches:** file_cluster_4: 9.095, file_cluster_12: 10.509, file_cluster_5: 10.607
- **Magnitude:** 3117.0 | **LOC:** 3490 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **112** in-repo importer(s); it depends on **69**; blast radius 1.35; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (36.5%), Connectivity (formerly Api Exposure) (34.0%)
- **Documentation Coverage:** 33.8462% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ThemeData` **(Many-Argument Workhorses)** (Impact: 1461.8)
    * *Intent:* /// a component theme parameter like [sliderTheme], [toggleButtonsTheme], /// or [bottomNavigationBa...
  * `copyWith` **(Many-Argument Workhorses)** (Impact: 860.2)
    * *Intent:* /// Creates a copy of this theme but with the given fields replaced with the new values. /// /// The...
  * `operator==` **(Compute Cores)** (Impact: 125.1)
  * `lerp` **(Many-Argument Workhorses)** (Impact: 31.5)
    * *Intent:* /// Linearly interpolate between two themes. ///
  * `_overrideWithSystemColors` **(I/O & Config Routines)** (Impact: 23.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 109 instances
* *State Mutation (weighted view):* 414
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 279`, Structural Keywords (return/def/void/export) `structural_boundaries: 139`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 75`, State Mutation `state_mutation: 196`, TODO / Stub Markers `planned_debt: 9`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 69`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 562`, Documentation Blocks `doc: 805`, Immutability (const/readonly/final) `immutability_locks: 75`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.35
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.09988
  * `Imports (Out-Degree: 68):` action_buttons.dart, action_icons_theme.dart, app_bar_theme.dart, badge_theme.dart, banner_theme.dart, bottom_app_bar_theme.dart, bottom_navigation_bar_theme.dart, bottom_sheet_theme.dart...
  * `Imported By (In-Degree: 112):` (Excluded from Brief to save tokens)

### `packages/flutter/lib/src/semantics/semantics.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.799)
- **Top Global Matches:** file_cluster_12: 7.799, file_cluster_5: 8.12, file_cluster_7: 10.515
- **Magnitude:** 3073.66 | **LOC:** 7176 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **10**; blast radius 0.375; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.7%), Complexity Load (formerly Cognitive Load) (45.2%), Guard Balance (formerly Safety Score) (44.4%)
- **Documentation Coverage:** 16.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SemanticsProperties` **(Many-Argument Workhorses)** (Impact: 94.3)
    * *Intent:* /// Creates a semantic annotation.
  * `_addToUpdate` **(Defensive Guards)** (Impact: 75.3)
  * `absorb` **(Defensive Guards)** (Impact: 63.2)
    * *Intent:* /// Absorb the semantic information from `child` into this configuration. /// /// This adds the sema...
  * `SemanticsData` **(Many-Argument Workhorses)** (Impact: 57.2)
    * *Intent:* /// Creates a semantics data object. /// /// If [label] is not empty, then [textDirection] must also...
  * `getSemanticsData` **(I/O & Config Routines)** (Impact: 55.0)
    * *Intent:* /// Returns a summary of the semantics for this node. /// /// If this node has [mergeAllDescendantsI...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 300 instances
* *State Mutation (weighted view):* 1193
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 472`, Structural Keywords (return/def/void/export) `structural_boundaries: 529`, Calls & Signatures With Arguments `args: 248`, Function Declarations `func_start: 411`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 125`, State Mutation `state_mutation: 593`, TODO / Stub Markers `planned_debt: 6`, Duplicated Logic `duplicate_logic: 70`
* *Architecture:* Public / Exported Surface `api: 60`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 754`, Documentation Blocks `doc: 2494`, Immutability (const/readonly/final) `immutability_locks: 16`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.375
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.088237
  * `Imports (Out-Degree: 8):` binding.dart, dart:core, dart:math, dart:ui, collection.dart, foundation.dart, painting.dart, services.dart...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `packages/flutter/test/material/chip_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 16.609)
- **Top Global Matches:** file_cluster_12: 16.609, file_cluster_15: 16.661, file_cluster_11: 16.895
- **Magnitude:** 2940.62 | **LOC:** 6478 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (37.8%), Guard Balance (formerly Safety Score) (33.1%), Complexity Load (formerly Cognitive Load) (30.2%)
- **Documentation Coverage:** 99.4261% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 460.7)
  * `buildApp` **(Many-Argument Workhorses)** (Impact: 22.1)
  * `buildApp` **(Many-Argument Workhorses)** (Impact: 22.1)
  * `getBorderSide` **(Compute Cores)** (Impact: 14.9)
  * `getBorderSide` **(Compute Cores)** (Impact: 14.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 58 instances
* *Async & Concurrency (weighted view):* 783
* *State Mutation (weighted view):* 287
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 149`, Structural Keywords (return/def/void/export) `structural_boundaries: 804`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 687`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 171`, Duplicated Logic `duplicate_logic: 477`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 763`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 166`, Documentation Blocks `doc: 5`, Test Assertions `test: 1888`, Immutability (const/readonly/final) `immutability_locks: 649`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 23):` feedback_tester.dart, semantics_tester.dart, foundation.dart, gestures.dart, material.dart, rendering.dart, scheduler.dart, services.dart...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/flutter/test/widgets/navigator_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 15.694)
- **Top Global Matches:** file_cluster_5: 15.694, file_cluster_12: 16.578, file_cluster_7: 17.5
- **Magnitude:** 2915.12 | **LOC:** 6780 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 40.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (41.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (34.8%), Complexity Load (formerly Cognitive Load) (28.7%)
- **Documentation Coverage:** 99.8601% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 367.4)
  * `tester.pumpWidget` **(Callbacks & Closures)** (Impact: 16.8)
  * `resolve` **(Defensive Guards)** (Impact: 16.0)
  * `async` **(Callbacks & Closures)** (Impact: 15.2)
  * `tester.pumpWidget` **(Callbacks & Closures)** (Impact: 14.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 26 instances
* *Amplified Cascading Flux:* 20 instances
* *Async & Concurrency (weighted view):* 896
* *State Mutation (weighted view):* 278
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 1169`, Calls & Signatures With Arguments `args: 283`, Function Declarations `func_start: 769`, Class / Struct Declarations `class_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 378`, State Mutation `state_mutation: 238`, Duplicated Logic `duplicate_logic: 543`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 25`, Async & Concurrency `concurrency: 766`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 267`, Documentation Blocks `doc: 12`, Test Assertions `test: 1888`, Immutability (const/readonly/final) `immutability_locks: 402`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 19):` dart:ui, list_tile_tester.dart, navigator_utils.dart, observer_tester.dart, foundation.dart, material.dart, rendering.dart, scheduler.dart...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/flutter/lib/src/rendering/object.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.678)
- **Top Global Matches:** file_cluster_12: 9.678, file_cluster_5: 9.793, file_cluster_7: 11.911
- **Magnitude:** 2776.1 | **LOC:** 6760 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **42** in-repo importer(s); it depends on **10**; blast radius 1.431; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (48.0%), Complexity Load (formerly Cognitive Load) (43.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (33.5%)
- **Documentation Coverage:** 28.2051% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `describeSemanticsConfiguration` **(Many-Argument Workhorses)** (Impact: 131.0)
  * `flushSemantics` **(I/O & Config Routines)** (Impact: 53.5)
    * *Intent:* /// Update the semantics for render objects marked as needing a semantics /// update. /// /// Initia...
  * `layout` **(Defensive Guards)** (Impact: 48.4)
    * *Intent:* /// be marked as needing layout whenever the child is marked as needing layout /// because the paren...
  * `computeChildGeometry` **(Many-Argument Workhorses)** (Impact: 41.4)
  * `updateChildren` **(I/O & Config Routines)** (Impact: 34.8)
    * *Intent:* /// [_RenderObjectSemantics]. /// /// Gather all the merge up _RenderObjectSemantics(s) by walking t...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 341 instances
* *State Mutation (weighted view):* 1162
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 541`, Structural Keywords (return/def/void/export) `structural_boundaries: 353`, Calls & Signatures With Arguments `args: 241`, Function Declarations `func_start: 311`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 159`, State Mutation `state_mutation: 480`, TODO / Stub Markers `planned_debt: 13`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 68`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 695`, Documentation Blocks `doc: 2033`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.431
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.090642
  * `Imports (Out-Degree: 14):` binding.dart, dart:ui, debug.dart, layer.dart, animation.dart, foundation.dart, gestures.dart, painting.dart...
  * `Imported By (In-Degree: 42):` (Excluded from Brief to save tokens)

### `packages/flutter/test/material/selectable_text_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 16.652)
- **Top Global Matches:** file_cluster_12: 16.652, file_cluster_5: 17.51, file_cluster_15: 17.878
- **Magnitude:** 2744.42 | **LOC:** 5739 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (40.6%), Guard Balance (formerly Safety Score) (40.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (18.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 310.6)
  * `async` **(I/O & Config Routines)** (Impact: 7.6)
  * `async` **(Callbacks & Closures)** (Impact: 6.8)
  * `async` **(I/O & Config Routines)** (Impact: 6.4)
  * `tester.pumpWidget` **(Callbacks & Closures)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 21 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 1072
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 895`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 935`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 74`, State Mutation `state_mutation: 80`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 588`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 967`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Test Assertions `test: 1163`, Immutability (const/readonly/final) `immutability_locks: 507`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 23):` clipboard_utils.dart, editable_text_utils.dart, semantics_tester.dart, dart:ui, cupertino.dart, foundation.dart, gestures.dart, material.dart...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/flutter/lib/src/widgets/editable_text.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.204)
- **Top Global Matches:** file_cluster_4: 8.204, file_cluster_12: 9.323, file_cluster_5: 10.187
- **Magnitude:** 2691.76 | **LOC:** 6793 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **50**; blast radius 0.204; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.1%), Guard Balance (formerly Safety Score) (42.1%), Concurrency Surface (formerly Concurrency) (40.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (24.1%)
- **Documentation Coverage:** 73.1884% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `EditableText` **(Many-Argument Workhorses)** (Impact: 261.8)
    * *Intent:* /// Creates a basic text input control. /// /// The [maxLines] property can be set to null to remove...
  * `didUpdateWidget` **(Defensive Guards)** (Impact: 58.6)
  * `build` **(Defensive Guards)** (Impact: 57.0)
  * `getEditableButtonItems` **(Many-Argument Workhorses)** (Impact: 46.9)
    * *Intent:* /// For example, [EditableText] uses this to generate the default buttons for /// its context menu. ...
  * `invoke` **(Defensive Guards)** (Impact: 41.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 147 instances
* *Async & Concurrency (weighted view):* 85
* *State Mutation (weighted view):* 518
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 638`, Structural Keywords (return/def/void/export) `structural_boundaries: 414`, Calls & Signatures With Arguments `args: 221`, Function Declarations `func_start: 255`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 96`, State Mutation `state_mutation: 224`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 43`, Async & Concurrency `concurrency: 30`, Imports & Includes `import: 50`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 571`, Documentation Blocks `doc: 1641`, Immutability (const/readonly/final) `immutability_locks: 51`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.204
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.097824
  * `Imports (Out-Degree: 58):` _web_browser_detection_io.dart, _web_browser_detection_web.dart, actions.dart, app_lifecycle_listener.dart, autofill.dart, automatic_keep_alive.dart, basic.dart, binding.dart...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `packages/flutter/test/material/date_picker_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 14.264)
- **Top Global Matches:** file_cluster_12: 14.264, file_cluster_5: 14.716, file_cluster_0: 15.577
- **Magnitude:** 2542.42 | **LOC:** 2899 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (32.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (13.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 150.6)
  * `prepareDatePicker` **(Many-Argument Workhorses)** (Impact: 11.0)
  * `buildApp` **(Defensive Guards)** (Impact: 4.7)
  * `buildApp` **(Defensive Guards)** (Impact: 4.6)
  * `buildFrame` **(Callbacks & Closures)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 123 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 1442
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 629`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 561`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 44`, State Mutation `state_mutation: 119`, Duplicated Logic `duplicate_logic: 423`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 827`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 143`, Test Assertions `test: 857`, Immutability (const/readonly/final) `immutability_locks: 88`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` clipboard_utils.dart, dart:ui, material.dart, rendering.dart, services.dart, flutter_test.dart
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/flutter/test/material/dropdown_menu_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 17.107)
- **Top Global Matches:** file_cluster_0: 17.107, file_cluster_12: 17.427, file_cluster_5: 17.886
- **Magnitude:** 2506.2 | **LOC:** 5457 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 25.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.9%), Guard Balance (formerly Safety Score) (37.4%), Complexity Load (formerly Cognitive Load) (34.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 317.8)
  * `async` **(I/O & Config Routines)** (Impact: 6.1)
  * `checkExpectedHighlight` **(Defensive Guards)** (Impact: 6.1)
  * `async` **(Callbacks & Closures)** (Impact: 5.6)
  * `tester.pumpWidget` **(Callbacks & Closures)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 865
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 817`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 786`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, State Mutation `state_mutation: 61`, Duplicated Logic `duplicate_logic: 546`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 860`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 82`, Test Assertions `test: 1144`, Immutability (const/readonly/final) `immutability_locks: 167`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 19):` semantics_tester.dart, dart:ui, foundation.dart, material.dart, rendering.dart, services.dart, flutter_test.dart
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/flutter/lib/src/rendering/paragraph.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.787)
- **Top Global Matches:** file_cluster_4: 7.787, file_cluster_12: 11.231, file_cluster_6: 11.923
- **Magnitude:** 2492.16 | **LOC:** 3625 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 0.155; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.4%), Complexity Load (formerly Cognitive Load) (34.9%)
- **Documentation Coverage:** 64.1304% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RelayoutWhenSystemFontsChangeMixin` **(I/O & Config Routines)** (Impact: 175.4)
  * `_updateSelectionStartEdgeAtPlaceholderByMultiSelectableTextBoundary` **(Many-Argument Workhorses)** (Impact: 146.9)
    * *Intent:* // This method handles updating the start edge by a text boundary that may // not be contained withi...
  * `_updateSelectionEndEdgeAtPlaceholderByMultiSelectableTextBoundary` **(Many-Argument Workhorses)** (Impact: 146.9)
    * *Intent:* // This method handles updating the end edge by a text boundary that may // not be contained within ...
  * `_updateSelectionStartEdgeByMultiSelectableTextBoundary` **(Many-Argument Workhorses)** (Impact: 138.1)
    * *Intent:* // This method handles updating the start edge by a text boundary that may // not be contained withi...
  * `_updateSelectionEndEdgeByMultiSelectableTextBoundary` **(Many-Argument Workhorses)** (Impact: 138.1)
    * *Intent:* // This method handles updating the end edge by a text boundary that may // not be contained within ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 188 instances
* *State Mutation (weighted view):* 607
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 475`, Structural Keywords (return/def/void/export) `structural_boundaries: 303`, Calls & Signatures With Arguments `args: 143`, Function Declarations `func_start: 156`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 70`, State Mutation `state_mutation: 231`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 255`, Documentation Blocks `doc: 239`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.155
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.089358
  * `Imports (Out-Degree: 16):` box.dart, dart:math, dart:ui, debug.dart, layer.dart, layout_helper.dart, object.dart, foundation.dart...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/flutter/test/widgets/editable_text_shortcuts_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 14.336)
- **Top Global Matches:** file_cluster_11: 14.336, file_cluster_15: 14.341, file_cluster_10: 14.533
- **Magnitude:** 2440.12 | **LOC:** 2993 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (43.6%), Connectivity (formerly Api Exposure) (2.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 168.3)
  * `buildEditableText` **(Many-Argument Workhorses)** (Impact: 6.8)
  * `async` **(Interface Declarations)** (Impact: 2.8)
  * `async` **(I/O & Config Routines)** (Impact: 2.5)
  * `async` **(I/O & Config Routines)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 144 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 1286
* *State Mutation (weighted view):* 275
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 464`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 581`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 261`, Duplicated Logic `duplicate_logic: 389`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 566`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Test Assertions `test: 591`, Immutability (const/readonly/final) `immutability_locks: 451`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` clipboard_utils.dart, keyboard_utils.dart, foundation.dart, material.dart, services.dart, flutter_test.dart
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/flutter/test/material/slider_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 14.968)
- **Top Global Matches:** file_cluster_10: 14.968, file_cluster_11: 15.071, file_cluster_15: 15.111
- **Magnitude:** 2429.82 | **LOC:** 5672 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.9%), Guard Balance (formerly Safety Score) (42.0%), Complexity Load (formerly Cognitive Load) (30.5%)
- **Documentation Coverage:** 99.6479% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 302.8)
  * `paint` **(Many-Argument Workhorses)** (Impact: 8.4)
  * `resolve` **(Generic / Templated Code)** (Impact: 7.9)
  * `expectValueIndicator` **(Defensive Guards)** (Impact: 7.3)
  * `testReparenting` **(I/O & Config Routines)** (Impact: 7.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 27 instances
* *Amplified Cascading Flux:* 35 instances
* *Async & Concurrency (weighted view):* 764
* *State Mutation (weighted view):* 270
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 748`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 595`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 200`, Duplicated Logic `duplicate_logic: 414`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 629`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 108`, Documentation Blocks `doc: 1`, Test Assertions `test: 887`, Immutability (const/readonly/final) `immutability_locks: 172`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 25):` semantics_tester.dart, dart:ui, cupertino.dart, foundation.dart, gestures.dart, material.dart, rendering.dart, scheduler.dart...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/flutter/test/material/switch_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 14.242)
- **Top Global Matches:** file_cluster_12: 14.242, file_cluster_15: 14.312, file_cluster_11: 14.559
- **Magnitude:** 2419.9 | **LOC:** 4530 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (41.2%), Complexity Load (formerly Cognitive Load) (33.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (13.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 556.8)
  * `buildAdaptiveSwitch` **(Many-Argument Workhorses)** (Impact: 17.8)
  * `adapt` **(Generic / Templated Code)** (Impact: 14.7)
  * `async` **(I/O & Config Routines)** (Impact: 10.2)
  * `async` **(I/O & Config Routines)** (Impact: 9.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 28 instances
* *Amplified Cascading Flux:* 32 instances
* *Async & Concurrency (weighted view):* 628
* *State Mutation (weighted view):* 157
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 346`, Structural Keywords (return/def/void/export) `structural_boundaries: 591`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 457`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 93`, Duplicated Logic `duplicate_logic: 321`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 488`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 82`, Test Assertions `test: 755`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 394`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 19):` semantics_tester.dart, dart:async, dart:ui, cupertino.dart, foundation.dart, gestures.dart, material.dart, rendering.dart...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `dev/integration_tests/flutter_gallery/lib/demo/transformations/transformations_demo_color_picker.dart` (DART) | Magnitude: 12.3 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Defensive Checks (assert/try/guards) (safety: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Immutability (const/readonly/final) (immutability_locks: 6)
- `examples/api/lib/material/ink_well/ink_well.0.dart` (DART) | Magnitude: 17.72 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 8), UI Components (ui_framework: 7), Function Declarations (func_start: 6)
- `packages/flutter/test/widgets/animated_align_test.dart` (DART) | Magnitude: 35.36 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 144), Test Assertions (test: 42), Immutability (const/readonly/final) (immutability_locks: 20), Async & Concurrency (concurrency: 17)
- `dev/benchmarks/microbenchmarks/lib/benchmark_collection.dart` (DART) | Magnitude: 51.26 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Imports & Includes (import: 29), Variable Declarations (core_var_decl: 11)
- `packages/flutter/lib/src/cupertino/spell_check_suggestions_toolbar.dart` (DART) | Magnitude: 39.32 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Documentation Blocks (doc: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Defensive Checks (assert/try/guards) (safety: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `examples/api/lib/material/menu_anchor/menu_anchor.0.dart` (DART) | Magnitude: 94.7 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 194), UI Components (ui_framework: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Branches & Conditionals (branch: 18)
- `engine/src/flutter/tools/engine_tool/test/external_tools/gn_test.dart` (DART) | Magnitude: 0.02 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 168), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 17), Test Assertions (test: 16)
- `packages/flutter/test/material/choice_chip_test.dart` (DART) | Magnitude: 308.24 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 706), Test Assertions (test: 227), Structural Keywords (return/def/void/export) (structural_boundaries: 89), Async & Concurrency (concurrency: 84)
- `engine/src/flutter/lib/web_ui/test/ui/frame_timings_test.dart` (DART) | Magnitude: 24.78 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Test Assertions (test: 12), Async & Concurrency (concurrency: 11)
- `packages/flutter/test/widgets/grid_paper_test.dart` (DART) | Magnitude: 11.42 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Test Assertions (test: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Function Declarations (func_start: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `engine/src/flutter/txt/tests/paragraph_unittests.cc` (CPP) | Magnitude: 96.78 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 199), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Variable Declarations (core_var_decl: 42), snake_case Names (design_snake_case: 39)
- `engine/src/flutter/fml/memory/ref_counted_unittest.cc` (CPP) | Magnitude: 133.14 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 443), Test Assertions (test: 206), Variable Declarations (core_var_decl: 88), snake_case Names (design_snake_case: 88)
- `engine/src/flutter/lib/ui/painting/vertices.cc` (CPP) | Magnitude: 38.52 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Branches & Conditionals (branch: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 5)
- `examples/api/test/material/refresh_indicator/refresh_indicator.0_test.dart` (DART) | Magnitude: 35.04 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Async & Concurrency (concurrency: 14), Function Declarations (func_start: 13)
- `packages/flutter/test/widgets/editable_text_shortcuts_test.dart` (DART) | Magnitude: 2440.12 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2376), Test Assertions (test: 591), Function Declarations (func_start: 581), Async & Concurrency (concurrency: 566)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `engine/src/flutter/shell/platform/darwin/macos/framework/Source/FlutterViewControllerTest.mm` (OBJECTIVE-C) | Magnitude: 259.7 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 887), Variable Declarations (core_var_decl: 196), camelCase Names (design_camel_case: 122), Pointers & Addressing (pointers: 90)
- `dev/integration_tests/new_gallery/lib/demos/reference/motion_demo_fade_scale_transition.dart` (DART) | Magnitude: 33.06 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 124), UI Components (ui_framework: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Function Declarations (func_start: 10)
- `packages/flutter/test/widgets/view_test.dart` (DART) | Magnitude: 308.32 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 623), Test Assertions (test: 169), Structural Keywords (return/def/void/export) (structural_boundaries: 78), Variable Declarations (core_var_decl: 66)
- `packages/flutter/test/widgets/widget_span_test.dart` (DART) | Magnitude: 9.62 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Test Assertions (test: 14), Variable Declarations (core_var_decl: 12), Immutability (const/readonly/final) (immutability_locks: 9)
- `packages/flutter_tools/test/commands.shard/hermetic/flutter_web_platform_test.dart` (DART) | Magnitude: 50.08 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 135), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Server Response Boundaries (ssr_boundaries: 24), Variable Declarations (core_var_decl: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `examples/api/lib/material/list_tile/list_tile.selected.0.dart` (DART) | Magnitude: 14.94 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 9), UI Components (ui_framework: 9), Function Declarations (func_start: 6)
- `packages/flutter/test/painting/border_test.dart` (DART) | Magnitude: 81.84 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 477), Immutability (const/readonly/final) (immutability_locks: 125), Test Assertions (test: 118), Variable Declarations (core_var_decl: 59)
- `examples/api/lib/material/dialog/show_dialog.0.dart` (DART) | Magnitude: 16.1 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), UI Components (ui_framework: 14), Immutability (const/readonly/final) (immutability_locks: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9)
- `examples/api/lib/material/refresh_indicator/refresh_indicator.1.dart` (DART) | Magnitude: 17.48 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), UI Components (ui_framework: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Immutability (const/readonly/final) (immutability_locks: 10)
- `packages/flutter/lib/src/foundation/_capabilities_web.dart` (DART) | Magnitude: 6.54 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Function Declarations (func_start: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Defensive Checks (assert/try/guards) (safety: 2), Public / Exported Surface (api: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `packages/flutter_test/test/test_config/flutter_test_config.dart` (DART) | Magnitude: 8.48 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Async & Concurrency (concurrency: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Function Declarations (func_start: 2), Public / Exported Surface (api: 2)
- `engine/src/flutter/shell/platform/fuchsia/runtime/dart/utils/run_vmservice_object_tests.sh` (SHELL) | Magnitude: 9.94 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Short-Circuit Boolean Operators (short_circuit: 2), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 2), Process Exit, Eval & Shell Execution (high_risk_execution: 2)
- `engine/src/flutter/lib/web_ui/test/engine/semantics/semantics_helper_test.dart` (DART) | Magnitude: 54.38 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 152), Test Assertions (test: 45), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 32), Variable Declarations (core_var_decl: 26)
- `dev/integration_tests/android_views/lib/motion_event_diff.dart` (DART) | Magnitude: 81.14 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 131), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 42), Generics & Type Parameters (generics: 33), Variable Declarations (core_var_decl: 23)
- `dev/integration_tests/hybrid_android_views/lib/motion_event_diff.dart` (DART) | Magnitude: 81.02 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 130), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 42), Generics & Type Parameters (generics: 33), Variable Declarations (core_var_decl: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `examples/platform_view/ios/Runner/AppDelegate.m` (OBJECTIVE-C) | Magnitude: 18.7 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Explicit Casts & Conversions (explicit_casts: 7), State Mutation (state_mutation: 5), Variable Declarations (core_var_decl: 5)
- `engine/src/flutter/sky/tools/cp.py` (PYTHON) | Magnitude: 0.01 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 3), Branches & Conditionals (branch: 2)
- `packages/flutter/test/material/text_field_helper_text_test.dart` (DART) | Magnitude: 9.08 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Test Assertions (test: 9), Function Declarations (func_start: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `engine/src/flutter/impeller/entity/contents/circle_contents.cc` (CPP) | Magnitude: 26.82 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Calls & Signatures With Arguments (args: 10), Immutability (const/readonly/final) (immutability_locks: 10)
- `dev/integration_tests/ios_add2app_uiscene/native/AppDelegate-FlutterAppDelegate-FlutterEngine.swift` (SWIFT) | Magnitude: 2.24 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 6), Imports & Includes (import: 3), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `examples/multiple_windows/lib/app/main_window.dart` (DART) | Magnitude: 53.46 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 257), Structural Keywords (return/def/void/export) (structural_boundaries: 38), UI Components (ui_framework: 25), Function Declarations (func_start: 20)
- `dev/integration_tests/flutter_gallery/lib/gallery/themes.dart` (DART) | Magnitude: 7.22 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Immutability (const/readonly/final) (immutability_locks: 12), Variable Declarations (core_var_decl: 10)
- `packages/flutter/lib/src/rendering/wrap.dart` (DART) | Magnitude: 523.42 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 600), Documentation Blocks (doc: 180), Structural Keywords (return/def/void/export) (structural_boundaries: 119), Variable Declarations (core_var_decl: 117)
- `examples/multiple_windows/lib/app/dialog_window_edit_dialog.dart` (DART) | Magnitude: 70.08 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Defensive Checks (assert/try/guards) (safety: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 14)
- `engine/src/flutter/lib/web_ui/lib/src/engine/canvaskit/image_wasm_codecs.dart` (DART) | Magnitude: 41.54 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 85), Variable Declarations (core_var_decl: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Defensive Checks (assert/try/guards) (safety: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `engine/src/flutter/assets/native_assets_unittests.cc` (CPP) | Magnitude: 6.7 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Test Assertions (test: 10), Calls & Signatures With Arguments (args: 6), Variable Declarations (core_var_decl: 5)
- `engine/src/flutter/shell/platform/common/client_wrapper/method_call_unittests.cc` (CPP) | Magnitude: 2.38 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Test Assertions (test: 4), Imports & Includes (import: 4), Immutability (const/readonly/final) (immutability_locks: 2)
- `packages/flutter/lib/physics.dart` (DART) | Magnitude: 21.16 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 7), Imports & Includes (import: 7), Documentation Blocks (doc: 4)
- `engine/src/flutter/shell/platform/darwin/ios/framework/Headers/FlutterHeadlessDartRunner.h` (OBJECTIVE-C) | Magnitude: 9.84 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Explicit Casts & Conversions (explicit_casts: 13), Function Declarations (func_start: 6), Documentation Blocks (doc: 6), Imports & Includes (import: 5)
- `engine/src/flutter/shell/platform/common/path_utils.cc` (CPP) | Magnitude: 4.58 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Preprocessor Directives & Macros (macros: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), File & Network I/O (io: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `dev/manual_tests/lib/main.dart` (DART) | Magnitude: 2.58 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Function Declarations (func_start: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1)
- `engine/src/flutter/shell/platform/linux/fl_pointer_manager.h` (CPP) | Magnitude: 15.86 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Calls & Signatures With Arguments (args: 7), Documentation Blocks (doc: 6), Imports & Includes (import: 2)
- `engine/src/flutter/shell/common/variable_refresh_rate_display_unittests.cc` (CPP) | Magnitude: 9.4 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Test Assertions (test: 8), Explicit Casts & Conversions (explicit_casts: 8)
- `engine/src/flutter/shell/platform/windows/sequential_id_generator_unittests.cc` (CPP) | Magnitude: 5.74 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Test Assertions (test: 12), Immutability (const/readonly/final) (immutability_locks: 4), Variable Declarations (core_var_decl: 4)
- `packages/flutter/test/painting/image_cache_resize_test.dart` (DART) | Magnitude: 89.46 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 146), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Async & Concurrency (concurrency: 27), Test Assertions (test: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `engine/src/flutter/display_list/utils/dl_matrix_clip_tracker.cc` (CPP) | Magnitude: 292.42 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 320), Branches & Conditionals (branch: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 86), Immutability (const/readonly/final) (immutability_locks: 43)
- `examples/api/test/widgets/navigator_pop_handler/navigator_pop_handler.0_test.dart` (DART) | Magnitude: 87.34 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 104), Test Assertions (test: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Async & Concurrency (concurrency: 20)
- `engine/src/flutter/skwasm/library_skwasm_support.js` (JAVASCRIPT) | Magnitude: 321.94 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 370), Calls & Signatures With Arguments (args: 61), Closures & Lambdas (closures: 61), Function Declarations (func_start: 60)
- `dev/tools/localization/localizations_validator.dart` (DART) | Magnitude: 0.09 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 133), Variable Declarations (core_var_decl: 33), Documentation Blocks (doc: 29), Branches & Conditionals (branch: 25)
- `packages/flutter_localizations/lib/src/l10n/generated_cupertino_localizations.dart` (DART) | Magnitude: 6807.26 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11848), Structural Keywords (return/def/void/export) (structural_boundaries: 5277), Function Declarations (func_start: 5153), Variable Declarations (core_var_decl: 5035)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packages/flutter/test/rendering/localized_fonts_test.dart` (DART) | Magnitude: 64.36 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 237), UI Components (ui_framework: 34), Immutability (const/readonly/final) (immutability_locks: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 21)
- `packages/flutter/test/painting/_network_image_test_web.dart` (DART) | Magnitude: 533.52 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 600), Variable Declarations (core_var_decl: 121), Async & Concurrency (concurrency: 103), Test Assertions (test: 94)
- `dev/tools/gen_keycodes/lib/testing_key_codes_java_gen.dart` (DART) | Magnitude: 0.02 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Function Declarations (func_start: 6), Imports & Includes (import: 5)
- `examples/api/lib/material/date_picker/custom_calendar_date_picker.0.dart` (DART) | Magnitude: 53.76 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 103), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Function Declarations (func_start: 26), Calls & Signatures With Arguments (args: 21)
- `engine/src/flutter/fml/native_library.h` (CPP) | Magnitude: 10.48 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 13), Immutability (const/readonly/final) (immutability_locks: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `dev/integration_tests/flutter_gallery/test/drawer_test.dart` (DART) | Magnitude: 149.36 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 112), Test Assertions (test: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Function Declarations (func_start: 48)
- `engine/src/flutter/skia/BUILD.gn` (PYTHON) | Magnitude: 553.94 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 573), State Mutation (state_mutation: 264), Variable Declarations (core_var_decl: 167), snake_case Names (design_snake_case: 167)
- `dev/integration_tests/android_views/android/app/src/main/java/io/flutter/integration/androidviews/MainActivity.java` (JAVA) | Magnitude: 48.22 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Imports & Includes (import: 13), Branches & Conditionals (branch: 10)
- `engine/src/flutter/testing/skia_gold_client/test/release_version_test.dart` (DART) | Magnitude: 5.88 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Test Assertions (test: 27), Closures & Lambdas (closures: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 10)
- `engine/src/flutter/lib/web_ui/dev/felt` (SHELL) | Magnitude: 88.28 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 47), State Mutation (state_mutation: 21), Variable Declarations (core_var_decl: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `dev/integration_tests/new_gallery/lib/studies/reply/mailbox_body.dart` (DART) | Magnitude: 27.08 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 91), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Branches & Conditionals (branch: 11), UI Components (ui_framework: 10)
- `engine/src/flutter/impeller/renderer/shader_stage_compatibility_checker.h` (CPP) | Magnitude: 29.9 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Pointers & Addressing (pointers: 27), Documentation Blocks (doc: 25), Short-Circuit Boolean Operators (short_circuit: 10)
- `engine/src/flutter/impeller/tools/malioc_diff.py` (PYTHON) | Magnitude: 0.3 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 243), Variable Declarations (core_var_decl: 75), snake_case Names (design_snake_case: 72), State Mutation (state_mutation: 69)
- `dev/integration_tests/flutter_gallery/lib/demo/material/list_demo.dart` (DART) | Magnitude: 85.68 | Delta: **0.139** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 241), Defensive Checks (assert/try/guards) (safety: 32), Variable Declarations (core_var_decl: 29), UI Components (ui_framework: 23)
- `packages/flutter/lib/src/material/typography.dart` (DART) | Magnitude: 193.12 | Delta: **0.159** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1848), Documentation Blocks (doc: 224), Defensive Checks (assert/try/guards) (safety: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 34)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `engine/src/flutter/testing/dart/fragment_shader_test.dart` -> Churn: **61.36%** | Cog Load: 95.9705% | Debt: 0.0%
- `engine/src/flutter/impeller/entity/entity_unittests.cc` -> Churn: **59.97%** | Cog Load: 24.2394% | Debt: 87.6239%
- `packages/flutter_test/lib/src/binding.dart` -> Churn: **59.67%** | Cog Load: 40.121% | Debt: 99.3015%
- `engine/src/flutter/shell/platform/android/BUILD.gn` -> Churn: **57.13%** | Cog Load: 57.3377% | Debt: 7.9987%
- `engine/src/flutter/shell/platform/android/io/flutter/view/AccessibilityBridge.java` -> Churn: **56.76%** | Cog Load: 76.7689% | Debt: 11.0818%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `packages/flutter_localizations/lib/src/l10n/generated_material_localizations.dart` -> **Qun Cheng** (100.0% isolated ownership) | Magnitude: 17880.74
- `packages/flutter_localizations/lib/src/l10n/generated_cupertino_localizations.dart` -> **Qun Cheng** (100.0% isolated ownership) | Magnitude: 6807.26
- `packages/flutter/lib/src/material/theme_data.dart` -> **Bruno Leroux** (100.0% isolated ownership) | Magnitude: 3117.0
- `packages/flutter/test/material/date_picker_test.dart` -> **Victor Sanni** (100.0% isolated ownership) | Magnitude: 2542.42
- `packages/flutter/lib/src/rendering/paragraph.dart` -> **Alexander Dmitriev** (100.0% isolated ownership) | Magnitude: 2492.16

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/flutter/lib/src/widgets/localizations.dart` -> **Severity: 8.25** (Embedded: 0.1031 * Error Risk: 80.0%)
- `dev/integration_tests/channels/lib/src/basic_messaging.dart` -> **Severity: 7.937** (Embedded: 0.0992 * Error Risk: 80.0%)
- `packages/flutter/lib/src/material/tab_indicator.dart` -> **Severity: 7.738** (Embedded: 0.0967 * Error Risk: 80.0%)
- `packages/flutter/lib/src/widgets/drag_boundary.dart` -> **Severity: 7.726** (Embedded: 0.0966 * Error Risk: 80.0%)
- `packages/flutter/lib/src/widgets/will_pop_scope.dart` -> **Severity: 7.726** (Embedded: 0.0966 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `engine/src/flutter/fml/logging.h` -> **Severity: 958.6** (Blast Radius: 9.586 * Doc Risk: 100.0%)
- `engine/src/flutter/fml/logging.cc` -> **Severity: 868.4** (Blast Radius: 8.684 * Doc Risk: 100.0%)
- `engine/src/flutter/lib/web_ui/lib/src/engine/dom.dart` -> **Severity: 425.418** (Blast Radius: 4.67 * Doc Risk: 91.0959%)
- `engine/src/flutter/impeller/geometry/scalar.h` -> **Severity: 407.486** (Blast Radius: 4.393 * Doc Risk: 92.758%)
- `packages/flutter/lib/src/foundation/assertions.dart` -> **Severity: 262.627** (Blast Radius: 9.051 * Doc Risk: 29.0164%)

- **Mainframe skeleton completeness:** n/a (no channel has facts) (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: none.

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 2056 literal sites + 134 sites through wrappers = 2190
- **`memory_alloc`:** 3875 literal sites + 33 sites through wrappers = 3908
- **`panics_and_aborts`:** 3853 literal sites + 351 sites through wrappers = 4204

- `ProcessResultMatcher` (function, panics_and_aborts, primitive): 129 call sites in 31 files -- `packages/flutter_tools/test/integration.shard/test_utils.dart`
- `FakeFlutterTestRunner` (function, panics_and_aborts, primitive): 34 call sites in 1 files -- `packages/flutter_tools/test/commands.shard/hermetic/test_test.dart`
- `debugPrint` (function, debug_prints, primitive): 30 call sites in 1 files -- `packages/flutter_tools/test/integration.shard/transition_test_utils.dart`
- `ToolExit` (function, panics_and_aborts, primitive): 24 call sites in 8 files -- `engine/src/flutter/lib/web_ui/dev/exceptions.dart`
- `CannedProcess` (function, panics_and_aborts, primitive): 23 call sites in 6 files -- `engine/src/flutter/tools/engine_tool/test/src/utils.dart`
- `log_error` (function, debug_prints, primitive): 14 call sites in 1 files -- `engine/src/flutter/sky/tools/sky_utils.py`
- `_send` (function, debug_prints, primitive): 12 call sites in 1 files -- `packages/flutter_tools/tool/daemon_client.dart`
- `failure` (function, debug_prints, primitive): 9 call sites in 1 files -- `dev/customer_testing/lib/runner.dart`
- `exitWithError` (function, panics_and_aborts, primitive): 8 call sites in 5 files -- `dev/tools/localization/localizations_utils.dart`
- `_runString` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `dev/tools/android_driver_extensions/lib/src/backend/android/adb.dart`
- `_unsupported` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `packages/flutter/lib/src/painting/_web_image_info_io.dart`
- `rectsNotClose` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `engine/src/flutter/lib/web_ui/test/ui/canvas_test.dart`
*(+114 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 412979 call pairs -- scoped 32.4%, unique 0.5%, ambiguous 44.5%, external 22.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| dart | 258050 | 26.9% | 0.0% | 63.8% | 9.3% |
| cpp | 113491 | 46.1% | 0.5% | 11.9% | 41.5% |
| java | 18430 | 37.9% | 0.3% | 12.8% | 49.0% |
| objective-c | 16980 | 24.0% | 6.8% | 15.9% | 53.2% |
| python | 2228 | 16.0% | 0.0% | 3.0% | 81.0% |
| kotlin | 1752 | 25.6% | 2.3% | 11.1% | 61.0% |
| swift | 591 | 8.5% | 3.4% | 8.5% | 79.7% |
| ruby | 586 | 2.2% | 6.7% | 0.0% | 91.1% |
| shell | 429 | 17.2% | 4.4% | 0.0% | 78.3% |
| javascript | 320 | 24.7% | 0.0% | 3.8% | 71.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 7890 source files by call graph, 1548 headers by include count, 2798 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/flutter/lib/src/widgets/basic.dart` | 1524 (+195 possible) | 8077 | 2052 |
| `packages/flutter_test/lib/src/widget_tester.dart` | 1424 (+484 possible) | 1442 | 1462 |
| `packages/flutter/lib/src/material/app.dart` | 911 (+2 possible) | 5478 | 1061 |
| `packages/flutter/lib/src/material/scaffold.dart` | 874 (+2 possible) | 2728 | 439 |
| `packages/flutter/lib/src/widgets/container.dart` | 684 (+38 possible) | 2262 | 106 |

| Header | Files that include it |
|---|---|
| `engine/src/flutter/fml/macros.h` | 331 |
| `engine/src/flutter/fml/logging.h` | 308 |
| `engine/src/flutter/testing/testing.h` | 162 |
| `engine/src/flutter/impeller/core/formats.h` | 121 |
| `engine/src/flutter/shell/platform/embedder/embedder.h` | 102 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| androidx.annotation | 177 | 359 | 0 |
| glib | 172 | 2691 | 194 |
| android.content | 113 | 224 | 0 |
| android.view | 111 | 337 | 0 |
| org.junit | 91 | 386 | 0 |
| androidx.test | 82 | 123 | 0 |
| android.os | 80 | 123 | 0 |
| org.mockito | 71 | 436 | 0 |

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
