# ARCHITECTURAL_BRIEF: PowerToys
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/microsoft/PowerToys.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 4995 analyzed artifact(s), 444500 LOC.
- **Load-bearing artifact:** `src/common/ManagedCommon/Logger.cs` -- 270 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/modules/ZoomIt/ZoomIt/pch.h` -- pulls in 82 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/common/CalculatorEngineCommon/exprtk.hpp` at magnitude 19596.8 (structural weight, not risk).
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
| Total Artifacts | 7751 |
| Analyzed Artifacts (Scanned) | 4995 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2756 |
| Total LOC | 444500 |
| Volatility Index | 0.002 |
| % Scanned of codebase = | 64.4% |
| Dominant Lang | CSHARP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7735 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0684 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.0292 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 556 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CSHARP | 2980 | 249647 | 59.7% |
| CPP | 1265 | 180710 | 25.3% |
| MARKDOWN | 228 | 0 | 4.6% |
| XML | 186 | 428 | 3.7% |
| JSON | 107 | 3852 | 2.1% |
| JAVASCRIPT | 92 | 2404 | 1.8% |
| PLAINTEXT | 48 | 0 | 1.0% |
| MAKEFILE | 34 | 161 | 0.7% |
| POWERSHELL | 27 | 2892 | 0.5% |
| YAML | 14 | 916 | 0.3% |
| HTML | 4 | 206 | 0.1% |
| C | 4 | 598 | 0.1% |
| PYTHON | 4 | 2674 | 0.1% |
| BATCH | 2 | 12 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 1 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 2864 |
| utf-8 | bom | 2127 |
| utf-16-le | bom | 3 |
| cp1252 | cp1252-fallback | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 25%, Declarative / Non-Code 19%, State Mutators Files 17%, Encapsulated Accessors Files 9%, Large Core Modules (2) 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 4685 | 93.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 276 | 5.5% |
| Static: Minified & Vendor Opaque Mass | 34 | 0.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2756*

**Composition by Extension & Reason:**
- `.png`: 861x Excluded (Explicitly Denied Extension: '.png'), 3x Excluded (Explicitly Denied Extension: '.PNG')
- `.cs`: 403x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 30 exceeds 500 chars), 1x Excluded (Machine-Generated Source Code Signature: 1576 LOC)
- `.xaml`: 266x Unsupported Format (.xaml), 12x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 79 exceeds 500 chars)
- `.csproj`: 151x Unsupported Format (.csproj), 36x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 89 exceeds 500 chars)
- `.vcxproj`: 118x Unsupported Format (.vcxproj), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.resx`: 98x Unsupported Format (.resx), 23x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.filters`: 104x Unsupported Format (.filters), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rc`: 87x Unsupported Format (.rc), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ico`: 70x Excluded (Explicitly Denied Extension: '.ico')
- `.ps1`: 22x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 20x Excluded (ignored directory: build)
- `.manifest`: 40x Unsupported Format (.manifest), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 35x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (ignored directory: .vscode), 1x Excluded (Binary Format Detected)
- `.props`: 28x Unsupported Format (.props), 5x Excluded (Unsupported Extension: '.props'), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.wxs`: 33x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 11x Unsupported Format (.appxmanifest), 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 8x Unsupported Format (.undeterminable)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 12.8 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 90.1 | 27.8 | 43.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 25.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 7.9 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 6.4 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 7.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 34.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.7 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 4.9 | 0.7 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 5.8 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 53.8 | 90.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 8026 | 900 | 2 | `src/modules/ZoomIt/ZoomIt/PanoramaCapture.cpp` |
| cleanup | 881 | 340 | 0 | `src/common/CalculatorEngineCommon/exprtk.hpp` |
| guards | 46076 | 2923 | 22 | `src/common/CalculatorEngineCommon/exprtk.hpp` |
| danger | 2225 | 782 | 1 | `src/common/CalculatorEngineCommon/exprtk.hpp` |
| concurrency | 6500 | 697 | 2 | `src/modules/AdvancedPaste/UITest-AdvancedPaste/AdvancedPasteUITest.cs` |
| connectivity | 22579 | 3395 | 10 | `src/common/CalculatorEngineCommon/exprtk.hpp` |
| io | 1296 | 356 | 0 | `src/modules/ZoomIt/ZoomIt/PanoramaCapture.cpp` |
| crypto | 0 | 0 | 0 | - |
| ipc | 69 | 46 | 0 | `src/modules/AdvancedPaste/UITest-AdvancedPaste/AdvancedPasteUITest.cs` |
| time | 605 | 202 | 0 | `src/settings-ui/Settings.UI/SettingsXAML/Controls/Timeline/Timeline.xaml.cs` |
| serialization | 130 | 63 | 0 | `src/settings-ui/Settings.UI.UnitTests/ViewModelTests/PowerPreview.cs` |
| regex | 193 | 55 | 0 | `src/modules/cmdpal/ext/Microsoft.CmdPal.Ext.TimeDate/Helpers/TimeAndDateHelper.cs` |
| events | 2883 | 604 | 1 | `src/modules/MouseWithoutBorders/App/Form/frmMatrix.Designer.cs` |
| tests | 3792 | 213 | 0 | `src/modules/powerdisplay/PowerDisplay.Lib.UnitTests/MccsCapabilitiesParserTests.cs` |
| docs | 19087 | 994 | 9 | `src/modules/cmdpal/ext/Microsoft.CmdPal.Ext.WindowWalker/Helpers/NativeMethods.cs` |
| debt | 1406 | 288 | 0 | `src/modules/MouseUtils/CursorWrap/CursorWrapTests/analyze_test_results.py` |
| mutation | 104458 | 3107 | 50 | `src/modules/ZoomIt/ZoomIt/PanoramaCapture.cpp` |
| dead_code | 8549 | 2258 | 5 | `src/common/interop/Constants.cpp` |
| credential | 161 | 79 | 0 | `src/common/interop/shared_constants.h` |
| threat | 31 | 12 | 0 | `src/modules/cmdpal/Tests/Microsoft.CmdPal.Common.UnitTests/Text/PrecomputedFuzzyMatcherEmojiTests.cs` |
| ml_ai | 658 | 144 | 0 | `src/common/ManagedCommon/ColorFormatHelper.cs` |
| ui | 889 | 162 | 0 | `src/settings-ui/Settings.UI/ViewModels/DashboardViewModel.cs` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/modules/ZoomIt/ZoomIt/PanoramaCapture.cpp` (Hits: 44)
- `.github/skills/winmd-api-search/scripts/cache-generator/Program.cs` (Hits: 39)
- `src/settings-ui/Settings.UI.Library/SettingsBackupAndRestoreUtils.cs` (Hits: 33)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Logger.cs** (`src/common/ManagedCommon/Logger.cs`) — 270 inbound connections
2. **logger.h** (`src/common/logger/logger.h`) — 194 inbound connections
3. **CommandResult.cs** (`src/modules/cmdpal/extensionsdk/Microsoft.CommandPalette.Extensions.Toolkit/CommandResult.cs`) — 105 inbound connections
4. **winapi_error.h** (`src/common/utils/winapi_error.h`) — 82 inbound connections
5. **Thread.cs** (`src/modules/MouseWithoutBorders/App/Core/Thread.cs`) — 80 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **pch.h** (`src/modules/ZoomIt/ZoomIt/pch.h`) — 82 outbound dependencies
2. **pch.h** (`src/modules/cmdpal/Microsoft.Terminal.UI/pch.h`) — 52 outbound dependencies
3. **pch.h** (`src/modules/MeasureTool/MeasureToolCore/pch.h`) — 51 outbound dependencies
4. **CaptureFrameWait.h** (`src/modules/ZoomIt/ZoomIt/CaptureFrameWait.h`) — 50 outbound dependencies
5. **main.cpp** (`src/runner/main.cpp`) — 49 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `FindBestFrameShiftVerticalOnly` **(Many-Argument Workhorses)** (@ `src/modules/ZoomIt/ZoomIt/PanoramaCapture.cpp`) -> Impact: **2141.3** | LOC: 2011
- `RunPanoramaStitchSelfTest` **(I/O & Config Routines)** (@ `src/modules/ZoomIt/ZoomIt/PanoramaCapture.cpp`) -> Impact: **1735.3** | LOC: 6967
- `StitchPanoramaFrames` **(Many-Argument Workhorses)** (@ `src/modules/ZoomIt/ZoomIt/PanoramaCapture.cpp`) -> Impact: **1361.2** | LOC: 2783
- `BuildFixedOverlayMask` **(Many-Argument Workhorses)** (@ `src/modules/ZoomIt/ZoomIt/PanoramaCapture.cpp`) -> Impact: **730.9** | LOC: 817
- `MainWndProc` **(Many-Argument Workhorses)** (@ `src/modules/ZoomIt/ZoomIt/Zoomit.cpp`) -> Impact: **724.4** | LOC: 1340
  * *Intent:* //---------------------------------------------------------------------------- // // MainWndProc // //------------------------------------------------...
- `VideoRecordingSession::TrimDialogProc` **(Many-Argument Workhorses)** (@ `src/modules/ZoomIt/ZoomIt/VideoRecordingSession.cpp`) -> Impact: **521.3** | LOC: 1302
  * *Intent:* //---------------------------------------------------------------------------- // // VideoRecordingSession::TrimDialogProc // // Dialog procedure for ...
- `HandleShortcutRemapEvent` **(Many-Argument Workhorses)** (@ `src/modules/keyboardmanager/KeyboardManagerEngineLibrary/KeyboardEventHandlers.cpp`) -> Impact: **505.1** | LOC: 756
  * *Intent:* */ // Function to handle a shortcut remap
- `OptionsProc` **(Many-Argument Workhorses)** (@ `src/modules/ZoomIt/ZoomIt/Zoomit.cpp`) -> Impact: **461.1** | LOC: 860
  * *Intent:* //---------------------------------------------------------------------------- // // OptionsProc // //------------------------------------------------...
- `FindBestFrameShift` **(Many-Argument Workhorses)** (@ `src/modules/ZoomIt/ZoomIt/PanoramaCapture.cpp`) -> Impact: **428.1** | LOC: 482
- `LogStitchedBandDiagnostics` **(Many-Argument Workhorses)** (@ `src/modules/ZoomIt/ZoomIt/PanoramaCapture.cpp`) -> Impact: **336.0** | LOC: 304
  * *Intent:* // Detect visually dark stitched bands even when the canvas has no unwritten // gaps so we can correlate full-width artifacts with a specific frame ha...

*Function archetypes referenced above:*
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/modules/ZoomIt/ZoomIt` | 29 | 28085.96 | 25.11% | 12.66% |
| `src/common/CalculatorEngineCommon` | 11 | 19709.5 | 4.46% | 12.86% |
| `src/settings-ui/Settings.UI/ViewModels` | 43 | 7780.44 | 25.91% | 17.01% |
| `src/modules/cmdpal/Microsoft.CmdPal.UI.ViewModels` | 94 | 5992.99 | 19.41% | 28.03% |
| `src/modules/MouseWithoutBorders/App/Core` | 29 | 5245.18 | 39.15% | 21.81% |
| `src/settings-ui/Settings.UI.Library` | 153 | 4813.68 | 5.71% | 40.81% |
| `src/modules/fancyzones/FancyZonesLib` | 70 | 4681.4 | 16.96% | 30.21% |
| `src/modules/powerrename/lib` | 40 | 4525.82 | 22.22% | 17.97% |
| `src/modules/MouseWithoutBorders/App/Class` | 16 | 4061.86 | 44.82% | 27.75% |
| `src/modules/cmdpal/extensionsdk/Microsoft.CommandPalette.Extensions.Toolkit` | 74 | 3362.24 | 14.98% | 30.33% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/common/GPOWrapperProjection/GPOWrapper.cs` -> **100.0%** Exposure
- `src/common/UITestAutomation/Element/By.cs` -> **100.0%** Exposure
- `src/common/UITestAutomation/Element/Window.cs` -> **100.0%** Exposure
- `src/modules/AdvancedPaste/AdvancedPaste/Helpers/KernelExtensions.cs` -> **100.0%** Exposure
- `src/modules/PowerOCR/PowerOCR/Helpers/OSInterop.cs` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `.github/review-tools/Get-PrIncrementalChanges.ps1` -> **100.0%** Exposure
- `.github/skills/winmd-api-search/scripts/Invoke-WinMdQuery.ps1` -> **100.0%** Exposure
- `.github/skills/winmd-api-search/scripts/Update-WinMdCache.ps1` -> **100.0%** Exposure
- `src/PackageIdentity/BuildSparsePackage.ps1` -> **100.0%** Exposure
- `src/modules/MouseUtils/CursorWrap/CursorWrapTests/Capture-MonitorLayout.ps1` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/common/CalculatorEngineCommon/exprtk.hpp` -> **0** Orphaned Functions | **143** Duplicates
- `src/common/interop/Constants.cpp` -> **73** Orphaned Functions | **0** Duplicates
- `src/common/GPOWrapper/GPOWrapper.cpp` -> **72** Orphaned Functions | **0** Duplicates
- `src/modules/cmdpal/Tests/Microsoft.CommandPalette.Extensions.Toolkit.UnitTests/ListHelpersInPlaceUpdateTests.cs` -> **51** Orphaned Functions | **0** Duplicates
- `src/modules/keyboardmanager/KeyboardManagerEditorUI/Controls/UnifiedMappingControl.xaml.cs` -> **48** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `src/modules/cmdpal/Tests/Microsoft.CmdPal.Common.UnitTests/Services/Sanitizer/ErrorReportSanitizerTests.TestData.cs` -> **99.9891%** Exposure
- `src/modules/cmdpal/Microsoft.CmdPal.UI/Settings/InternalPage.SampleData.cs` -> **99.9735%** Exposure
- `src/modules/cmdpal/Tests/Microsoft.CmdPal.Common.UnitTests/Services/Sanitizer/SecretKeyValueRulesProviderTests.cs` -> **82.1257%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `205` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `18482` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/common/CalculatorEngineCommon/exprtk.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.57)
- **Top Global Matches:** file_cluster_4: 9.57, file_cluster_15: 11.346, file_cluster_16: 12.346
- **Magnitude:** 19596.8 | **LOC:** 46252 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **24**; blast radius 1.004; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.8%), Mutation Surface (formerly State Flux) (53.5%), Connectivity (formerly Api Exposure) (43.4%)
- **Documentation Coverage:** 78.8% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process` **(Many-Argument Workhorses)** (Impact: 189.1)
  * `parse_expression` **(Compute Cores)** (Impact: 175.3)
  * `parse_define_vector_statement` **(Compute Cores)** (Impact: 156.8)
  * `process` **(Many-Argument Workhorses)** (Impact: 152.1)
  * `process` **(Many-Argument Workhorses)** (Impact: 140.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 1307 instances
* *Manual Memory Allocation (weighted view):* 72
* *State Mutation (weighted view):* 4609
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5012`, Structural Keywords (return/def/void/export) `structural_boundaries: 12281`, Calls & Signatures With Arguments `args: 1450`, Function Declarations `func_start: 2034`, Class / Struct Declarations `class_start: 616`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 64`, State Mutation `state_mutation: 1995`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 143`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 403`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 191`, Immutability (const/readonly/final) `immutability_locks: 4951`, Resource Cleanup (close/free/dispose) `cleanup: 44`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.004
  * `Betweenness (structural):` 2.4e-05 | `Closeness (structural):` 0.012233
  * `Imports (Out-Degree: 1):` algorithm, cassert, cctype, cmath, cstdio, cstdlib, cstring, ctime...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `src/modules/ZoomIt/ZoomIt/PanoramaCapture.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.209)
- **Top Global Matches:** file_cluster_8: 9.209, file_cluster_6: 11.364, file_cluster_4: 19.103
- **Magnitude:** 15401.82 | **LOC:** 18014 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **15**; blast radius 0.3; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `FindBestFrameShiftVerticalOnly` **(Many-Argument Workhorses)** (Impact: 2141.3)
  * `RunPanoramaStitchSelfTest` **(I/O & Config Routines)** (Impact: 1735.3)
  * `StitchPanoramaFrames` **(Many-Argument Workhorses)** (Impact: 1361.2)
  * `BuildFixedOverlayMask` **(Many-Argument Workhorses)** (Impact: 730.9)
  * `FindBestFrameShift` **(Many-Argument Workhorses)** (Impact: 428.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 1854 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 6251
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2835`, Structural Keywords (return/def/void/export) `structural_boundaries: 484`, Calls & Signatures With Arguments `args: 607`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 2543`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 44`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 1998`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.3
  * `Betweenness (structural):` 4.5e-05 | `Closeness (structural):` 0.002202
  * `Imports (Out-Degree: 13):` PanoramaCapture.h, Utility.h, WindowsVersions.h, arm_neon.h, atomic, cmath, commctrl.h, emmintrin.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/modules/ZoomIt/ZoomIt/Zoomit.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.051)
- **Top Global Matches:** file_cluster_6: 7.051, file_cluster_4: 8.281, file_cluster_15: 16.076
- **Magnitude:** 6646.36 | **LOC:** 11756 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **22**; blast radius 0.201; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.3%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (79.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MainWndProc` **(Many-Argument Workhorses)** (Impact: 724.4)
    * *Intent:* //---------------------------------------------------------------------------- // // MainWndProc // ...
  * `OptionsProc` **(Many-Argument Workhorses)** (Impact: 461.1)
    * *Intent:* //---------------------------------------------------------------------------- // // OptionsProc // ...
  * `LiveZoomWndProc` **(Many-Argument Workhorses)** (Impact: 320.4)
    * *Intent:* //---------------------------------------------------------------------------- // // LiveZoomWndProc...
  * `wWinMain` **(Many-Argument Workhorses)** (Impact: 201.6)
    * *Intent:* //---------------------------------------------------------------------------- // // WinMain // //--...
  * `AdvancedBreakProc` **(Many-Argument Workhorses)** (Impact: 175.0)
    * *Intent:* //---------------------------------------------------------------------------- // // AdvancedBreakPr...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 710 instances
* *Async & Concurrency (weighted view):* 90
* *Manual Memory Allocation (weighted view):* 15
* *State Mutation (weighted view):* 2541
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1840`, Structural Keywords (return/def/void/export) `structural_boundaries: 393`, Calls & Signatures With Arguments `args: 855`, Function Declarations `func_start: 122`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 1121`, Commented-Out Code `dead_code: 46`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 100`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.201
  * `Betweenness (structural):` 7.7e-05 | `Closeness (structural):` 0.002226
  * `Imports (Out-Degree: 42):` trace.h, BreakTimer.h, GifRecordingSession.h, PanoramaCapture.h, Utility.h, WindowsVersions.h, ZoomItSettings.h, array...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/modules/ZoomIt/ZoomIt/VideoRecordingSession.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.916)
- **Top Global Matches:** file_cluster_6: 5.916, file_cluster_4: 10.02, file_cluster_8: 15.432
- **Magnitude:** 3079.02 | **LOC:** 5443 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 0.18; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.1%), Guard Balance (formerly Safety Score) (59.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `VideoRecordingSession::TrimDialogProc` **(Many-Argument Workhorses)** (Impact: 521.3)
    * *Intent:* //---------------------------------------------------------------------------- // // VideoRecordingS...
  * `TimelineSubclassProc` **(Many-Argument Workhorses)** (Impact: 253.7)
  * `StartPlaybackAsync` **(Many-Argument Workhorses)** (Impact: 143.6)
  * `LoadGifFrames` **(Many-Argument Workhorses)** (Impact: 105.6)
  * `UpdateVideoPreview` **(Many-Argument Workhorses)** (Impact: 93.0)
    * *Intent:* //---------------------------------------------------------------------------- // // Helper: Update ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 248 instances
* *Async & Concurrency (weighted view):* 87
* *State Mutation (weighted view):* 897
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 659`, Structural Keywords (return/def/void/export) `structural_boundaries: 362`, Calls & Signatures With Arguments `args: 273`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 401`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 32`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 80`, Locks & Synchronization `sync_locks: 33`, Immutability (const/readonly/final) `immutability_locks: 371`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.18
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.00175
  * `Imports (Out-Degree: 14):` CaptureFrameWait.h, Utility.h, VideoRecordingSession.h, cstdlib, filesystem, mmsystem.h, pch.h, shlwapi.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/modules/MouseUtils/CursorWrap/CursorWrapTests/WrapSimulator/wrap_simulator.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.767)
- **Top Global Matches:** file_cluster_4: 6.767, file_cluster_12: 10.748, file_cluster_6: 11.39
- **Magnitude:** 2327.3 | **LOC:** 2376 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 0.219; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (44.3%)
- **Documentation Coverage:** 9.7403% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_analyze_wrap_problem` **(Many-Argument Workhorses)** (Impact: 55.6)
    * *Intent:* """ Analyze why a wrap destination doesn't exist for a given edge range. This provides detailed diag...
  * `_show_segment_detail` **(Many-Argument Workhorses)** (Impact: 52.7)
    * *Intent:* """Show detailed information about a segment in a popup."""
  * `find_nearest_opposite_edge` **(Many-Argument Workhorses)** (Impact: 50.6)
  * `_update_info_panel` **(Many-Argument Workhorses)** (Impact: 45.4)
    * *Intent:* """Update the info panel with loaded data."""
  * `_draw_cursor_position` **(Many-Argument Workhorses)** (Impact: 35.6)
    * *Intent:* """Draw cursor position on canvas."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 423 instances
* *State Mutation (weighted view):* 1473
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 292`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 627`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 25`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 69`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.219
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0002
  * `Imports (Out-Degree: 0):` argparse, csv, dataclasses, enum, json, re, sys, tkinter...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/modules/registrypreview/RegistryPreviewUILib/Controls/HexBox/HexBox.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.624)
- **Top Global Matches:** file_cluster_4: 5.624, file_cluster_6: 10.436, file_cluster_16: 10.617
- **Magnitude:** 1645.96 | **LOC:** 2914 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 0.118; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.4%), Complexity Load (formerly Cognitive Load) (48.7%)
- **Documentation Coverage:** 77.6316% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Canvas_PaintSurface` **(Many-Argument Workhorses)** (Impact: 167.8)
  * `OnKeyDown` **(Compute Cores)** (Impact: 108.7)
    * *Intent:* /// <inheritdoc/>
  * `ReadFormattedData` **(I/O & Config Routines)** (Impact: 56.9)
  * `CalculateDataColumnCharWidth` **(I/O & Config Routines)** (Impact: 55.4)
  * `DrawSelectionGeometry` **(Many-Argument Workhorses)** (Impact: 47.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 215 instances
* *State Mutation (weighted view):* 719
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 389`, Structural Keywords (return/def/void/export) `structural_boundaries: 126`, Calls & Signatures With Arguments `args: 121`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 289`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 73`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Documentation Blocks `doc: 190`, Immutability (const/readonly/final) `immutability_locks: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Microsoft.UI, Microsoft.UI.Input, Microsoft.UI.Xaml, Microsoft.UI.Xaml.Controls, Microsoft.UI.Xaml.Controls.Primitives, Microsoft.UI.Xaml.Input, Microsoft.UI.Xaml.Media, RegistryPreviewUILib.HexBox.Library.EndianConvert...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/modules/MouseWithoutBorders/App/Class/SocketStuff.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.425)
- **Top Global Matches:** file_cluster_8: 6.425, file_cluster_6: 11.124, file_cluster_4: 19.685
- **Magnitude:** 1343.58 | **LOC:** 2131 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **19**; blast radius 0.358; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (58.8%), Guard Balance (formerly Safety Score) (56.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MainTCPRoutine` **(Many-Argument Workhorses)** (Impact: 125.2)
  * `UpdateTcpSockets` **(Many-Argument Workhorses)** (Impact: 84.4)
  * `SocketStuff` **(Many-Argument Workhorses)** (Impact: 76.3)
  * `StartNewTcpClient` **(Many-Argument Workhorses)** (Impact: 54.3)
  * `ClientThread` **(Compute Cores)** (Impact: 53.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 128 instances
* *Async & Concurrency (weighted view):* 43
* *State Mutation (weighted view):* 449
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 274`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 193`, Commented-Out Code `dead_code: 5`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 32`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 109`, Locks & Synchronization `sync_locks: 11`, Immutability (const/readonly/final) `immutability_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 27`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.358
  * `Betweenness (structural):` 4.2e-05 | `Closeness (structural):` 0.011574
  * `Imports (Out-Degree: 17):` MouseWithoutBorders.Core, MouseWithoutBorders.Core.Clipboard, MouseWithoutBorders.Core.Thread, MouseWithoutBorders.Exceptions, System, System.Collections.Concurrent, System.Collections.Generic, System.Diagnostics...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/modules/keyboardmanager/KeyboardManagerEngineLibrary/KeyboardEventHandlers.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.882)
- **Top Global Matches:** file_cluster_6: 5.882, file_cluster_4: 10.003, file_cluster_8: 15.485
- **Magnitude:** 1149.38 | **LOC:** 1805 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 0.124; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (61.8%), Guard Balance (formerly Safety Score) (57.4%)
- **Documentation Coverage:** 96.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HandleShortcutRemapEvent` **(Many-Argument Workhorses)** (Impact: 505.1)
    * *Intent:* */ // Function to handle a shortcut remap
  * `ShowProgram` **(Many-Argument Workhorses)** (Impact: 68.8)
  * `HandleSingleKeyRemapEvent` **(Many-Argument Workhorses)** (Impact: 62.4)
    * *Intent:* // Function to handle a single key remap
  * `CreateOrShowProcessForShortcut` **(Compute Cores)** (Impact: 35.9)
  * `ResetChordsIfNeeded` **(Many-Argument Workhorses)** (Impact: 32.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 65 instances
* *Async & Concurrency (weighted view):* 10
* *State Mutation (weighted view):* 221
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 272`, Structural Keywords (return/def/void/export) `structural_boundaries: 129`, Calls & Signatures With Arguments `args: 142`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 91`, Commented-Out Code `dead_code: 13`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.124
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000267
  * `Imports (Out-Degree: 14):` KeyboardEventHandlers.h, TlHelp32.h, chrono, shared_constants.h, elevation.h, future, trace.h, Helpers.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/modules/MouseWithoutBorders/App/Form/frmMatrix.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.025)
- **Top Global Matches:** file_cluster_16: 6.025, file_cluster_4: 7.893, file_cluster_15: 8.591
- **Magnitude:** 961.54 | **LOC:** 1238 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 0.125; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (98.6%), Mutation Surface (formerly State Flux) (95.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (78.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HelperTimer_Tick` **(Many-Argument Workhorses)** (Impact: 44.3)
  * `FrmMatrix_Load` **(Many-Argument Workhorses)** (Impact: 43.9)
  * `Form_DragOver` **(Many-Argument Workhorses)** (Impact: 29.7)
  * `ButtonOK_Click` **(Many-Argument Workhorses)** (Impact: 23.9)
  * `ShowUpdateMessage` **(I/O & Config Routines)** (Impact: 16.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 144 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 527
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 155`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 239`, Commented-Out Code `dead_code: 10`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.125
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000267
  * `Imports (Out-Degree: 13):` Microsoft.PowerToys.Telemetry, MouseWithoutBorders.Class, MouseWithoutBorders.Core, MouseWithoutBorders.Core.Clipboard, System, System.Diagnostics, System.Diagnostics.CodeAnalysis, System.Drawing...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/modules/MouseWithoutBorders/App/Core/Common.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.91)
- **Top Global Matches:** file_cluster_16: 5.91, file_cluster_15: 8.657, file_cluster_12: 8.696
- **Magnitude:** 908.62 | **LOC:** 1655 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **21**; blast radius 2.539; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.3%), Complexity Load (formerly Cognitive Load) (42.9%)
- **Documentation Coverage:** 98.3607% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SkSend` **(Many-Argument Workhorses)** (Impact: 50.9)
  * `HotkeyMatched` **(Stateful Encapsulated Methods)** (Impact: 26.7)
  * `ShowToolTip` **(Stateful Encapsulated Methods)** (Impact: 23.4)
  * `ExecuteAndTrace` **(Many-Argument Workhorses)** (Impact: 21.4)
  * `InvokeInFormThread` **(Many-Argument Workhorses)** (Impact: 20.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 72 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 49
* *State Mutation (weighted view):* 256
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 155`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 113`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 112`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 107`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Documentation Blocks `doc: 4`, Locks & Synchronization `sync_locks: 16`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.539
  * `Betweenness (structural):` 0.000549 | `Closeness (structural):` 0.014251
  * `Imports (Out-Degree: 19):` Microsoft.PowerToys.Settings.UI.Library, MouseWithoutBorders.Class, MouseWithoutBorders.Core.Clipboard, MouseWithoutBorders.Core.Thread, MouseWithoutBorders.Exceptions, System, System.Diagnostics, System.Diagnostics.CodeAnalysis...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `src/modules/ZoomIt/ZoomIt/DemoType.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.97)
- **Top Global Matches:** file_cluster_6: 5.97, file_cluster_4: 8.955, file_cluster_8: 16.334
- **Magnitude:** 882.4 | **LOC:** 1446 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.123; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (66.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DemoTypeHookProc` **(Many-Argument Workhorses)** (Impact: 83.2)
    * *Intent:* //---------------------------------------------------------------------------- // // DemoTypeHookPro...
  * `InjectByClipboard` **(Many-Argument Workhorses)** (Impact: 41.3)
    * *Intent:* //---------------------------------------------------------------------------- // // InjectByClipboa...
  * `StartDemoType` **(Many-Argument Workhorses)** (Impact: 31.4)
    * *Intent:* //---------------------------------------------------------------------------- // // StartDemoType /...
  * `HandleControlKeyword` **(I/O & Config Routines)** (Impact: 31.2)
    * *Intent:* //---------------------------------------------------------------------------- // // HandleControlKe...
  * `GetDemoTypeFile` **(Compute Cores)** (Impact: 30.9)
    * *Intent:* //---------------------------------------------------------------------------- // // GetDemoTypeFile...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 113 instances
* *Async & Concurrency (weighted view):* 63
* *State Mutation (weighted view):* 345
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 184`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 119`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Locks & Synchronization `sync_locks: 19`, Immutability (const/readonly/final) `immutability_locks: 31`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001742
  * `Imports (Out-Degree: 3):` DemoType.h, pch.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/settings-ui/Settings.UI/ViewModels/AdvancedPasteViewModel.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.398)
- **Top Global Matches:** file_cluster_16: 7.398, file_cluster_4: 8.181, file_cluster_15: 8.988
- **Magnitude:** 864.28 | **LOC:** 1485 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 0.118; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (46.3%), Complexity Load (formerly Cognitive Load) (31.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (26.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ShouldReplacePasteAIConfiguration` **(Defensive Guards)** (Impact: 97.2)
  * `OnCustomActionsCollectionChanged` **(Stateful Encapsulated Methods)** (Impact: 24.7)
  * `MigrateLegacyAIEnablement` **(I/O & Config Routines)** (Impact: 24.1)
  * `AdvancedPasteViewModel` **(Defensive Guards)** (Impact: 23.0)
  * `GetPasteAIEndpoint` **(Stateful Encapsulated Methods)** (Impact: 18.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 96 instances
* *State Mutation (weighted view):* 315
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 224`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 113`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 123`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 203`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` Microsoft.PowerToys.Settings.UI.Helpers, Microsoft.PowerToys.Settings.UI.Library, Microsoft.PowerToys.Settings.UI.Library.Helpers, Microsoft.PowerToys.Settings.UI.Library.Interfaces, Microsoft.PowerToys.Settings.UI.Library.Utilities, Microsoft.PowerToys.Settings.UI.SerializationContext, Microsoft.UI.Dispatching, Microsoft.Win32...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/modules/ShortcutGuide/ShortcutGuide/overlay_window.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.796)
- **Top Global Matches:** file_cluster_4: 5.796, file_cluster_6: 9.866, file_cluster_15: 11.378
- **Magnitude:** 857.24 | **LOC:** 948 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 0.137; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `D2DOverlayWindow::render` **(Compute Cores)** (Impact: 122.4)
  * `D2DOverlayWindow::show` **(Many-Argument Workhorses)** (Impact: 36.2)
  * `get_window_state` **(Compute Cores)** (Impact: 30.8)
  * `render_arrow` **(Many-Argument Workhorses)** (Impact: 28.3)
  * `D2DOverlaySVG::get_thumbnail_rect_and_scale` **(Many-Argument Workhorses)** (Impact: 18.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 141 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 490
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 133`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 31`
* *Risk/State:* State Mutation `state_mutation: 208`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* Async & Concurrency `concurrency: 2`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Locks & Synchronization `sync_locks: 12`, Immutability (const/readonly/final) `immutability_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.000753
  * `Imports (Out-Degree: 22):` resource.h, monitors.h, MsWindowsSettings.h, resources.h, window.h, overlay_window.h, pch.h, shortcut_guide.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/modules/MouseWithoutBorders/App/Form/frmScreen.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.351)
- **Top Global Matches:** file_cluster_4: 6.351, file_cluster_6: 10.277, file_cluster_16: 10.927
- **Magnitude:** 839.58 | **LOC:** 1227 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.152; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (95.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HelperTimer_Tick` **(Many-Argument Workhorses)** (Impact: 151.5)
  * `WndProc` **(I/O & Config Routines)** (Impact: 47.7)
    * *Intent:* // private bool checkClipboard = false;
  * `PaintMyNameOnDesktop` **(I/O & Config Routines)** (Impact: 26.6)
  * `ShowMessageOnLogonDesktop` **(Stateful Encapsulated Methods)** (Impact: 21.1)
  * `FrmScreen_Load` **(Many-Argument Workhorses)** (Impact: 19.9)
    * *Intent:* // We dont do something heavy in our timer
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 105 instances
* *Async & Concurrency (weighted view):* 14
* *State Mutation (weighted view):* 371
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 168`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 161`, Commented-Out Code `dead_code: 18`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.152
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.0002
  * `Imports (Out-Degree: 20):` Microsoft.PowerToys.Telemetry, MouseWithoutBorders.Class, MouseWithoutBorders.Core, MouseWithoutBorders.Properties, System, System.ComponentModel, System.Diagnostics, System.Diagnostics.CodeAnalysis...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/settings-ui/Settings.UI/SettingsXAML/Views/AdvancedPastePage.xaml.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.022)
- **Top Global Matches:** file_cluster_16: 6.022, file_cluster_15: 8.232, file_cluster_12: 8.856
- **Magnitude:** 806.06 | **LOC:** 1168 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.118; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (59.4%), Complexity Load (formerly Cognitive Load) (56.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `UpdatePasteAIUIVisibility` **(I/O & Config Routines)** (Impact: 28.9)
  * `RestoreFoundrySelection` **(Defensive Guards)** (Impact: 24.0)
  * `PasteAIProviderConfigurationDialog_PrimaryButtonClick` **(Defensive Guards)** (Impact: 22.8)
  * `FoundryLocalPicker_SelectionChanged` **(Stateful Encapsulated Methods)** (Impact: 19.0)
  * `ProviderMenuFlyoutItem_Click` **(Stateful Encapsulated Methods)** (Impact: 17.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 87 instances
* *Async & Concurrency (weighted view):* 73
* *State Mutation (weighted view):* 317
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 163`, Structural Keywords (return/def/void/export) `structural_boundaries: 138`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 143`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 120`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` LanguageModelProvider, Microsoft.PowerToys.Settings.UI.Controls, Microsoft.PowerToys.Settings.UI.Helpers, Microsoft.PowerToys.Settings.UI.Library, Microsoft.PowerToys.Settings.UI.ViewModels, Microsoft.UI.Xaml, Microsoft.UI.Xaml.Controls, Microsoft.UI.Xaml.Media...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/modules/powerrename/lib/Helpers.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.235)
- **Top Global Matches:** file_cluster_4: 5.235, file_cluster_6: 8.673, file_cluster_15: 11.942
- **Magnitude:** 802.2 | **LOC:** 927 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **10**; blast radius 0.298; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.1%), Guard Balance (formerly Safety Score) (67.1%), Debt Markers (formerly Tech Debt) (37.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetTransformedFileName` **(Many-Argument Workhorses)** (Impact: 198.7)
  * `GetEnumeratedFileName` **(Many-Argument Workhorses)** (Impact: 135.1)
  * `GetMetadataFileName` **(Many-Argument Workhorses)** (Impact: 37.7)
  * `GetDatedFileName` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `isMetadataUsed` **(Many-Argument Workhorses)** (Impact: 21.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 76 instances
* *State Mutation (weighted view):* 272
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 148`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 120`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 10`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.298
  * `Betweenness (structural):` 2.4e-05 | `Closeness (structural):` 0.002799
  * `Imports (Out-Degree: 5):` Helpers.h, MetadataTypes.h, ShlGuid.h, algorithm, cstring, filesystem, pch.h, regex...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/modules/MouseWithoutBorders/App/Core/MachineStuff.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.212)
- **Top Global Matches:** file_cluster_6: 8.212, file_cluster_8: 8.317, file_cluster_4: 16.562
- **Magnitude:** 801.72 | **LOC:** 1123 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **9**; blast radius 0.764; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.9%), Complexity Load (formerly Cognitive Load) (61.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MoveRight` **(Many-Argument Workhorses)** (Impact: 90.1)
  * `MoveLeft` **(Many-Argument Workhorses)** (Impact: 83.3)
  * `MoveToMyNeighbourIfNeeded` **(Compute Cores)** (Impact: 62.3)
  * `MoveToMyNeighbourIfNeeded` **(Many-Argument Workhorses)** (Impact: 54.0)
    * *Intent:* /* Let's say we have 3 machines A, B, and C. A is the controller machine. * (x, y) is the current Mo...
  * `MoveUp` **(Compute Cores)** (Impact: 53.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 77 instances
* *State Mutation (weighted view):* 241
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 210`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 87`, Commented-Out Code `dead_code: 5`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.764
  * `Betweenness (structural):` 3.4e-05 | `Closeness (structural):` 0.011638
  * `Imports (Out-Degree: 9):` Microsoft.PowerToys.Telemetry, MouseWithoutBorders.Class, System, System.Diagnostics, System.Diagnostics.CodeAnalysis, System.Drawing, System.Linq, System.Threading...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `src/modules/powerrename/lib/WICMetadataExtractor.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.253)
- **Top Global Matches:** file_cluster_8: 6.253, file_cluster_6: 15.841, file_cluster_3: 21.418
- **Magnitude:** 795.62 | **LOC:** 1116 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 0.179; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (62.5%), Complexity Load (formerly Cognitive Load) (59.8%), Debt Markers (formerly Tech Debt) (43.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WICMetadataExtractor::ReadDouble` **(Many-Argument Workhorses)** (Impact: 94.6)
  * `ParseIso8601DateTime` **(Compute Cores)** (Impact: 80.8)
  * `ValidateAndBuildSystemTime` **(Many-Argument Workhorses)** (Impact: 49.5)
  * `WICMetadataExtractor::ExtractAllEXIFFields` **(Many-Argument Workhorses)** (Impact: 43.2)
  * `WICMetadataExtractor::ReadDateTime` **(Compute Cores)** (Impact: 36.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 72 instances
* *State Mutation (weighted view):* 250
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 196`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 25`
* *Risk/State:* State Mutation `state_mutation: 106`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Async & Concurrency `concurrency: 2`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 113`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.179
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.001763
  * `Imports (Out-Degree: 6):` MetadataFormatHelper.h, WICMetadataExtractor.h, algorithm, comdef.h, cwctype, iomanip, pch.h, shlwapi.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/modules/registrypreview/RegistryPreviewUILib/RegistryPreviewMainPage.Utilities.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.446)
- **Top Global Matches:** file_cluster_4: 5.446, file_cluster_6: 10.318, file_cluster_16: 10.323
- **Magnitude:** 774.88 | **LOC:** 1198 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **16**; blast radius 0.42; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (89.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.9%)
- **Documentation Coverage:** 11.5385% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ParseRegistryFile` **(Many-Argument Workhorses)** (Impact: 165.2)
    * *Intent:* /// <summary> /// Parses the text that is passed in, which should be the same text that's in editor ...
  * `AddTextToTree` **(Many-Argument Workhorses)** (Impact: 37.8)
    * *Intent:* /// <summary> /// Helper method that creates a new TreeView node, attaches it to a parent if any, an...
  * `HandleDirtyClosing` **(Many-Argument Workhorses)** (Impact: 30.1)
    * *Intent:* /// <summary> /// Wrapper method that shows a Save/Don't Save/Cancel message box, parented by the ma...
  * `SetValueToolTip` **(Stateful Encapsulated Methods)** (Impact: 18.1)
    * *Intent:* /// <summary> /// Loads a string for a given Value's image in the grid, based off the current type a...
  * `GetFolderToolTip` **(Stateful Encapsulated Methods)** (Impact: 12.2)
    * *Intent:* /// <summary> /// Loads and returns a string for a given Key's image in the tree, based off the curr...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 103 instances
* *Async & Concurrency (weighted view):* 44
* *State Mutation (weighted view):* 361
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 167`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 155`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 73`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.42
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.0006
  * `Imports (Out-Degree: 5):` Microsoft.UI.Input, Microsoft.UI.Xaml, Microsoft.UI.Xaml.Controls, System, System.Collections, System.Collections.Generic, System.Diagnostics, System.Globalization...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/modules/MouseUtils/CursorWrap/CursorWrapTests/monitor_layout_tests.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.005)
- **Top Global Matches:** file_cluster_5: 8.005, file_cluster_12: 8.366, file_cluster_4: 10.086
- **Magnitude:** 763.9 | **LOC:** 893 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.118; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (38.8%)
- **Documentation Coverage:** 23.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_print_layout_diagram` **(Many-Argument Workhorses)** (Impact: 58.0)
    * *Intent:* """Print a text-based diagram of the monitor layout"""
  * `_run_test_config` **(Many-Argument Workhorses)** (Impact: 33.7)
  * `_is_outer_edge` **(Stateful Encapsulated Methods)** (Impact: 17.4)
    * *Intent:* """ Determine if an edge is "outer" (can wrap) Rules: 1. If edge has an adjacent opposite edge (with...
  * `_get_test_points_on_edge` **(Stateful Encapsulated Methods)** (Impact: 17.0)
  * `_wrap_from_edge` **(Stateful Encapsulated Methods)** (Impact: 16.7)
    * *Intent:* """Calculate wrap destination from an outer edge"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 120 instances
* *State Mutation (weighted view):* 401
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 161`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 22`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 37`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` argparse, dataclasses, enum, json, sys, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/modules/cmdpal/extensionsdk/Microsoft.CommandPalette.Extensions.Toolkit/FuzzyStringMatcher.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.259)
- **Top Global Matches:** file_cluster_4: 6.259, file_cluster_16: 7.832, file_cluster_15: 9.017
- **Magnitude:** 751.18 | **LOC:** 1095 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **5**; blast radius 2.423; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.2%), Complexity Load (formerly Cognitive Load) (44.9%)
- **Documentation Coverage:** 90.1639% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ScoreNonContiguousWithPositions` **(Many-Argument Workhorses)** (Impact: 67.3)
    * *Intent:* // ============================================================ // Non-contiguous matching (with pos...
  * `ScoreBestVariantWithPositions` **(Many-Argument Workhorses)** (Impact: 44.3)
  * `ScoreNonContiguous` **(Many-Argument Workhorses)** (Impact: 38.6)
    * *Intent:* // ============================================================ // Non-contiguous matching (score on...
  * `ScoreContiguous` **(Many-Argument Workhorses)** (Impact: 24.9)
    * *Intent:* // ============================================================ // Contiguous matching // ==========...
  * `FoldForComparison` **(Compute Cores)** (Impact: 23.6)
    * *Intent:* /// <summary> /// Creates a folded string for fast equality comparisons: /// - ALWAYS normalizes sla...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 79 instances
* *State Mutation (weighted view):* 247
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 215`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* State Mutation `state_mutation: 89`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 21`, Immutability (const/readonly/final) `immutability_locks: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.423
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006496
  * `Imports (Out-Degree: 0):` System.Buffers, System.Globalization, System.Runtime.CompilerServices, System.Text, ToolGood.Words.Pinyin
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `src/modules/cmdpal/Microsoft.CmdPal.UI/ExtViews/ListPage.xaml.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.38)
- **Top Global Matches:** file_cluster_4: 6.38, file_cluster_16: 9.559, file_cluster_15: 10.963
- **Magnitude:** 737.88 | **LOC:** 1231 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 62.5%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 0.118; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (77.9%), Guard Balance (formerly Safety Score) (54.4%), Complexity Load (formerly Cognitive Load) (41.5%)
- **Documentation Coverage:** 90.566% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TrySetSelectionAfterUpdate` **(Many-Argument Workhorses)** (Impact: 59.1)
    * *Intent:* /// <summary> /// Applies selection after an items update. Returns false if ItemView.Items /// is no...
  * `HandleGridArrowNavigation` **(Compute Cores)** (Impact: 51.5)
    * *Intent:* // Find a logical neighbor in the requested direction using containers' positions.
  * `CalculateTargetIndexPageUpDownScrollTo` **(Compute Cores)** (Impact: 36.1)
    * *Intent:* /// <summary> /// Calculates the item index to target when performing a page up or page down /// nav...
  * `Items_PreviewKeyDown` **(Stateful Encapsulated Methods)** (Impact: 20.4)
  * `Items_ItemClick` **(Stateful Encapsulated Methods)** (Impact: 15.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 86 instances
* *Api Near Db Sink:* 2 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 271
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 180`, Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 99`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 91`, Documentation Blocks `doc: 30`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` CommunityToolkit.Mvvm.Messaging, ManagedCommon, Microsoft.CmdPal.UI.Helpers, Microsoft.CmdPal.UI.Messages, Microsoft.CmdPal.UI.ViewModels, Microsoft.CmdPal.UI.ViewModels.Commands, Microsoft.CmdPal.UI.ViewModels.Messages, Microsoft.CmdPal.UI.ViewModels.Services...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/modules/powerrename/lib/PowerRenameManager.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.928)
- **Top Global Matches:** file_cluster_15: 5.928, file_cluster_11: 7.672, file_cluster_12: 7.706
- **Magnitude:** 705.18 | **LOC:** 1207 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 0.168; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (67.0%), Guard Balance (formerly Safety Score) (64.1%), Complexity Load (formerly Cognitive Load) (47.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CPowerRenameManager::s_fileOpWorkerThread` **(Compute Cores)** (Impact: 38.5)
  * `CPowerRenameManager::_WndProc` **(Many-Argument Workhorses)** (Impact: 35.7)
  * `CPowerRenameManager::_PerformFileOperation` **(I/O & Config Routines)** (Impact: 13.7)
  * `CPowerRenameManager::UpdateChildrenPath` **(Compute Cores)** (Impact: 12.2)
  * `CPowerRenameManager::SetVisible` **(I/O & Config Routines)** (Impact: 12.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 84 instances
* *State Mutation (weighted view):* 281
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 137`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 113`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 64`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Locks & Synchronization `sync_locks: 20`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.168
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.0009
  * `Imports (Out-Degree: 10):` PowerRenameManager.h, PowerRenameRegEx.h, Renaming.h, algorithm, cstring, helpers.h, pch.h, shlobj.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/modules/MouseUtils/CursorWrap/MonitorTopology.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.042)
- **Top Global Matches:** file_cluster_8: 6.042, file_cluster_6: 13.707, file_cluster_4: 22.36
- **Magnitude:** 693.08 | **LOC:** 827 | **CtrlFlow:** 30.0% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.136; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.8%), Guard Balance (formerly Safety Score) (68.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MonitorTopology::IsOnOuterEdge` **(Many-Argument Workhorses)** (Impact: 96.9)
  * `MonitorTopology::FindNearestOppositeEdge` **(Many-Argument Workhorses)** (Impact: 64.0)
  * `MonitorTopology::GetWrapDestination` **(Many-Argument Workhorses)** (Impact: 50.4)
  * `MonitorTopology::PrioritizeEdgeByDirection` **(Compute Cores)** (Impact: 48.4)
  * `MonitorTopology::FindOppositeOuterEdge` **(Compute Cores)** (Impact: 38.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 74 instances
* *State Mutation (weighted view):* 258
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 150`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 110`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Imports & Includes `import: 6`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 44`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.136
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000267
  * `Imports (Out-Degree: 6):` logger.h, CursorWrapCore.h, MonitorTopology.h, algorithm, cmath, pch.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/modules/keyboardmanager/KeyboardManagerEditorLibraryWrapper/KeyboardManagerEditorLibraryWrapper.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.988)
- **Top Global Matches:** file_cluster_4: 7.988, file_cluster_12: 10.041, file_cluster_7: 11.922
- **Magnitude:** 671.48 | **LOC:** 752 | **CtrlFlow:** 24.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.118; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.8%), Debt Markers (formerly Tech Debt) (81.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetShortcutRemapByType` **(Many-Argument Workhorses)** (Impact: 138.4)
  * `GetShortcutRemapCountByType` **(Many-Argument Workhorses)** (Impact: 67.2)
  * `AddShortcutRemap` **(Many-Argument Workhorses)** (Impact: 55.0)
  * `GetShortcutRemap` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `DeleteShortcutRemap` **(Many-Argument Workhorses)** (Impact: 20.4)
    * *Intent:* // Function to delete a shortcut remapping
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 250
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 130`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 104`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* Imports & Includes `import: 11`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` KeyboardManagerEditorLibraryWrapper.h, algorithm, keyboard_layout.h, logger_helper.h, cstring, KeyboardManagerEditor.h, EditorHelpers.h, memory...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/modules/cmdpal/ext/Microsoft.CmdPal.Ext.ClipboardHistory/Helpers/Analyzers/ImageMetadataAnalyzer.cs` (CSHARP) | Magnitude: 12.7 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 5)
- `src/modules/previewpane/UnitTests-GcodePreviewHandler/GcodePreviewHandlerTest.cs` (CSHARP) | Magnitude: 17.58 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Test Assertions (test: 10), Imports & Includes (import: 9)
- `src/modules/imageresizer/ui/Utilities/CodecHelper.cs` (CSHARP) | Magnitude: 23.5 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Documentation Blocks (doc: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 10)
- `src/modules/MouseUtils/MouseJump.Common/NativeMethods/Core/LPPOINT.cs` (CSHARP) | Magnitude: 26.28 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Public / Exported Surface (api: 12), Calls & Signatures With Arguments (args: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8)
- `src/modules/cmdpal/Microsoft.CmdPal.UI.ViewModels/SettingsModel.cs` (CSHARP) | Magnitude: 65.6 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Immutability (const/readonly/final) (immutability_locks: 48), Public / Exported Surface (api: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `src/settings-ui/Settings.UI.Library/CursorWrapSettings.cs` (CSHARP) | Magnitude: 39.62 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 10), State Mutation (state_mutation: 9)
- `src/modules/cmdpal/ext/SamplePagesExtension/EvilSamplesPage.cs` (CSHARP) | Magnitude: 230.3 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 369), Variable Declarations (core_var_decl: 165), PascalCase Names (design_pascal_case: 143), State Mutation (state_mutation: 97)
- `src/settings-ui/Settings.UI.Library/MouseHighlighterSettings.cs` (CSHARP) | Magnitude: 33.56 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 9), Public / Exported Surface (api: 8)
- `src/modules/powerdisplay/PowerDisplay/Helpers/NativeEventWaiter.cs` (CSHARP) | Magnitude: 22.52 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Documentation Blocks (doc: 10), Variable Declarations (core_var_decl: 5)
- `src/dsc/PowerToys.Settings.DSC.Schema.Generator/DocumentationGeneration.cs` (CSHARP) | Magnitude: 37.38 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 15), Private Scope (private/static/_name) (encapsulation: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `src/modules/NewPlus/NewShellExtensionContextMenu/settings.cpp` (CPP) | Magnitude: 88.44 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 141), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Function Declarations (func_start: 21), Unreferenced Definitions (unreferenced_by_name: 20)
- `src/modules/Workspaces/WorkspacesLib/Result.h` (CPP) | Magnitude: 27.38 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Immutability (const/readonly/final) (immutability_locks: 16), Function Declarations (func_start: 12)
- `src/modules/cmdpal/ext/Microsoft.CmdPal.Ext.WindowWalker/Commands/EndTaskCommand.cs` (CSHARP) | Magnitude: 22.04 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 7), Documentation Blocks (doc: 5)
- `src/settings-ui/Settings.UI.Library/MouseWithoutBordersProperties.cs` (CSHARP) | Magnitude: 91.92 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 146), Public / Exported Surface (api: 50), Decorators, Annotations & Attributes (decorators: 48), Variable Declarations (core_var_decl: 41)
- `src/modules/fancyzones/editor/FancyZonesEditor/Models/LayoutHotkeysModel.cs` (CSHARP) | Magnitude: 50.02 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Branches & Conditionals (branch: 11), Public / Exported Surface (api: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/modules/peek/Peek.FilePreviewer/Previewers/MediaPreviewer/VideoPreviewer.cs` (CSHARP) | Magnitude: 113.12 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 121), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Async & Concurrency (concurrency: 22), Variable Declarations (core_var_decl: 21)
- `src/modules/cmdpal/ext/Microsoft.CmdPal.Ext.WindowsSettings/Commands/OpenSettingsCommand.cs` (CSHARP) | Magnitude: 28.66 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Imports & Includes (import: 14), Variable Declarations (core_var_decl: 13)
- `src/modules/cmdpal/Tests/Microsoft.CmdPal.Ext.Bookmarks.UnitTests/PlaceholderParserTests.cs` (CSHARP) | Magnitude: 40.22 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 131), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Test Assertions (test: 24), Calls & Signatures With Arguments (args: 17)
- `src/modules/AdvancedPaste/AdvancedPaste.UnitTests/ServicesTests/AIServiceBatchIntegrationTests.cs` (CSHARP) | Magnitude: 71.88 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 106), Structural Keywords (return/def/void/export) (structural_boundaries: 62), Async & Concurrency (concurrency: 24), Variable Declarations (core_var_decl: 23)
- `src/settings-ui/Settings.UI/SettingsXAML/Controls/TitleBar/TitleBar.Properties.cs` (CSHARP) | Magnitude: 51.48 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Documentation Blocks (doc: 73), Variable Declarations (core_var_decl: 33), Calls & Signatures With Arguments (args: 29)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `src/modules/PowerOCR/PowerOCR/Settings/UserSettings.cs` (CSHARP) | Magnitude: 41.74 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Variable Declarations (core_var_decl: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 17), State Mutation (state_mutation: 10)
- `src/modules/cmdpal/ext/Microsoft.CmdPal.Ext.Shell/ShellCommandsProvider.cs` (CSHARP) | Magnitude: 21.36 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Variable Declarations (core_var_decl: 13), State Mutation (state_mutation: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 8)
- `src/modules/AdvancedPaste/AdvancedPaste/Models/AIServiceUsage.cs` (CSHARP) | Magnitude: 8.1 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Calls & Signatures With Arguments (args: 5), Public / Exported Surface (api: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `src/modules/AdvancedPaste/AdvancedPaste/Models/PasteFormatMetadataAttribute.cs` (CSHARP) | Magnitude: 25.3 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 10), Immutability (const/readonly/final) (immutability_locks: 9), Space Indentation (indent_spaces: 9)
- `src/modules/cmdpal/extensionsdk/Microsoft.CommandPalette.Extensions.Toolkit/Filters.cs` (CSHARP) | Magnitude: 5.22 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2), Space Indentation (indent_spaces: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/modules/MouseUtils/FindMyMouse/trace.cpp` (CPP) | Magnitude: 4.32 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Calls & Signatures With Arguments (args: 6), Imports & Includes (import: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `src/modules/keyboardmanager/dll/trace.cpp` (CPP) | Magnitude: 4.32 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Calls & Signatures With Arguments (args: 6), Imports & Includes (import: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `src/modules/previewpane/MonacoPreviewHandler/FileHandler.cs` (CSHARP) | Magnitude: 15.24 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Documentation Blocks (doc: 5), Branches & Conditionals (branch: 4)
- `src/modules/MouseUtils/CursorWrap/CursorWrapTests/CursorLog/CursorLog/CursorLog.cpp` (CPP) | Magnitude: 84.62 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 115), Branches & Conditionals (branch: 18), Variable Declarations (core_var_decl: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 12)
- `src/modules/ShortcutGuide/ShortcutGuide/trace.cpp` (CPP) | Magnitude: 5.2 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Calls & Signatures With Arguments (args: 7), Imports & Includes (import: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/modules/MouseWithoutBorders/App/Form/frmMouseCursor.Designer.cs` (CSHARP) | Magnitude: 24.92 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), State Mutation (state_mutation: 18), Documentation Blocks (doc: 11), Event Channels (emit/subscribe/poll) (events: 3)
- `src/settings-ui/Settings.UI/Helpers/HotkeyConflictIgnoreHelper.cs` (CSHARP) | Magnitude: 57.74 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 152), Documentation Blocks (doc: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Defensive Checks (assert/try/guards) (safety: 13)
- `src/modules/AdvancedPaste/AdvancedPaste/Helpers/OcrHelpers.cs` (CSHARP) | Magnitude: 24.92 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 8), Variable Declarations (core_var_decl: 7)
- `src/modules/MouseUtils/MouseJumpUI/MainForm.Designer.cs` (CSHARP) | Magnitude: 41.32 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), State Mutation (state_mutation: 33), Variable Declarations (core_var_decl: 15), PascalCase Names (design_pascal_case: 12)
- `src/modules/colorPicker/ColorPickerUI/Settings/SettingItem`1.cs` (CSHARP) | Magnitude: 10.38 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/modules/awake/AwakeModuleInterface/AwakeConstants.h` (CPP) | Magnitude: 12.6 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Imports & Includes (import: 1), Immutability (const/readonly/final) (immutability_locks: 1), Space Indentation (indent_spaces: 1)
- `src/modules/poweraccent/PowerAccentModuleInterface/PowerAccentConstants.h` (CPP) | Magnitude: 12.6 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Imports & Includes (import: 1), Immutability (const/readonly/final) (immutability_locks: 1), Space Indentation (indent_spaces: 1)
- `src/modules/registrypreview/RegistryPreviewExt/Constants.h` (CPP) | Magnitude: 12.6 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Imports & Includes (import: 1), Immutability (const/readonly/final) (immutability_locks: 1), Space Indentation (indent_spaces: 1)
- `src/common/CalculatorEngineCommon/pch.h` (CPP) | Magnitude: 12.08 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Imports & Includes (import: 3), Preprocessor Directives & Macros (macros: 1)
- `src/common/GPOWrapper/pch.h` (CPP) | Magnitude: 12.08 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Imports & Includes (import: 3), Preprocessor Directives & Macros (macros: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/modules/poweraccent/PowerAccentKeyboardService/KeyboardListener.h` (CPP) | Magnitude: 18.22 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 101), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Calls & Signatures With Arguments (args: 15), Variable Declarations (core_var_decl: 6)
- `src/modules/AdvancedPaste/AdvancedPaste/Helpers/NamedPipeProcessor.cs` (CSHARP) | Magnitude: 16.32 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Async & Concurrency (concurrency: 6), Imports & Includes (import: 6)
- `src/modules/cmdpal/extensionsdk/Microsoft.CommandPalette.Extensions.Toolkit/IconData.cs` (CSHARP) | Magnitude: 12.78 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Public / Exported Surface (api: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 3)
- `src/modules/EnvironmentVariables/EnvironmentVariables/Helpers/LoggerWrapper.cs` (CSHARP) | Magnitude: 17.16 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Public / Exported Surface (api: 7), Calls & Signatures With Arguments (args: 6), Function Declarations (func_start: 6)
- `src/modules/Hosts/Hosts/Helpers/LoggerWrapper.cs` (CSHARP) | Magnitude: 17.16 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Public / Exported Surface (api: 7), Calls & Signatures With Arguments (args: 6), Function Declarations (func_start: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/modules/powerrename/unittests/WICMetadataExtractorTests.cpp` (CPP) | Magnitude: 178.24 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 388), Calls & Signatures With Arguments (args: 59), Variable Declarations (core_var_decl: 40), Branches & Conditionals (branch: 28)
- `src/common/Common.Search/FuzzSearch/StringMatcher.cs` (CSHARP) | Magnitude: 217.7 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 181), Variable Declarations (core_var_decl: 52), camelCase Names (design_camel_case: 43), Branches & Conditionals (branch: 35)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `src/modules/cmdpal/extensionsdk/Microsoft.CommandPalette.Extensions.Toolkit/ExtensionServer.cs` (CSHARP) | Magnitude: 43.02 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 11), Public / Exported Surface (api: 10)
- `src/modules/cmdpal/Microsoft.CmdPal.UI/Settings/AppearancePage.xaml.cs` (CSHARP) | Magnitude: 49.62 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Imports & Includes (import: 13), Variable Declarations (core_var_decl: 13)
- `src/modules/Workspaces/WorkspacesEditorUITest/WorkspacesLauncherTest.cs` (CSHARP) | Magnitude: 23.58 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Generics & Type Parameters (generics: 13), Variable Declarations (core_var_decl: 9)
- `src/modules/fancyzones/FancyZones.UITests/DragWindowTests.cs` (CSHARP) | Magnitude: 174.0 | Delta: **0.184** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 446), Variable Declarations (core_var_decl: 109), Documentation Blocks (doc: 80), camelCase Names (design_camel_case: 75)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/modules/cmdpal/ext/Microsoft.CmdPal.Ext.Shell/Pages/ShellListPage.cs` (CSHARP) | Magnitude: 350.78 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 391), Variable Declarations (core_var_decl: 91), Structural Keywords (return/def/void/export) (structural_boundaries: 77), State Mutation (state_mutation: 63)
- `src/runner/UpdateUtils.cpp` (CPP) | Magnitude: 158.56 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 222), Variable Declarations (core_var_decl: 37), State Mutation (state_mutation: 31), Branches & Conditionals (branch: 29)
- `src/modules/MouseWithoutBorders/App/Core/MachineStuff.cs` (CSHARP) | Magnitude: 801.72 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 897), Branches & Conditionals (branch: 210), Variable Declarations (core_var_decl: 106), State Mutation (state_mutation: 87)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `src/common/UITestAutomation/Element/TextBox.cs` (CSHARP) | Magnitude: 29.5 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Documentation Blocks (doc: 14), Branches & Conditionals (branch: 7), Sleeps & Timed Waits (thread_sleeps: 6)
- `src/modules/powerrename/lib/Helpers.h` (CPP) | Magnitude: 15.58 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 16), Immutability (const/readonly/final) (immutability_locks: 8), Space Indentation (indent_spaces: 6), Imports & Includes (import: 4)
- `src/settings-ui/Settings.UI.Library/CmdPalProperties.cs` (CSHARP) | Magnitude: 25.34 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Preprocessor Directives & Macros (macros: 7), Variable Declarations (core_var_decl: 7)
- `src/modules/imageresizer/tests/Test/BitmapSourceExtensions.cs` (CSHARP) | Magnitude: 7.82 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/modules/cmdpal/ext/Microsoft.CmdPal.Ext.PowerToys/Modules/WorkspacesModuleCommandProvider.cs` (CSHARP) | Magnitude: 23.3 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Variable Declarations (core_var_decl: 14), Imports & Includes (import: 8)
- `src/Update/PowerToys.Update.cpp` (CPP) | Magnitude: 124.46 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 150), Structural Keywords (return/def/void/export) (structural_boundaries: 31), State Mutation (state_mutation: 27), Variable Declarations (core_var_decl: 26)
- `src/modules/cmdpal/Microsoft.CmdPal.UI/Helpers/MarkdownImageProviders/LocalImageSourceProvider.cs` (CSHARP) | Magnitude: 58.96 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Variable Declarations (core_var_decl: 16), Branches & Conditionals (branch: 12)
- `src/settings-ui/Settings.UI/ViewModels/ProfileEditorViewModel.cs` (CSHARP) | Magnitude: 56.8 | Delta: **0.136** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 95), Variable Declarations (core_var_decl: 21), Calls & Signatures With Arguments (args: 15), Short-Circuit Boolean Operators (short_circuit: 14)
- `src/modules/cmdpal/Microsoft.CmdPal.UI/Controls/ContentIcon.cs` (CSHARP) | Magnitude: 19.28 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 5), Defensive Checks (assert/try/guards) (safety: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/modules/cmdpal/Microsoft.CmdPal.UI.ViewModels/Commands/MainListPage.cs` -> Churn: **100.0%** | Cog Load: 85.9261% | Debt: 13.9504%
- `src/modules/cmdpal/Microsoft.CmdPal.UI.ViewModels/CommandProviderWrapper.cs` -> Churn: **89.62%** | Cog Load: 63.8202% | Debt: 24.0736%
- `src/modules/cmdpal/Microsoft.CmdPal.UI.ViewModels/ListViewModel.cs` -> Churn: **86.49%** | Cog Load: 50.5026% | Debt: 39.5515%
- `src/modules/cmdpal/Microsoft.CmdPal.UI/Dock/DockWindow.xaml.cs` -> Churn: **79.25%** | Cog Load: 80.6985% | Debt: 10.5543%
- `src/modules/ZoomIt/ZoomIt/Zoomit.cpp` -> Churn: **79.25%** | Cog Load: 88.3391% | Debt: 8.2723%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/modules/ZoomIt/ZoomIt/PanoramaCapture.cpp` -> **Alex Mihaiuc** (100.0% isolated ownership) | Magnitude: 15401.82
- `src/modules/MouseUtils/CursorWrap/CursorWrapTests/WrapSimulator/wrap_simulator.py` -> **Niels Laute** (100.0% isolated ownership) | Magnitude: 2327.3
- `src/modules/keyboardmanager/KeyboardManagerEngineLibrary/KeyboardEventHandlers.cpp` -> **Zach Teutsch** (100.0% isolated ownership) | Magnitude: 1149.38
- `src/modules/MouseWithoutBorders/App/Core/Common.cs` -> **Michael Clayton** (100.0% isolated ownership) | Magnitude: 908.62
- `src/modules/ZoomIt/ZoomIt/DemoType.cpp` -> **Mario Hewardt** (100.0% isolated ownership) | Magnitude: 882.4

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/modules/MouseWithoutBorders/App/Core/Logger.cs` -> **Severity: 0.065** (Bridge: 0.0006 * Flux: 99.9958%)
- `src/modules/MouseWithoutBorders/App/Core/Thread.cs` -> **Severity: 0.064** (Bridge: 0.0006 * Flux: 99.9704%)
- `src/modules/MouseWithoutBorders/App/Core/Common.cs` -> **Severity: 0.055** (Bridge: 0.0005 * Flux: 99.3861%)
- `src/common/UITestAutomation/UITestBase.cs` -> **Severity: 0.023** (Bridge: 0.0002 * Flux: 97.7478%)
- `src/modules/MouseWithoutBorders/App/Class/Program.cs` -> **Severity: 0.019** (Bridge: 0.0002 * Flux: 99.1397%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/common/ManagedCommon/Logger.cs` -> **Severity: 3.312** (Embedded: 0.0642 * Error Risk: 51.6211%)
- `src/common/utils/json.h` -> **Severity: 1.729** (Embedded: 0.0337 * Error Risk: 51.2928%)
- `src/common/SettingsAPI/settings_helpers.cpp` -> **Severity: 1.552** (Embedded: 0.0278 * Error Risk: 55.8392%)
- `src/modules/MouseWithoutBorders/App/Core/Thread.cs` -> **Severity: 1.428** (Embedded: 0.0239 * Error Risk: 59.7686%)
- `src/common/utils/resources.h` -> **Severity: 1.263** (Embedded: 0.0163 * Error Risk: 77.3191%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/common/ManagedCommon/Logger.cs` -> **Severity: 1724.631** (Blast Radius: 20.48 * Doc Risk: 84.2105%)
- `src/common/logger/logger.h` -> **Severity: 897.0** (Blast Radius: 8.97 * Doc Risk: 100.0%)
- `src/modules/cmdpal/extensionsdk/Microsoft.CommandPalette.Extensions.Toolkit/CommandResult.cs` -> **Severity: 832.9** (Blast Radius: 8.329 * Doc Risk: 100.0%)
- `src/common/utils/json.h` -> **Severity: 734.5** (Blast Radius: 7.345 * Doc Risk: 100.0%)
- `src/modules/MouseWithoutBorders/App/Core/Thread.cs` -> **Severity: 666.1** (Blast Radius: 6.661 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`memory_alloc`:** 259 literal sites + 636 sites through wrappers = 895
- **`panics_and_aborts`:** 783 literal sites + 3 sites through wrappers = 786

- `case_stmt` (macro, memory_alloc, primitive): 574 call sites in 1 files -- `src/common/CalculatorEngineCommon/exprtk.hpp`
- `AllocateAndCopyString` (function, memory_alloc, primitive): 58 call sites in 1 files -- `src/modules/keyboardmanager/KeyboardManagerEditorLibraryWrapper/KeyboardManagerEditorLibraryWrapper.cpp`
- `LockGdiPlusBitmap` (function, memory_alloc, primitive): 2 call sites in 1 files -- `src/modules/ZoomIt/ZoomIt/Zoomit.cpp`
- `ThrowLastWin32Error` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `src/modules/cmdpal/ext/Microsoft.CmdPal.Ext.Apps/Programs/ReparsePoint.cs`
- `CreateDrawingBitmap` (function, memory_alloc, primitive): 1 call sites in 1 files -- `src/modules/ZoomIt/ZoomIt/Zoomit.cpp`
- `ThrowArgumentException` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `src/modules/cmdpal/Microsoft.CmdPal.UI/Controls/WrapPanelCustom/WrapPanel.cs`
- `create_data` (function, memory_alloc, primitive): 1 call sites in 1 files -- `src/common/CalculatorEngineCommon/exprtk.hpp`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 74233 call pairs -- scoped 35.6%, unique 0.9%, ambiguous 19.0%, external 44.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| csharp | 37323 | 35.0% | 1.2% | 28.0% | 35.9% |
| cpp | 35776 | 36.6% | 0.7% | 10.2% | 52.6% |
| python | 477 | 31.7% | 0.0% | 0.0% | 68.3% |
| javascript | 267 | 11.2% | 0.0% | 8.2% | 80.5% |
| powershell | 249 | 18.5% | 0.0% | 0.0% | 81.5% |
| c | 96 | 19.8% | 1.0% | 0.0% | 79.2% |
| html | 45 | 6.7% | 0.0% | 0.0% | 93.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2783 source files by call graph, 683 headers by include count, 1529 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/common/UITestAutomation/VisualAssert.cs` | 143 | 691 | 780 |
| `src/modules/cmdpal/Microsoft.CmdPal.Common/Helpers/PathHelper.cs` | 133 | 221 | 416 |
| `src/modules/MouseWithoutBorders/App/Class/MachinePool.cs` | 95 (+3 possible) | 140 | 830 |
| `src/modules/cmdpal/extensionsdk/Microsoft.CommandPalette.Extensions.Toolkit/CommandResult.cs` | 90 (+21 possible) | 98 | 8 |
| `src/settings-ui/Settings.UI.Library/Utilities/SystemIOProvider.cs` | 85 | 126 | 92 |

| Header | Files that include it |
|---|---|
| `src/common/logger/logger.h` | 133 |
| `src/common/SettingsAPI/settings_helpers.h` | 74 |
| `src/common/utils/winapi_error.h` | 72 |
| `src/common/interop/shared_constants.h` | 68 |
| `src/common/Telemetry/TraceBase.h` | 66 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| KeyboardListener.g.cpp | 2 | 2 | 0 |
| @modelcontextprotocol/sdk | 1 | 2 | 0 |
| BackgroundHandler.g.cpp | 1 | 1 | 0 |
| Calculator.g.cpp | 1 | 1 | 0 |
| CommonManaged.g.cpp | 1 | 1 | 0 |
| Constants.g.cpp | 1 | 1 | 0 |
| Converters.g.cpp | 1 | 1 | 0 |
| Core.g.cpp | 1 | 1 | 0 |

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
