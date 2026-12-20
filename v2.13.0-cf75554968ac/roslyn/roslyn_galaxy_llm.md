# ARCHITECTURAL_BRIEF: roslyn
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/dotnet/roslyn` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 14569 analyzed artifact(s), 4476455 LOC.
- **Load-bearing artifact:** `src/ExpressionEvaluator/Core/Source/ResultProvider/SystemHelpers.cs` -- 1791 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/VisualStudio/IntegrationTest/New.IntegrationTests/InProcess/EditorInProcess.cs` -- pulls in 53 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/Compilers/CSharp/Portable/FlowAnalysis/NullableWalker.cs` at magnitude 11315.42 (structural weight, not risk).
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
| Total Artifacts | 20641 |
| Analyzed Artifacts (Scanned) | 14569 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 6072 |
| Total LOC | 4476455 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 70.6% |
| Dominant Lang | CSHARP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6456 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1233 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 9.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 7.4955 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1092 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CSHARP | 13945 | 4454737 | 95.7% |
| PLAINTEXT | 231 | 1418 | 1.6% |
| YAML | 115 | 5764 | 0.8% |
| MARKDOWN | 106 | 0 | 0.7% |
| POWERSHELL | 66 | 9135 | 0.5% |
| SHELL | 34 | 4003 | 0.2% |
| BATCH | 28 | 167 | 0.2% |
| XML | 26 | 0 | 0.2% |
| JSON | 14 | 915 | 0.1% |
| FSHARP | 2 | 10 | 0.0% |
| PYTHON | 1 | 251 | 0.0% |
| CSV | 1 | 55 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 2 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | bom | 13954 |
| utf-8 | utf-8 | 613 |
| cp1252 | cp1252-fallback | 1 |
| latin-1 | latin-1-fallback | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Encapsulated Accessors Files 20%, Declarative / Non-Code 19%, State Mutators Files 15%, Large Core Modules (3) 8%, Large Core Modules 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 14231 | 97.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 336 | 2.3% |
| Static: Minified & Vendor Opaque Mass | 2 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 6072*

**Composition by Extension & Reason:**
- `.vb`: 3646x Unsupported Format (.vb), 1x Excluded (Machine-Generated Source Code Signature: 14598 LOC), 1x Excluded (Saturation: Line 11 exceeds 500 chars)
- `.xlf`: 913x Unsupported Format (.xlf), 4x Excluded (Saturation: Line 33 exceeds 500 chars), 3x Excluded (Saturation: Line 96 exceeds 500 chars)
- `.csproj`: 299x Unsupported Format (.csproj), 1x Excluded (Unsupported Extension: '.csproj'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 230x Excluded (ignored directory: docs), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.dll`: 138x Excluded (Explicitly Denied Extension: '.dll'), 6x Excluded (Explicitly Denied Extension: '.Dll')
- `.png`: 70x Excluded (Explicitly Denied Extension: '.png')
- `.resx`: 70x Unsupported Format (.resx)
- `no_extension`: 24x Unsupported Format (.undeterminable), 16x Unsupported Format (.vsixmanifest), 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.xaml`: 60x Unsupported Format (.xaml)
- `.json`: 52x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Excluded (ignored directory: .vscode), 1x Excluded (Massive Static Asset Blob: 75861 LOC)
- `.props`: 31x Unsupported Format (.props), 16x Excluded (Unsupported Extension: '.props'), 8x Excluded (ignored directory: build)
- `.vbproj`: 51x Unsupported Format (.vbproj)
- `.cs`: 33x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 14 LOC), 1x Excluded (Machine-Generated Source Code Signature: 17743 LOC)
- `.targets`: 21x Unsupported Format (.targets), 20x Excluded (Unsupported Extension: '.targets'), 1x Excluded (ignored directory: build)
- `.projitems`: 37x Unsupported Format (.projitems), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 13.4 | 5.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.7 | 28.1 | 45.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 37.2 | 32.9 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 11.8 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 5.4 | 4.6 | 1.8 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 21.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 27.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 1.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 10.3 | 0.5 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 3.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 71.0 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 32594 | 3224 | 2 | `src/Compilers/Core/Portable/WellKnownMembers.cs` |
| cleanup | 3122 | 1001 | 0 | `src/ExpressionEvaluator/CSharp/Test/ExpressionCompiler/LocalsTests.cs` |
| guards | 191860 | 12890 | 30 | `src/Compilers/CSharp/Test/Syntax/Parsing/ParsingErrorRecoveryTests.cs` |
| danger | 13209 | 3121 | 2 | `src/Analyzers/CSharp/Tests/ImplementInterface/ImplementInterfaceCodeFixTests.cs` |
| concurrency | 83886 | 4105 | 12 | `src/EditorFeatures/CSharpTest/Completion/CompletionProviders/SymbolCompletionProviderTests.cs` |
| connectivity | 204303 | 13942 | 26 | `src/Compilers/VisualBasic/Test/Semantic/Binding/T_1247520.cs` |
| io | 1722 | 436 | 0 | `src/Compilers/CSharp/Test/CommandLine/CommandLineTests.cs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 115 | 42 | 0 | `eng/common/cross/build-rootfs.sh` |
| time | 739 | 258 | 0 | `src/Compilers/CSharp/Test/Semantic/SourceGeneration/StateTableTests.cs` |
| serialization | 82 | 49 | 0 | `.github/skills/vmr-codeflow-status/scripts/Get-CodeflowStatus.ps1` |
| regex | 508 | 82 | 0 | `src/Compilers/Core/CodeAnalysisTest/Analyzers/AnalyzerConfigTests.cs` |
| events | 3798 | 947 | 0 | `src/Compilers/CSharp/Test/Symbol/Symbols/DefaultInterfaceImplementationTests.cs` |
| tests | 167756 | 2357 | 11 | `src/Compilers/CSharp/Test/Symbol/Symbols/DefaultInterfaceImplementationTests.cs` |
| docs | 126860 | 5837 | 20 | `src/Compilers/CSharp/Portable/Compilation/CSharpSemanticModel.cs` |
| debt | 9841 | 1430 | 0 | `src/Compilers/CSharp/Test/Symbol/Symbols/DefaultInterfaceImplementationTests.cs` |
| mutation | 659576 | 11267 | 79 | `src/Compilers/VisualBasic/Test/Semantic/Binding/T_1247520.cs` |
| dead_code | 155383 | 10099 | 15 | `src/Compilers/CSharp/Test/Emit3/Semantics/ExtensionTests.cs` |
| credential | 1080 | 74 | 0 | `src/Compilers/CSharp/Test/Emit2/CodeGen/CodeGenCallTests.cs` |
| threat | 351 | 36 | 0 | `src/Compilers/Core/Portable/Xml/XmlCharType.cs` |
| ml_ai | 922 | 340 | 0 | `src/Compilers/CSharp/Portable/Parser/QuickScanner.cs` |
| ui | 53 | 26 | 0 | `src/VisualStudio/Core/Impl/Options/AbstractOptionPageControl.cs` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **3.5**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/Compilers/CSharp/Test/CommandLine/CommandLineTests.cs` (Hits: 135)
- `eng/common/cross/build-rootfs.sh` (Hits: 59)
- `src/VisualStudio/IntegrationTest/New.IntegrationTests/CSharp/CSharpIntelliSense.cs` (Hits: 50)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **SystemHelpers.cs** (`src/ExpressionEvaluator/Core/Source/ResultProvider/SystemHelpers.cs`) — 1791 inbound connections
2. **ExceptionUtilities.cs** (`src/Dependencies/Contracts/ExceptionUtilities.cs`) — 975 inbound connections
3. **Contract.cs** (`src/Dependencies/Contracts/Contract.cs`) — 889 inbound connections
4. **CSharpTestBase.cs** (`src/Compilers/Test/Utilities/CSharp/CSharpTestBase.cs`) — 634 inbound connections
5. **TestBase.cs** (`src/Compilers/Test/Core/TestBase.cs`) — 507 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **EditorInProcess.cs** (`src/VisualStudio/IntegrationTest/New.IntegrationTests/InProcess/EditorInProcess.cs`) — 53 outbound dependencies
2. **VisualStudioWorkspaceImpl.cs** (`src/VisualStudio/Core/Def/ProjectSystem/VisualStudioWorkspaceImpl.cs`) — 50 outbound dependencies
3. **SnippetExpansionClient.cs** (`src/VisualStudio/Core/Def/Snippets/SnippetExpansionClient.cs`) — 42 outbound dependencies
4. **SemanticSearchToolWindowImpl.cs** (`src/VisualStudio/CSharp/Impl/SemanticSearch/SemanticSearchToolWindowImpl.cs`) — 40 outbound dependencies
5. **PackageInstallerServiceFactory.cs** (`src/VisualStudio/Core/Def/Packaging/PackageInstallerServiceFactory.cs`) — 37 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `IsBuildOnlyDiagnostic` **(Compute Cores)** (@ `src/Compilers/CSharp/Portable/Errors/ErrorFacts.cs`) -> Impact: **2914.5** | LOC: 2004
  * *Intent:* /// <summary> /// Returns true if this is a build-only diagnostic that is never reported from /// <see cref="SemanticModel.GetDiagnostics(Text.TextSpa...
- `GetFlowGraph` **(Many-Argument Workhorses)** (@ `src/Compilers/Test/Core/Compilation/ControlFlowGraphVerifier.cs`) -> Impact: **1450.0** | LOC: 1678
- `Parse` **(Many-Argument Workhorses)** (@ `src/Compilers/CSharp/Portable/CommandLine/CSharpCommandLineParser.cs`) -> Impact: **1286.4** | LOC: 1579
  * *Intent:* /// <summary> /// Parses a command line. /// </summary> /// <param name="args">A collection of strings representing the command line arguments.</param...
- `AnalyzeSemanticsAsync` **(Many-Argument Workhorses)** (@ `src/Features/Core/Portable/EditAndContinue/AbstractEditAndContinueAnalyzer.cs`) -> Impact: **1064.9** | LOC: 1013
- `VisitConversion` **(Many-Argument Workhorses)** (@ `src/Compilers/CSharp/Portable/FlowAnalysis/NullableWalker.cs`) -> Impact: **1010.4** | LOC: 620
  * *Intent:* /// If <see langword="true"/>, the incoming conversion is assumed to be from binding /// and will be re-calculated, this time considering nullability....
- `TestBinaryIntrinsicSymbol` **(Many-Argument Workhorses)** (@ `src/Compilers/CSharp/Test/Semantic/Semantics/OperatorTests.cs`) -> Impact: **753.0** | LOC: 468
- `MakeBinaryOperator` **(Many-Argument Workhorses)** (@ `src/Compilers/CSharp/Portable/Lowering/LocalRewriter/LocalRewriter_BinaryOperator.cs`) -> Impact: **582.0** | LOC: 348
- `GetWarningLevel` **(Compute Cores)** (@ `src/Compilers/CSharp/Portable/Errors/ErrorFacts.cs`) -> Impact: **509.9** | LOC: 384
- `IsWarning` **(Compute Cores)** (@ `src/Compilers/CSharp/Portable/Generated/ErrorFacts.Generated.cs`) -> Impact: **505.5** | LOC: 351
- `EmitNumericConversion` **(Many-Argument Workhorses)** (@ `src/Compilers/Core/Portable/CodeGen/ILBuilderConversions.cs`) -> Impact: **501.1** | LOC: 343

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/Compilers/CSharp/Portable/Binder` | 117 | 58784.34 | 23.59% | 41.63% |
| `src/Compilers/CSharp/Test/Semantic/Semantics` | 107 | 53233.26 | 4.29% | 0.0% |
| `src/Compilers/CSharp/Test/Emit3/Semantics` | 27 | 47588.9 | 5.94% | 0.0% |
| `src/Compilers/CSharp/Test/Symbol/Symbols` | 51 | 31396.16 | 5.52% | 0.0% |
| `src/Compilers/CSharp/Test/Emit/CodeGen` | 73 | 30368.2 | 4.36% | 0.0% |
| `src/Compilers/CSharp/Portable/Symbols/Source` | 71 | 28957.46 | 29.27% | 41.03% |
| `src/EditorFeatures/CSharpTest2/Recommendations` | 150 | 24224.54 | 6.7% | 97.39% |
| `src/Compilers/CSharp/Test/Syntax/Parsing` | 69 | 23750.2 | 3.39% | 0.0% |
| `src/Compilers/CSharp/Portable/Symbols` | 120 | 21703.24 | 15.82% | 56.37% |
| `src/Compilers/CSharp/Portable/FlowAnalysis` | 34 | 19784.54 | 25.32% | 65.81% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/Compilers/CSharp/Portable/Binder/Binder.QueryUnboundLambdaState.cs` -> **100.0%** Exposure
- `src/Compilers/CSharp/Portable/Binder/SafeContext.cs` -> **100.0%** Exposure
- `src/Compilers/CSharp/Portable/Lowering/Instrumentation/CompoundInstrumenter.cs` -> **100.0%** Exposure
- `src/Compilers/CSharp/Portable/Symbols/Source/SynthesizedSourceOrdinaryMethodSymbol.cs` -> **100.0%** Exposure
- `src/Compilers/CSharp/Portable/Symbols/SymbolVisitor.cs` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `.github/skills/ci-analysis/scripts/Get-CIStatus.ps1` -> **100.0%** Exposure
- `.github/skills/vmr-codeflow-status/scripts/Get-CodeflowStatus.ps1` -> **100.0%** Exposure
- `eng/build-utils.ps1` -> **100.0%** Exposure
- `eng/build.ps1` -> **100.0%** Exposure
- `eng/common/SetupNugetSources.ps1` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/Compilers/CSharp/Test/Emit3/Semantics/ExtensionTests.cs` -> **1175** Orphaned Functions | **5** Duplicates
- `src/Features/CSharpTest/EditAndContinue/TopLevelEditingTests.cs` -> **1157** Orphaned Functions | **0** Duplicates
- `src/Compilers/CSharp/Test/Symbol/Symbols/DefaultInterfaceImplementationTests.cs` -> **893** Orphaned Functions | **64** Duplicates
- `src/Compilers/CSharp/Test/Emit3/Semantics/CollectionExpressionTests.cs` -> **932** Orphaned Functions | **7** Duplicates
- `src/Compilers/CSharp/Test/Emit3/Semantics/ExtensionTests2.cs` -> **453** Orphaned Functions | **378** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `74` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `81323` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/Compilers/CSharp/Portable/FlowAnalysis/NullableWalker.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.664)
- **Top Global Matches:** file_cluster_4: 8.664, file_cluster_6: 12.298, file_cluster_16: 13.953
- **Magnitude:** 11315.42 | **LOC:** 14301 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 52.9%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 0.039; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (66.4%), Guard Balance (formerly Safety Score) (53.9%)
- **Documentation Coverage:** 91.3325% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `VisitConversion` **(Many-Argument Workhorses)** (Impact: 1010.4)
    * *Intent:* /// If <see langword="true"/>, the incoming conversion is assumed to be from binding /// and will be...
  * `VisitArgumentsCore` **(Many-Argument Workhorses)** (Impact: 297.6)
  * `visitArgumentsCore` **(Many-Argument Workhorses)** (Impact: 230.2)
  * `Scan` **(Defensive Guards)** (Impact: 205.7)
  * `TrackNullableStateOfTupleConversion` **(Many-Argument Workhorses)** (Impact: 164.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 639 instances
* *State Mutation (weighted view):* 2191
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1974`, Structural Keywords (return/def/void/export) `structural_boundaries: 1614`, Calls & Signatures With Arguments `args: 726`, Function Declarations `func_start: 593`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 913`, Commented-Out Code `dead_code: 23`, TODO / Stub Markers `planned_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 142`
* *Architecture:* Public / Exported Surface `api: 221`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 658`, Documentation Blocks `doc: 408`, Immutability (const/readonly/final) `immutability_locks: 212`, Resource Cleanup (close/free/dispose) `cleanup: 41`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.039
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.057135
  * `Imports (Out-Degree: 56):` Microsoft.CodeAnalysis.CSharp.Symbols, Microsoft.CodeAnalysis.CSharp.Syntax, Microsoft.CodeAnalysis.Collections, Microsoft.CodeAnalysis.PooledObjects, Roslyn.Utilities, System, System.Collections.Concurrent, System.Collections.Generic...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/EditorFeatures/CSharpTest/CompleteStatement/CSharpCompleteStatementCommandHandlerTests.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.221)
- **Top Global Matches:** file_cluster_6: 7.221, file_cluster_4: 11.672, file_cluster_8: 14.797
- **Magnitude:** 11095.36 | **LOC:** 4351 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.5%), Mutation Surface (formerly State Flux) (43.8%), Debt Markers (formerly Tech Debt) (40.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Main` **(Many-Argument Workhorses)** (Impact: 258.0)
  * `Main` **(Many-Argument Workhorses)** (Impact: 257.1)
  * `Main` **(Many-Argument Workhorses)** (Impact: 256.9)
  * `Main` **(Many-Argument Workhorses)** (Impact: 256.7)
  * `Main` **(Many-Argument Workhorses)** (Impact: 255.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 62 instances
* *State Mutation (weighted view):* 209
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 159`, Structural Keywords (return/def/void/export) `structural_boundaries: 439`, Calls & Signatures With Arguments `args: 274`, Function Declarations `func_start: 493`, Class / Struct Declarations `class_start: 278`
* *Risk/State:* State Mutation `state_mutation: 85`, Duplicated Logic `duplicate_logic: 26`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 161`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 1`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` Microsoft.CodeAnalysis.Editor.CSharp.CompleteStatement, Microsoft.CodeAnalysis.Editor.UnitTests.CompleteStatement, Microsoft.CodeAnalysis.Options, Microsoft.CodeAnalysis.Test.Utilities, Microsoft.VisualStudio.Commanding, Roslyn.Test.Utilities, System.Linq, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Compilers/VisualBasic/Test/Semantic/Binding/T_1247520.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.43)
- **Top Global Matches:** file_cluster_2: 6.43, file_cluster_17: 7.677, file_cluster_15: 7.844
- **Magnitude:** 10852.48 | **LOC:** 50149 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.028; role: Isolated/Orphan
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (17.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `n_RefClass0` **(I/O & Config Routines)** (Impact: 1.5)
  * `n_RefClass1` **(I/O & Config Routines)** (Impact: 1.5)
  * `n_RefClass2` **(I/O & Config Routines)** (Impact: 1.5)
  * `n_RefClass3` **(I/O & Config Routines)** (Impact: 1.5)
  * `n_RefClass4` **(I/O & Config Routines)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10022`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 10020`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 10020`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` System
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Compilers/CSharp/Test/Symbol/Symbols/DefaultInterfaceImplementationTests.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.038)
- **Top Global Matches:** file_cluster_13: 8.038, file_cluster_16: 8.283, file_cluster_15: 8.391
- **Magnitude:** 10487.8 | **LOC:** 69414 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 0.03; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (45.9%), Dead Code Surface (formerly Dead Code) (16.6%), Connectivity (formerly Api Exposure) (10.0%), Complexity Load (formerly Cognitive Load) (7.5%)
- **Documentation Coverage:** 99.9072% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `OperatorImplementationInDerived_01` **(Many-Argument Workhorses)** (Impact: 49.5)
  * `EventImplementationInDerived_12` **(Compute Cores)** (Impact: 42.0)
  * `MethodImplementationInDerived_12` **(Compute Cores)** (Impact: 36.6)
  * `ValidatePropertyImplementationInDerived_12` **(Many-Argument Workhorses)** (Impact: 31.9)
  * `EventImplementationInDerived_15` **(I/O & Config Routines)** (Impact: 29.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 322 instances
* *State Mutation (weighted view):* 1139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1655`, Structural Keywords (return/def/void/export) `structural_boundaries: 3986`, Calls & Signatures With Arguments `args: 2031`, Function Declarations `func_start: 2962`, Class / Struct Declarations `class_start: 3505`
* *Risk/State:* State Mutation `state_mutation: 495`, Commented-Out Code `dead_code: 767`, TODO / Stub Markers `planned_debt: 895`, Duplicated Logic `duplicate_logic: 64`, Unreferenced Definitions `unreferenced_by_name: 893`
* *Architecture:* Public / Exported Surface `api: 896`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 103`, Documentation Blocks `doc: 3`, Test Assertions `test: 5561`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.03
  * `Betweenness (structural):` n/a | `Closeness (structural):` 6.9e-05
  * `Imports (Out-Degree: 20):` Basic.Reference.Assemblies, Microsoft.CodeAnalysis.CSharp.Symbols, Microsoft.CodeAnalysis.CSharp.Symbols.Metadata.PE, Microsoft.CodeAnalysis.CSharp.Test.Utilities, Microsoft.CodeAnalysis.Test.Utilities, Roslyn.Test.Utilities, System, System.Collections...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/Compilers/CSharp/Portable/Parser/LanguageParser.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.421)
- **Top Global Matches:** file_cluster_6: 7.421, file_cluster_4: 8.157, file_cluster_16: 15.423
- **Magnitude:** 9828.54 | **LOC:** 14680 | **CtrlFlow:** 29.0% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **11**; blast radius 0.06; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.0%), Complexity Load (formerly Cognitive Load) (46.6%)
- **Documentation Coverage:** 93.1238% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ParseVariableDeclarator` **(Many-Argument Workhorses)** (Impact: 221.8)
  * `ParseNamespaceBodyWorker` **(Many-Argument Workhorses)** (Impact: 200.4)
  * `ParseMemberDeclarationOrStatementCore` **(Compute Cores)** (Impact: 154.3)
    * *Intent:* /// <summary> /// Changes in this function around member parsing should be mirrored in <see cref="Pa...
  * `GetPrecedence` **(Compute Cores)** (Impact: 153.6)
  * `ParsePrimaryExpression` **(Compute Cores)** (Impact: 150.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 759 instances
* *State Mutation (weighted view):* 2555
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2463`, Structural Keywords (return/def/void/export) `structural_boundaries: 1739`, Calls & Signatures With Arguments `args: 632`, Function Declarations `func_start: 474`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1037`, Commented-Out Code `dead_code: 17`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 277`, Documentation Blocks `doc: 187`, Immutability (const/readonly/final) `immutability_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.06
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.077676
  * `Imports (Out-Degree: 29):` Microsoft.CodeAnalysis.CSharp.Symbols, Microsoft.CodeAnalysis.PooledObjects, Microsoft.CodeAnalysis.Syntax.InternalSyntax, Microsoft.CodeAnalysis.Text, Roslyn.Utilities, System, System.Collections.Generic, System.Diagnostics...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/Compilers/CSharp/Portable/Binder/Binder_Expressions.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.066)
- **Top Global Matches:** file_cluster_6: 7.066, file_cluster_4: 8.662, file_cluster_16: 16.101
- **Magnitude:** 9443.86 | **LOC:** 11842 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 37.5%
- **Blast Radius:** changing it is visible to **42** in-repo importer(s); it depends on **15**; blast radius 0.241; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.4%), Guard Balance (formerly Safety Score) (57.7%)
- **Documentation Coverage:** 82.3864% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BindExpressionInternal` **(Many-Argument Workhorses)** (Impact: 284.0)
  * `CheckAndCoerceArguments` **(Many-Argument Workhorses)** (Impact: 272.8)
  * `bindExpressionInternal` **(Many-Argument Workhorses)** (Impact: 269.7)
  * `ResolveExtension` **(Many-Argument Workhorses)** (Impact: 205.0)
  * `BindNonMethod` **(Many-Argument Workhorses)** (Impact: 188.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 607 instances
* *State Mutation (weighted view):* 2100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1632`, Structural Keywords (return/def/void/export) `structural_boundaries: 1163`, Calls & Signatures With Arguments `args: 365`, Function Declarations `func_start: 304`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 886`, Commented-Out Code `dead_code: 32`, TODO / Stub Markers `planned_debt: 11`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 53`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 355`, Documentation Blocks `doc: 290`, Immutability (const/readonly/final) `immutability_locks: 170`, Resource Cleanup (close/free/dispose) `cleanup: 104`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.241
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.07783
  * `Imports (Out-Degree: 86):` Microsoft.CodeAnalysis.CSharp.Symbols, Microsoft.CodeAnalysis.CSharp.Symbols.Metadata.PE, Microsoft.CodeAnalysis.CSharp.Syntax, Microsoft.CodeAnalysis.Collections, Microsoft.CodeAnalysis.PooledObjects, Microsoft.CodeAnalysis.Text, Roslyn.Utilities, System...
  * `Imported By (In-Degree: 42):` (Excluded from Brief to save tokens)

### `src/Features/Core/Portable/EditAndContinue/AbstractEditAndContinueAnalyzer.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.169)
- **Top Global Matches:** file_cluster_4: 8.169, file_cluster_16: 11.625, file_cluster_15: 12.949
- **Magnitude:** 6336.4 | **LOC:** 7195 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **22**; blast radius 0.062; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.0%), Complexity Load (formerly Cognitive Load) (42.5%)
- **Documentation Coverage:** 78.1513% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AnalyzeSemanticsAsync` **(Many-Argument Workhorses)** (Impact: 1064.9)
  * `ReportUpdatedSymbolDeclarationRudeEdits` **(Many-Argument Workhorses)** (Impact: 384.6)
  * `AnalyzeChangedMemberBody` **(Many-Argument Workhorses)** (Impact: 314.3)
  * `ReportLambdaAndClosureRudeEdits` **(Many-Argument Workhorses)** (Impact: 259.8)
  * `AddConstructorEdits` **(Many-Argument Workhorses)** (Impact: 157.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 317 instances
* *Async & Concurrency (weighted view):* 57
* *State Mutation (weighted view):* 1038
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 981`, Structural Keywords (return/def/void/export) `structural_boundaries: 854`, Calls & Signatures With Arguments `args: 416`, Function Declarations `func_start: 280`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 404`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 14`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 115`, Async & Concurrency `concurrency: 27`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 301`, Documentation Blocks `doc: 239`, Immutability (const/readonly/final) `immutability_locks: 87`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.062
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.001209
  * `Imports (Out-Degree: 48):` Microsoft.CodeAnalysis.Collections, Microsoft.CodeAnalysis.Contracts.EditAndContinue, Microsoft.CodeAnalysis.Differencing, Microsoft.CodeAnalysis.Emit, Microsoft.CodeAnalysis.ErrorReporting, Microsoft.CodeAnalysis.Operations, Microsoft.CodeAnalysis.PooledObjects, Microsoft.CodeAnalysis.Shared.Collections...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `src/Compilers/CSharp/Test/Emit3/Semantics/ExtensionTests.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.97)
- **Top Global Matches:** file_cluster_13: 7.97, file_cluster_15: 8.968, file_cluster_2: 9.044
- **Magnitude:** 6021.58 | **LOC:** 52987 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **18**; blast radius 0.046; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (48.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (28.0%), Dead Code Surface (formerly Dead Code) (23.3%), Connectivity (formerly Api Exposure) (13.0%)
- **Documentation Coverage:** 98.6683% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Implementation_InstanceMethod_02` **(I/O & Config Routines)** (Impact: 14.5)
  * `Implementation_StaticMethod_01` **(I/O & Config Routines)** (Impact: 13.0)
  * `InterpolationHandler_ReceiverParameter_Identity` **(I/O & Config Routines)** (Impact: 11.2)
  * `InterpolationHandler_ReceiverParameter_WithOtherParameters` **(I/O & Config Routines)** (Impact: 10.8)
  * `Implementation_InstanceProperty_01` **(I/O & Config Routines)** (Impact: 10.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 408
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 174`, Structural Keywords (return/def/void/export) `structural_boundaries: 4510`, Calls & Signatures With Arguments `args: 1488`, Function Declarations `func_start: 4993`, Class / Struct Declarations `class_start: 2211`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 390`, Commented-Out Code `dead_code: 835`, TODO / Stub Markers `planned_debt: 19`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 1175`
* *Architecture:* Public / Exported Surface `api: 1199`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 134`, Test Assertions `test: 1625`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.046
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.069564
  * `Imports (Out-Degree: 19):` Microsoft.CodeAnalysis.CSharp.Symbols, Microsoft.CodeAnalysis.CSharp.Symbols.Metadata.PE, Microsoft.CodeAnalysis.CSharp.Syntax, Microsoft.CodeAnalysis.CSharp.Test.Utilities, Microsoft.CodeAnalysis.Diagnostics, Microsoft.CodeAnalysis.Emit, Microsoft.CodeAnalysis.Test.Utilities, Microsoft.CodeAnalysis.VisualBasic...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/Compilers/CSharp/Test/Symbol/Symbols/StaticAbstractMembersInInterfacesTests.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 9.379)
- **Top Global Matches:** file_cluster_13: 9.379, file_cluster_15: 9.507, file_cluster_16: 9.635
- **Magnitude:** 5958.28 | **LOC:** 34305 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 0.03; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (43.5%), Dead Code Surface (formerly Dead Code) (16.8%), Connectivity (formerly Api Exposure) (10.7%), Complexity Load (formerly Cognitive Load) (6.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `consumeAbstractUnaryOperator_03` **(Many-Argument Workhorses)** (Impact: 115.9)
  * `ConsumeAbstractUnaryOperator_03` **(Many-Argument Workhorses)** (Impact: 110.1)
  * `ConsumeAbstractLogicalBinaryOperator_03` **(Many-Argument Workhorses)** (Impact: 87.6)
  * `consumeMixed` **(Many-Argument Workhorses)** (Impact: 55.0)
  * `ImplementAbstractStaticBinaryOperator_04` **(Many-Argument Workhorses)** (Impact: 53.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 88 instances
* *State Mutation (weighted view):* 441
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 717`, Structural Keywords (return/def/void/export) `structural_boundaries: 2509`, Calls & Signatures With Arguments `args: 1034`, Function Declarations `func_start: 1325`, Class / Struct Declarations `class_start: 1254`
* *Risk/State:* State Mutation `state_mutation: 265`, Commented-Out Code `dead_code: 385`, TODO / Stub Markers `planned_debt: 206`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 382`
* *Architecture:* Public / Exported Surface `api: 388`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 252`, Test Assertions `test: 3321`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.03
  * `Betweenness (structural):` n/a | `Closeness (structural):` 6.9e-05
  * `Imports (Out-Degree: 16):` Microsoft.CodeAnalysis.CSharp.Symbols, Microsoft.CodeAnalysis.CSharp.Symbols.Metadata.PE, Microsoft.CodeAnalysis.CSharp.Symbols.Retargeting, Microsoft.CodeAnalysis.CSharp.Syntax, Microsoft.CodeAnalysis.CSharp.Test.Utilities, Microsoft.CodeAnalysis.Emit, Microsoft.CodeAnalysis.PooledObjects, Microsoft.CodeAnalysis.Test.Utilities...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/Compilers/CSharp/Test/Emit3/Semantics/ExtensionTests2.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 11.601)
- **Top Global Matches:** file_cluster_0: 11.601, file_cluster_13: 11.977, file_cluster_15: 12.143
- **Magnitude:** 5462.66 | **LOC:** 38865 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **13**; blast radius 0.456; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.1%), Concurrency Surface (formerly Concurrency) (42.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (28.3%), Connectivity (formerly Api Exposure) (13.0%)
- **Documentation Coverage:** 95.5039% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MarkerTypeRawName_53` **(I/O & Config Routines)** (Impact: 67.0)
  * `MarkerTypeRawName_13` **(Annotated & Test Methods)** (Impact: 11.2)
  * `Nullability_NullableContext_03` **(I/O & Config Routines)** (Impact: 8.4)
  * `Nullability_NullableContext_04` **(I/O & Config Routines)** (Impact: 8.4)
  * `CompileAndVerifyAndValidate` **(Stateful Encapsulated Methods)** (Impact: 7.9)
    * *Intent:* /// <summary>Validates that the extension block was properly round-tripped (we didn't lose any detai...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 98 instances
* *Amplified Cascading Flux:* 45 instances
* *Async & Concurrency (weighted view):* 696
* *State Mutation (weighted view):* 599
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 2624`, Calls & Signatures With Arguments `args: 1088`, Function Declarations `func_start: 3002`, Class / Struct Declarations `class_start: 1574`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 509`, Commented-Out Code `dead_code: 251`, Duplicated Logic `duplicate_logic: 378`, Unreferenced Definitions `unreferenced_by_name: 453`
* *Architecture:* Public / Exported Surface `api: 1068`, Async & Concurrency `concurrency: 206`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Documentation Blocks `doc: 171`, Test Assertions `test: 454`, Immutability (const/readonly/final) `immutability_locks: 27`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.456
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.08207
  * `Imports (Out-Degree: 24):` Microsoft.CodeAnalysis.CSharp.Symbols, Microsoft.CodeAnalysis.CSharp.Symbols.Metadata.PE, Microsoft.CodeAnalysis.CSharp.Symbols.Retargeting, Microsoft.CodeAnalysis.CSharp.Syntax, Microsoft.CodeAnalysis.CSharp.Test.Utilities, Microsoft.CodeAnalysis.Test.Utilities, Roslyn.Test.Utilities, System...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/Compilers/CSharp/Portable/Binder/Binder_Operators.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.599)
- **Top Global Matches:** file_cluster_8: 6.599, file_cluster_6: 12.047, file_cluster_4: 20.603
- **Magnitude:** 5150.16 | **LOC:** 6116 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **10**; blast radius 0.09; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.5%), Complexity Load (formerly Cognitive Load) (44.5%)
- **Documentation Coverage:** 90.4% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `FoldNeverOverflowBinaryOperators` **(Many-Argument Workhorses)** (Impact: 271.4)
    * *Intent:* // Some binary operators on constants never overflow, regardless of whether the context is checked o...
  * `BindIncrementOperator` **(Many-Argument Workhorses)** (Impact: 187.4)
  * `BindCompoundAssignment` **(Many-Argument Workhorses)** (Impact: 181.7)
  * `GetIsOperatorConstantResult` **(Many-Argument Workhorses)** (Impact: 181.7)
    * *Intent:* /// <summary> /// Possible return values: /// - <see cref="ConstantValue.False"/> /// - <see cref="C...
  * `BindSimpleBinaryOperator` **(Many-Argument Workhorses)** (Impact: 142.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 299 instances
* *State Mutation (weighted view):* 1066
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1005`, Structural Keywords (return/def/void/export) `structural_boundaries: 632`, Calls & Signatures With Arguments `args: 128`, Function Declarations `func_start: 117`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 468`, Commented-Out Code `dead_code: 18`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 189`, Documentation Blocks `doc: 91`, Immutability (const/readonly/final) `immutability_locks: 34`, Resource Cleanup (close/free/dispose) `cleanup: 43`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.09
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.077055
  * `Imports (Out-Degree: 48):` Microsoft.CodeAnalysis.CSharp.Symbols, Microsoft.CodeAnalysis.CSharp.Syntax, Microsoft.CodeAnalysis.PooledObjects, Roslyn.Utilities, System, System.Collections.Generic, System.Collections.Immutable, System.Diagnostics...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `src/Compilers/Core/Portable/Operations/ControlFlowGraphBuilder.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.956)
- **Top Global Matches:** file_cluster_4: 6.956, file_cluster_6: 10.209, file_cluster_16: 13.525
- **Magnitude:** 5143.42 | **LOC:** 8134 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 0.089; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (68.4%), Guard Balance (formerly Safety Score) (56.1%)
- **Documentation Coverage:** 97.7273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PackBlocks` **(Many-Argument Workhorses)** (Impact: 262.9)
    * *Intent:* /// <summary> /// Do a pass to eliminate blocks without statements that can be merged with predecess...
  * `MarkReachableBlocks` **(Many-Argument Workhorses)** (Impact: 170.9)
  * `HandleObjectOrCollectionInitializer` **(Many-Argument Workhorses)** (Impact: 143.5)
  * `VisitForToLoop` **(Many-Argument Workhorses)** (Impact: 139.6)
  * `VisitForEachLoop` **(Many-Argument Workhorses)** (Impact: 105.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 310 instances
* *State Mutation (weighted view):* 1103
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 938`, Structural Keywords (return/def/void/export) `structural_boundaries: 587`, Calls & Signatures With Arguments `args: 370`, Function Declarations `func_start: 302`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 483`, Commented-Out Code `dead_code: 32`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 132`
* *Architecture:* Public / Exported Surface `api: 140`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 198`, Documentation Blocks `doc: 61`, Immutability (const/readonly/final) `immutability_locks: 101`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.089
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.072043
  * `Imports (Out-Degree: 24):` Microsoft.CodeAnalysis.Operations, Microsoft.CodeAnalysis.PooledObjects, Roslyn.Utilities, System, System.Collections.Generic, System.Collections.Immutable, System.Diagnostics, System.Diagnostics.CodeAnalysis...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/Compilers/CSharp/Test/Emit3/Semantics/PrimaryConstructorTests.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 9.449)
- **Top Global Matches:** file_cluster_13: 9.449, file_cluster_16: 9.66, file_cluster_4: 9.979
- **Magnitude:** 5026.5 | **LOC:** 22795 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (63.3%), Guard Balance (formerly Safety Score) (47.6%), Dead Code Surface (formerly Dead Code) (18.3%), Complexity Load (formerly Cognitive Load) (17.1%)
- **Documentation Coverage:** 98.9594% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AssertParameterScope` **(Many-Argument Workhorses)** (Impact: 139.5)
  * `ParameterCapturing_055_ColorColor_Query_Method` **(Many-Argument Workhorses)** (Impact: 66.1)
  * `ParameterScope_MemberData` **(I/O & Config Routines)** (Impact: 49.5)
  * `Handle` **(Compute Cores)** (Impact: 48.6)
  * `Handle` **(Compute Cores)** (Impact: 48.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 135 instances
* *Amplified Cascading Flux:* 175 instances
* *Async & Concurrency (weighted view):* 810
* *State Mutation (weighted view):* 651
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 721`, Structural Keywords (return/def/void/export) `structural_boundaries: 1337`, Calls & Signatures With Arguments `args: 792`, Function Declarations `func_start: 1313`, Class / Struct Declarations `class_start: 851`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 301`, Commented-Out Code `dead_code: 281`, Duplicated Logic `duplicate_logic: 28`, Unreferenced Definitions `unreferenced_by_name: 426`
* *Architecture:* Public / Exported Surface `api: 602`, Async & Concurrency `concurrency: 135`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 91`, Test Assertions `test: 1497`, Locks & Synchronization `sync_locks: 134`, Immutability (const/readonly/final) `immutability_locks: 49`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 18):` Microsoft.CodeAnalysis.CSharp.Symbols, Microsoft.CodeAnalysis.CSharp.Symbols.Retargeting, Microsoft.CodeAnalysis.CSharp.Syntax, Microsoft.CodeAnalysis.CSharp.Test.Utilities, Microsoft.CodeAnalysis.Diagnostics, Microsoft.CodeAnalysis.PooledObjects, Microsoft.CodeAnalysis.Test.Utilities, PrimaryConstructorTests.TestFlags...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Compilers/CSharp/Test/Emit3/Semantics/RecordTests.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.816)
- **Top Global Matches:** file_cluster_13: 8.816, file_cluster_16: 9.486, file_cluster_12: 9.579
- **Magnitude:** 4903.22 | **LOC:** 30628 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.03; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (48.1%), Concurrency Surface (formerly Concurrency) (35.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (25.4%), Dead Code Surface (formerly Dead Code) (17.9%)
- **Documentation Coverage:** 99.5624% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Handle` **(Compute Cores)** (Impact: 48.6)
  * `Handle` **(Compute Cores)** (Impact: 48.0)
  * `Handle11` **(Compute Cores)** (Impact: 48.0)
  * `Handle8` **(Compute Cores)** (Impact: 36.1)
  * `Handle3` **(Compute Cores)** (Impact: 33.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 98 instances
* *Amplified Cascading Flux:* 103 instances
* *Async & Concurrency (weighted view):* 588
* *State Mutation (weighted view):* 461
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 439`, Structural Keywords (return/def/void/export) `structural_boundaries: 1991`, Calls & Signatures With Arguments `args: 1035`, Function Declarations `func_start: 1737`, Class / Struct Declarations `class_start: 1353`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 94`, State Mutation `state_mutation: 255`, Commented-Out Code `dead_code: 370`, TODO / Stub Markers `planned_debt: 28`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 667`
* *Architecture:* Public / Exported Surface `api: 785`, Async & Concurrency `concurrency: 98`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 107`, Test Assertions `test: 1670`, Locks & Synchronization `sync_locks: 98`, Immutability (const/readonly/final) `immutability_locks: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.03
  * `Betweenness (structural):` n/a | `Closeness (structural):` 6.9e-05
  * `Imports (Out-Degree: 24):` Microsoft.CodeAnalysis.CSharp.Symbols, Microsoft.CodeAnalysis.CSharp.Syntax, Microsoft.CodeAnalysis.CSharp.Test.Utilities, Microsoft.CodeAnalysis.Diagnostics, Microsoft.CodeAnalysis.Test.Utilities, Roslyn.Test.Utilities, Roslyn.Utilities, System...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/EditorFeatures/CSharpTest/Completion/CompletionProviders/SymbolCompletionProviderTests.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 10.195)
- **Top Global Matches:** file_cluster_13: 10.195, file_cluster_0: 10.806, file_cluster_15: 10.964
- **Magnitude:** 4771.56 | **LOC:** 14435 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **14**; blast radius 0.084; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Concurrency Surface (formerly Concurrency) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (48.9%)
- **Documentation Coverage:** 99.5845% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `M` **(I/O & Config Routines)** (Impact: 229.0)
  * `M` **(Many-Argument Workhorses)** (Impact: 117.2)
  * `M` **(Many-Argument Workhorses)** (Impact: 117.0)
  * `M` **(Many-Argument Workhorses)** (Impact: 116.8)
  * `M` **(Many-Argument Workhorses)** (Impact: 116.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 30 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 1323
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 1272`, Calls & Signatures With Arguments `args: 1113`, Function Declarations `func_start: 1470`, Class / Struct Declarations `class_start: 988`
* *Risk/State:* State Mutation `state_mutation: 35`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 91`, Unreferenced Definitions `unreferenced_by_name: 569`
* *Architecture:* Public / Exported Surface `api: 770`, Async & Concurrency `concurrency: 1173`, Imports & Includes `import: 86`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 7`, Test Assertions `test: 237`, Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.084
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.065949
  * `Imports (Out-Degree: 12):` Microsoft.CodeAnalysis.CSharp, Microsoft.CodeAnalysis.CSharp.Completion.Providers, Microsoft.CodeAnalysis.CSharp.Shared.Extensions, Microsoft.CodeAnalysis.Completion.Providers, Microsoft.CodeAnalysis.Editor.CSharp.UnitTests.Completion.CompletionProviders, Microsoft.CodeAnalysis.Editor.Implementation.IntelliSense.AsyncCompletion, Microsoft.CodeAnalysis.Test.Utilities, Roslyn.Test.Utilities...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/Compilers/CSharp/Portable/Symbols/Source/SourceMemberContainerSymbol.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.746)
- **Top Global Matches:** file_cluster_4: 7.746, file_cluster_6: 9.828, file_cluster_16: 14.134
- **Magnitude:** 4673.72 | **LOC:** 6209 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **28** in-repo importer(s); it depends on **15**; blast radius 0.22; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (53.5%)
- **Documentation Coverage:** 89.9254% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AddSynthesizedTypeMembersIfNecessary` **(Many-Argument Workhorses)** (Impact: 301.6)
  * `MergePartialMembers` **(Many-Argument Workhorses)** (Impact: 237.6)
  * `AddNonTypeMembers` **(Many-Argument Workhorses)** (Impact: 172.4)
  * `ForceComplete` **(Many-Argument Workhorses)** (Impact: 106.4)
  * `CheckMemberNameConflicts` **(Many-Argument Workhorses)** (Impact: 75.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 318 instances
* *Async & Concurrency (weighted view):* 48
* *State Mutation (weighted view):* 1095
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 999`, Structural Keywords (return/def/void/export) `structural_boundaries: 654`, Calls & Signatures With Arguments `args: 253`, Function Declarations `func_start: 201`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 459`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 144`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 212`, Documentation Blocks `doc: 78`, Locks & Synchronization `sync_locks: 9`, Immutability (const/readonly/final) `immutability_locks: 253`, Resource Cleanup (close/free/dispose) `cleanup: 37`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.22
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.076353
  * `Imports (Out-Degree: 72):` Microsoft.CodeAnalysis, Microsoft.CodeAnalysis.CSharp.Emit, Microsoft.CodeAnalysis.CSharp.Syntax, Microsoft.CodeAnalysis.PooledObjects, Microsoft.CodeAnalysis.Text, Roslyn.Utilities, System, System.Collections.Generic...
  * `Imported By (In-Degree: 28):` (Excluded from Brief to save tokens)

### `src/Compilers/CSharp/Test/Emit3/Semantics/CollectionExpressionTests.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 12.715)
- **Top Global Matches:** file_cluster_13: 12.715, file_cluster_15: 12.962, file_cluster_16: 13.261
- **Magnitude:** 4546.9 | **LOC:** 47661 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 75.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (48.9%), Dead Code Surface (formerly Dead Code) (28.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (21.8%), Connectivity (formerly Api Exposure) (12.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BetterConversionFromExpression_19` **(Many-Argument Workhorses)** (Impact: 36.2)
  * `RefSafety_RefStruct` **(Many-Argument Workhorses)** (Impact: 20.5)
  * `CollectionBuilder_02A` **(Many-Argument Workhorses)** (Impact: 18.4)
  * `BetterConversionFromExpression_01A` **(Many-Argument Workhorses)** (Impact: 18.3)
  * `BuiltInInlineArrayTypes` **(I/O & Config Routines)** (Impact: 17.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 163
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 156`, Structural Keywords (return/def/void/export) `structural_boundaries: 1460`, Calls & Signatures With Arguments `args: 1252`, Function Declarations `func_start: 4342`, Class / Struct Declarations `class_start: 1939`
* *Risk/State:* State Mutation `state_mutation: 139`, Commented-Out Code `dead_code: 888`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 7`, Unreferenced Definitions `unreferenced_by_name: 932`
* *Architecture:* Public / Exported Surface `api: 941`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Test Assertions `test: 1105`, Immutability (const/readonly/final) `immutability_locks: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 23):` Microsoft.CodeAnalysis.CSharp.Symbols, Microsoft.CodeAnalysis.CSharp.Symbols.Retargeting, Microsoft.CodeAnalysis.CSharp.Syntax, Microsoft.CodeAnalysis.CSharp.Test.Utilities, Microsoft.CodeAnalysis.Operations, Microsoft.CodeAnalysis.PooledObjects, Microsoft.CodeAnalysis.Test.Utilities, Roslyn.Test.Utilities...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Compilers/CSharp/Portable/Binder/DecisionDagBuilder.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.547)
- **Top Global Matches:** file_cluster_4: 6.547, file_cluster_6: 9.925, file_cluster_16: 12.749
- **Magnitude:** 4191.62 | **LOC:** 4697 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **11**; blast radius 0.226; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.2%), Complexity Load (formerly Cognitive Load) (50.4%)
- **Documentation Coverage:** 76.6038% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CheckConsistentDecision` **(Many-Argument Workhorses)** (Impact: 209.5)
    * *Intent:* /// <summary> /// Given that the test <paramref name="test"/> has occurred and produced a true/false...
  * `CheckConsistentUnionDecision` **(Many-Argument Workhorses)** (Impact: 177.3)
  * `MakeDecisionDag` **(Many-Argument Workhorses)** (Impact: 119.5)
    * *Intent:* /// <summary> /// Make a <see cref="DecisionDag"/> (state machine) starting with the given set of ca...
  * `RemoveEvaluationAndUpdateTempReferencesCore` **(Many-Argument Workhorses)** (Impact: 87.1)
  * `ExpressionOfTypeMatchesPatternTypeForLearningFromSuccessfulTypeTest` **(Many-Argument Workhorses)** (Impact: 86.3)
    * *Intent:* /// <summary> /// Determine what we can learn from one successful runtime type test about another pl...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 401 instances
* *State Mutation (weighted view):* 1407
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 686`, Structural Keywords (return/def/void/export) `structural_boundaries: 520`, Calls & Signatures With Arguments `args: 217`, Function Declarations `func_start: 190`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 605`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 113`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 179`, Documentation Blocks `doc: 227`, Immutability (const/readonly/final) `immutability_locks: 105`, Resource Cleanup (close/free/dispose) `cleanup: 37`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.226
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.073504
  * `Imports (Out-Degree: 21):` Microsoft.CodeAnalysis.CSharp.Symbols, Microsoft.CodeAnalysis.Collections, Microsoft.CodeAnalysis.PooledObjects, Roslyn.Utilities, System, System.Collections.Generic, System.Collections.Immutable, System.Diagnostics...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `src/Features/CSharpTest/EditAndContinue/TopLevelEditingTests.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 9.323)
- **Top Global Matches:** file_cluster_10: 9.323, file_cluster_13: 9.358, file_cluster_0: 10.66
- **Magnitude:** 4125.84 | **LOC:** 26413 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.7%), Guard Balance (formerly Safety Score) (47.4%), Connectivity (formerly Api Exposure) (13.8%), Mutation Surface (formerly State Flux) (9.2%)
- **Documentation Coverage:** 99.8186% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Record_Property_Delete_ReplacingCustomWithSynthesized_WithBodyAndMethod` **(Callbacks & Closures)** (Impact: 9.0)
  * `Record_Method_Delete_ReplacingSynthesizedWithCustom_ParameterNameChanges` **(Annotated & Test Methods)** (Impact: 8.1)
  * `Method_Modifiers_Update` **(Compute Cores)** (Impact: 6.5)
  * `Property_Modifiers_Update` **(Compute Cores)** (Impact: 6.5)
  * `Indexer_Modifiers_Update` **(Annotated & Test Methods)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 56
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 3292`, Calls & Signatures With Arguments `args: 2758`, Function Declarations `func_start: 1847`, Class / Struct Declarations `class_start: 774`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 26`, TODO / Stub Markers `planned_debt: 19`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 1157`
* *Architecture:* Public / Exported Surface `api: 1159`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 63`, Documentation Blocks `doc: 7`, Test Assertions `test: 1042`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` Microsoft.CodeAnalysis.CSharp.Symbols, Microsoft.CodeAnalysis.CSharp.Syntax, Microsoft.CodeAnalysis.CSharp.UnitTests, Microsoft.CodeAnalysis.Differencing, Microsoft.CodeAnalysis.EditAndContinue, Microsoft.CodeAnalysis.EditAndContinue.UnitTests, Microsoft.CodeAnalysis.Emit, Microsoft.CodeAnalysis.Shared.Extensions...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Compilers/CSharp/Portable/Parser/Lexer.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.151)
- **Top Global Matches:** file_cluster_8: 6.151, file_cluster_6: 11.955, file_cluster_4: 20.531
- **Magnitude:** 4013.02 | **LOC:** 4862 | **CtrlFlow:** 37.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **10**; blast radius 0.364; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.7%), Guard Balance (formerly Safety Score) (67.3%)
- **Documentation Coverage:** 81.1966% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ScanSyntaxToken` **(Compute Cores)** (Impact: 192.3)
  * `ScanXmlCrefToken` **(Compute Cores)** (Impact: 181.4)
    * *Intent:* /// <summary> /// Scan a single cref attribute token. Assumes that leading trivia has already /// be...
  * `ScanNumericLiteral` **(Many-Argument Workhorses)** (Impact: 157.1)
  * `Create` **(Many-Argument Workhorses)** (Impact: 130.1)
  * `LexSyntaxTrivia` **(Many-Argument Workhorses)** (Impact: 121.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 468 instances
* *State Mutation (weighted view):* 1479
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1229`, Structural Keywords (return/def/void/export) `structural_boundaries: 276`, Calls & Signatures With Arguments `args: 111`, Function Declarations `func_start: 107`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 543`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 12`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 110`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.364
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.078959
  * `Imports (Out-Degree: 30):` Microsoft.CodeAnalysis.PooledObjects, Microsoft.CodeAnalysis.Syntax.InternalSyntax, Microsoft.CodeAnalysis.Text, Roslyn.Utilities, System, System.Diagnostics, System.Diagnostics.CodeAnalysis, System.Globalization...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `src/Compilers/CSharp/Test/Semantic/Semantics/RefFieldTests.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.566)
- **Top Global Matches:** file_cluster_13: 7.566, file_cluster_15: 8.536, file_cluster_2: 8.644
- **Magnitude:** 3942.84 | **LOC:** 32280 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 0.032; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Dead Code Surface (formerly Dead Code) (60.7%), Guard Balance (formerly Safety Score) (48.9%), Connectivity (formerly Api Exposure) (12.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (12.0%)
- **Documentation Coverage:** 97.5537% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RefAssignValueScopeMismatch_02` **(Compute Cores)** (Impact: 14.7)
  * `LocalScope_01_Deconstruction` **(I/O & Config Routines)** (Impact: 14.5)
  * `LocalScope_01_Deconstruction_Script` **(I/O & Config Routines)** (Impact: 14.5)
  * `UseUpdatedEscapeRules` **(Many-Argument Workhorses)** (Impact: 13.4)
    * *Intent:* /// <summary> /// Use updated escape rules with either -langversion:11 or higher, or /// with System...
  * `LocalScope_01_OutVar` **(I/O & Config Routines)** (Impact: 13.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 386
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 136`, Structural Keywords (return/def/void/export) `structural_boundaries: 1941`, Calls & Signatures With Arguments `args: 1319`, Function Declarations `func_start: 3459`, Class / Struct Declarations `class_start: 1097`
* *Risk/State:* State Mutation `state_mutation: 274`, Commented-Out Code `dead_code: 1092`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 17`, Unreferenced Definitions `unreferenced_by_name: 683`
* *Architecture:* Public / Exported Surface `api: 691`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 56`, Test Assertions `test: 880`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.032
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000137
  * `Imports (Out-Degree: 21):` Microsoft.CodeAnalysis.CSharp.Symbols, Microsoft.CodeAnalysis.CSharp.Symbols.Metadata.PE, Microsoft.CodeAnalysis.CSharp.Symbols.Retargeting, Microsoft.CodeAnalysis.CSharp.Syntax, Microsoft.CodeAnalysis.CSharp.Test.Utilities, Microsoft.CodeAnalysis.Test.Utilities, Roslyn.Test.Utilities, Roslyn.Utilities...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/Compilers/CSharp/Portable/Binder/Binder_Conversions.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.059)
- **Top Global Matches:** file_cluster_8: 6.059, file_cluster_6: 14.243, file_cluster_4: 22.928
- **Magnitude:** 3818.32 | **LOC:** 4308 | **CtrlFlow:** 27.3% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **10**; blast radius 0.118; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.2%)
- **Documentation Coverage:** 87.156% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CreateConversion` **(Many-Argument Workhorses)** (Impact: 443.9)
  * `DoUncheckedConversion` **(Compute Cores)** (Impact: 408.3)
  * `createConversion` **(Many-Argument Workhorses)** (Impact: 171.1)
  * `HasCollectionExpressionApplicableAddMethod` **(Many-Argument Workhorses)** (Impact: 133.4)
  * `MemberGroupFinalValidationAccessibilityChecks` **(Many-Argument Workhorses)** (Impact: 96.1)
    * *Intent:* /// through a variable or value, or a base-access. If neither of these requirements is true, a bindi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 165 instances
* *State Mutation (weighted view):* 577
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 745`, Structural Keywords (return/def/void/export) `structural_boundaries: 597`, Calls & Signatures With Arguments `args: 124`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 247`, Commented-Out Code `dead_code: 8`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 154`, Documentation Blocks `doc: 74`, Immutability (const/readonly/final) `immutability_locks: 43`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.118
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.077157
  * `Imports (Out-Degree: 47):` Microsoft.CodeAnalysis.CSharp.Symbols, Microsoft.CodeAnalysis.CSharp.Syntax, Microsoft.CodeAnalysis.Collections, Microsoft.CodeAnalysis.PooledObjects, Roslyn.Utilities, System, System.Collections.Immutable, System.Diagnostics...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `src/Compilers/CSharp/Portable/Binder/Semantics/OverloadResolution/OverloadResolution.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.802)
- **Top Global Matches:** file_cluster_6: 8.802, file_cluster_8: 12.087, file_cluster_4: 15.554
- **Magnitude:** 3813.74 | **LOC:** 4795 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **11**; blast radius 0.057; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.8%), Complexity Load (formerly Cognitive Load) (57.1%), Debt Markers (formerly Tech Debt) (12.9%)
- **Documentation Coverage:** 93.8596% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BetterFunctionMember` **(Many-Argument Workhorses)** (Impact: 294.4)
  * `IsApplicable` **(Many-Argument Workhorses)** (Impact: 186.1)
  * `BetterConversionTargetCore` **(Many-Argument Workhorses)** (Impact: 156.7)
  * `AddMemberToCandidateSet` **(Many-Argument Workhorses)** (Impact: 114.6)
  * `BetterConversionFromExpression` **(Many-Argument Workhorses)** (Impact: 104.3)
    * *Intent:* // Determine whether t1 or t2 is a better conversion target from node.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 293 instances
* *State Mutation (weighted view):* 946
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 705`, Structural Keywords (return/def/void/export) `structural_boundaries: 455`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 98`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 70`, State Mutation `state_mutation: 360`, Commented-Out Code `dead_code: 9`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 31`, Immutability (const/readonly/final) `immutability_locks: 57`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.057
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.068185
  * `Imports (Out-Degree: 29):` Microsoft.Cci, Microsoft.CodeAnalysis.CSharp.Symbols, Microsoft.CodeAnalysis.Collections, Microsoft.CodeAnalysis.PooledObjects, Microsoft.CodeAnalysis.Symbols, Roslyn.Utilities, System, System.Collections.Generic...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `src/Compilers/CSharp/Portable/Compilation/CSharpSemanticModel.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.214)
- **Top Global Matches:** file_cluster_4: 8.214, file_cluster_16: 10.465, file_cluster_15: 11.24
- **Magnitude:** 3769.86 | **LOC:** 5538 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **12**; blast radius 0.079; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.4%), Complexity Load (formerly Cognitive Load) (46.9%)
- **Documentation Coverage:** 37.6316% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetSemanticSymbols` **(Many-Argument Workhorses)** (Impact: 368.0)
    * *Intent:* // Get the symbols and possible method or property group associated with a bound node, as // they sh...
  * `GetTypeInfoForNode` **(Many-Argument Workhorses)** (Impact: 154.4)
    * *Intent:* // Gets the semantic info from a specific bound node and a set of diagnostics // lowestBoundNode: Th...
  * `GetMethodGroupSemanticSymbols` **(Many-Argument Workhorses)** (Impact: 121.3)
    * *Intent:* // Get the symbols and possible method group associated with a method group bound node, as // they s...
  * `LookupSymbolsInternal` **(Many-Argument Workhorses)** (Impact: 89.0)
    * *Intent:* /// scope and accessibility.</param> /// <param name="container">The container to search for symbols...
  * `GetSymbolInfoForNode` **(Many-Argument Workhorses)** (Impact: 66.5)
    * *Intent:* // Gets the semantic info from a specific bound node and a set of diagnostics // lowestBoundNode: Th...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 302 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 992
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 783`, Structural Keywords (return/def/void/export) `structural_boundaries: 512`, Calls & Signatures With Arguments `args: 265`, Function Declarations `func_start: 231`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 388`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 39`
* *Architecture:* Public / Exported Surface `api: 157`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 170`, Documentation Blocks `doc: 1096`, Immutability (const/readonly/final) `immutability_locks: 77`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.079
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.058106
  * `Imports (Out-Degree: 37):` Microsoft.CodeAnalysis.CSharp.Symbols, Microsoft.CodeAnalysis.CSharp.Syntax, Microsoft.CodeAnalysis.Collections, Microsoft.CodeAnalysis.PooledObjects, Microsoft.CodeAnalysis.Text, Roslyn.Utilities, System, System.Collections.Generic...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `src/Compilers/CSharp/Portable/Binder/Binder.ValueChecks.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.956)
- **Top Global Matches:** file_cluster_4: 5.956, file_cluster_6: 9.696, file_cluster_16: 11.914
- **Magnitude:** 3765.62 | **LOC:** 5946 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **9**; blast radius 0.117; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (41.9%)
- **Documentation Coverage:** 83.0189% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CheckValEscape` **(Many-Argument Workhorses)** (Impact: 314.9)
    * *Intent:* /// <summary> /// A counterpart to the GetValEscape, which validates if given escape demand can be m...
  * `CheckRefEscape` **(Many-Argument Workhorses)** (Impact: 259.3)
    * *Intent:* /// <summary> /// A counterpart to the GetRefEscape, which validates if given escape demand can be m...
  * `CheckValueKind` **(Many-Argument Workhorses)** (Impact: 213.5)
    * *Intent:* /// <summary> /// The purpose of this method is to determine if the expression satisfies desired cap...
  * `GetValEscape` **(Many-Argument Workhorses)** (Impact: 158.7)
    * *Intent:* /// <summary> /// Computes the widest scope depth to which the given expression can escape by value....
  * `GetRefEscape` **(Compute Cores)** (Impact: 135.2)
    * *Intent:* /// <summary> /// Computes the widest scope depth to which the given expression can escape by refere...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 146 instances
* *State Mutation (weighted view):* 519
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 951`, Structural Keywords (return/def/void/export) `structural_boundaries: 783`, Calls & Signatures With Arguments `args: 198`, Function Declarations `func_start: 146`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 227`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 86`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 191`, Documentation Blocks `doc: 244`, Immutability (const/readonly/final) `immutability_locks: 77`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.077063
  * `Imports (Out-Degree: 24):` Microsoft.CodeAnalysis.CSharp.Symbols, Microsoft.CodeAnalysis.CSharp.Syntax, Microsoft.CodeAnalysis.PooledObjects, Roslyn.Utilities, System, System.Collections.Immutable, System.Diagnostics, System.Diagnostics.CodeAnalysis...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/Features/CSharp/Portable/BraceCompletion/BracketBraceCompletionService.cs` (CSHARP) | Magnitude: 29.74 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Imports & Includes (import: 11), Calls & Signatures With Arguments (args: 10)
- `src/RoslynAnalyzers/Utilities/Compiler/Extensions/INamedTypeSymbolExtensions.cs` (CSHARP) | Magnitude: 35.44 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Documentation Blocks (doc: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Branches & Conditionals (branch: 6)
- `src/Workspaces/SharedUtilitiesAndExtensions/Workspace/Core/Simplification/SimplificationHelpers.cs` (CSHARP) | Magnitude: 61.76 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Variable Declarations (core_var_decl: 15), Branches & Conditionals (branch: 12)
- `src/Analyzers/Core/CodeFixes/AddParameter/AbstractAddParameterCodeFixProvider.cs` (CSHARP) | Magnitude: 254.98 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 415), Structural Keywords (return/def/void/export) (structural_boundaries: 139), Variable Declarations (core_var_decl: 79), Branches & Conditionals (branch: 53)
- `src/Analyzers/Core/CodeFixes/UseCollectionExpression/AbstractUseCollectionExpressionCodeFixProvider.cs` (CSHARP) | Magnitude: 12.04 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Private Scope (private/static/_name) (encapsulation: 7), Immutability (const/readonly/final) (immutability_locks: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `src/Test/PdbUtilities/EditAndContinue/EditAndContinueTest.GenerationVerifier.cs` (CSHARP) | Magnitude: 143.9 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 254), Calls & Signatures With Arguments (args: 101), Closures & Lambdas (closures: 54), Function Declarations (func_start: 43)
- `src/VisualStudio/Core/Def/EditorConfigSettings/NamingStyle/ViewModel/ColumnViewModels/NamingStylesSeverityViewModel.cs` (CSHARP) | Magnitude: 19.04 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Calls & Signatures With Arguments (args: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 8)
- `src/Compilers/Core/CodeAnalysisTest/CachingLookupTests.cs` (CSHARP) | Magnitude: 202.14 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 295), Variable Declarations (core_var_decl: 75), snake_case Names (design_snake_case: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 51)
- `src/LanguageServer/ExternalAccess/VisualDiagnostics/Internal/VisualDiagnosticsServiceFactory.cs` (CSHARP) | Magnitude: 46.92 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 12), Calls & Signatures With Arguments (args: 11)
- `src/Dependencies/CodeAnalysis.Debugging/CustomDebugInfoEncoder.cs` (CSHARP) | Magnitude: 67.54 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 172), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Calls & Signatures With Arguments (args: 18), Public / Exported Surface (api: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `src/LanguageServer/Protocol/Protocol/OptionalVersionedTextDocumentIdentifier.cs` (CSHARP) | Magnitude: 33.1 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Documentation Blocks (doc: 12), Branches & Conditionals (branch: 8)
- `src/Compilers/CSharp/Portable/Syntax/InternalSyntax/SyntaxTrivia.cs` (CSHARP) | Magnitude: 52.82 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Public / Exported Surface (api: 17), Calls & Signatures With Arguments (args: 16)
- `src/Compilers/CSharp/Portable/Symbols/CustomModifier.cs` (CSHARP) | Magnitude: 48.08 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Public / Exported Surface (api: 16), Calls & Signatures With Arguments (args: 13)
- `src/Analyzers/CSharp/CodeFixes/MakeRefStruct/MakeRefStructCodeFixProvider.cs` (CSHARP) | Magnitude: 21.74 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Variable Declarations (core_var_decl: 13), Imports & Includes (import: 10)
- `src/Compilers/Core/Portable/Text/SourceHashAlgorithms.cs` (CSHARP) | Magnitude: 51.28 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Calls & Signatures With Arguments (args: 21), Variable Declarations (core_var_decl: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/Dependencies/Contracts/ExperimentalAttribute.cs` (CSHARP) | Magnitude: 7.26 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Documentation Blocks (doc: 26), Space Indentation (indent_spaces: 21), Bitwise Operations (bitwise_ops: 11), Preprocessor Directives & Macros (macros: 5)
- `src/RoslynAnalyzers/PerformanceSensitiveAnalyzers/UnitTests/TypeConversionAllocationAnalyzerTests.cs` (CSHARP) | Magnitude: 123.56 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 599), Function Declarations (func_start: 78), Variable Declarations (core_var_decl: 40), Async & Concurrency (concurrency: 38)
- `src/Analyzers/CSharp/CodeFixes/UseIsNullCheck/CSharpUseIsNullCheckForCastAndEqualityOperatorCodeFixProvider.cs` (CSHARP) | Magnitude: 35.44 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Imports & Includes (import: 16), Calls & Signatures With Arguments (args: 12)
- `src/LanguageServer/Microsoft.CodeAnalysis.LanguageServer/LanguageServerExportProviderBuilder.cs` (CSHARP) | Magnitude: 58.46 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Private Scope (private/static/_name) (encapsulation: 11), Calls & Signatures With Arguments (args: 10)
- `src/Analyzers/CSharp/Analyzers/RemoveUnusedParametersAndValues/CSharpRemoveUnusedParametersAndValuesDiagnosticAnalyzer.cs` (CSHARP) | Magnitude: 40.82 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Calls & Signatures With Arguments (args: 12), Private Scope (private/static/_name) (encapsulation: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `src/Tools/ExternalAccess/Razor/Features/Remote/JsonSerializableDocumentId.cs` (CSHARP) | Magnitude: 0.01 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 3), Public / Exported Surface (api: 3)
- `src/Compilers/Core/CodeAnalysisTest/Collections/ImmutableSegmentedDictionaryBuilderTest.cs` (CSHARP) | Magnitude: 100.34 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 246), Test Assertions (test: 96), Structural Keywords (return/def/void/export) (structural_boundaries: 42), State Mutation (state_mutation: 40)
- `src/Compilers/CSharp/Test/Emit/CodeGen/PatternTests.cs` (CSHARP) | Magnitude: 584.5 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5742), Function Declarations (func_start: 502), Variable Declarations (core_var_decl: 449), Structural Keywords (return/def/void/export) (structural_boundaries: 342)
- `src/Dependencies/Contracts/ExceptionUtilities.cs` (CSHARP) | Magnitude: 13.02 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Documentation Blocks (doc: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 4)
- `src/VisualStudio/Core/Def/FindReferences/Entries/AbstractItemEntry.cs` (CSHARP) | Magnitude: 13.94 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 6), Variable Declarations (core_var_decl: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/Compilers/CSharp/Portable/Lowering/LocalRewriter/LocalRewriter_Field.cs` (CSHARP) | Magnitude: 62.08 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 15), Branches & Conditionals (branch: 13)
- `src/EditorFeatures/Core/FindUsages/BufferedFindUsagesContext.cs` (CSHARP) | Magnitude: 165.16 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 155), Structural Keywords (return/def/void/export) (structural_boundaries: 70), Async & Concurrency (concurrency: 53), Branches & Conditionals (branch: 19)
- `src/Test/PdbUtilities/Reader/MethodDebugInfoBytes.cs` (CSHARP) | Magnitude: 72.56 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 23), State Mutation (state_mutation: 19), Variable Declarations (core_var_decl: 13)
- `src/EditorFeatures/CSharp/EventHookup/EventHookupCommandHandler_SessionCancellingCommands.cs` (CSHARP) | Magnitude: 8.12 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 3)
- `src/VisualStudio/Core/Def/Preview/SpanChange.cs` (CSHARP) | Magnitude: 45.88 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 13), State Mutation (state_mutation: 13), Public / Exported Surface (api: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/ExpressionEvaluator/Core/Test/ResultProvider/Debugger/Engine/DkmClrDebuggerBrowsableAttribute.cs` (CSHARP) | Magnitude: 7.42 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Public / Exported Surface (api: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Class / Struct Declarations (class_start: 2)
- `src/VisualStudio/Core/Def/Packaging/PackageInstallerService.ProjectState.cs` (CSHARP) | Magnitude: 17.8 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Immutability (const/readonly/final) (immutability_locks: 8), Public / Exported Surface (api: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `src/Compilers/Test/Core/Metadata/MetadataReaderUtils.cs` (CSHARP) | Magnitude: 339.36 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 448), Structural Keywords (return/def/void/export) (structural_boundaries: 133), Calls & Signatures With Arguments (args: 81), Variable Declarations (core_var_decl: 72)
- `src/Workspaces/Core/Portable/Rename/Renamer.cs` (CSHARP) | Magnitude: 118.48 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 127), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Documentation Blocks (doc: 22), Branches & Conditionals (branch: 20)
- `src/LanguageServer/Protocol/LanguageServerProtocolResources.Designer.cs` (CSHARP) | Magnitude: 16.84 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Documentation Blocks (doc: 40), Private Scope (private/static/_name) (encapsulation: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/Compilers/Core/Portable/SourceGeneration/GeneratedSourceText.cs` (CSHARP) | Magnitude: 8.34 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 4), Imports & Includes (import: 4)
- `src/Features/Core/Portable/RQName/Nodes/RQType.cs` (CSHARP) | Magnitude: 4.28 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 1)
- `src/Compilers/CSharp/Portable/Symbols/PublicModel/SourceAssemblySymbol.cs` (CSHARP) | Magnitude: 7.04 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Calls & Signatures With Arguments (args: 4), Public / Exported Surface (api: 4), Private Scope (private/static/_name) (encapsulation: 4)
- `src/ExpressionEvaluator/Core/Source/ResultProvider/Helpers/RawStringDataItem.cs` (CSHARP) | Magnitude: 5.86 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 3), Documentation Blocks (doc: 3)
- `src/Features/Core/Portable/Debugging/DebugDataTipInfo.cs` (CSHARP) | Magnitude: 6.24 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/Compilers/CSharp/Portable/Symbols/Attributes/WellKnownAttributeData/TypeWellKnownAttributeData.cs` (CSHARP) | Magnitude: 20.86 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Preprocessor Directives & Macros (macros: 4), Public / Exported Surface (api: 3)
- `src/Compilers/CSharp/Test/Semantic/Semantics/ScriptTestFixtures.cs` (CSHARP) | Magnitude: 19.1 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Public / Exported Surface (api: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Class / Struct Declarations (class_start: 6)
- `src/Compilers/Test/Core/CultureContext.cs` (CSHARP) | Magnitude: 9.3 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Public / Exported Surface (api: 3), State Mutation (state_mutation: 3)
- `src/EditorFeatures/Core/CodeDefinitionWindow/CodeDefinitionWindowLocation.cs` (CSHARP) | Magnitude: 12.56 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 1), Class / Struct Declarations (class_start: 1), Public / Exported Surface (api: 1)
- `src/LanguageServer/Protocol/Handler/PullHandlers/PreviousPullResult.cs` (CSHARP) | Magnitude: 12.56 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 1), Class / Struct Declarations (class_start: 1), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/Workspaces/CSharp/Portable/CodeGeneration/CSharpSyntaxGenerator.cs` (CSHARP) | Magnitude: 2517.98 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3063), Branches & Conditionals (branch: 706), Structural Keywords (return/def/void/export) (structural_boundaries: 623), Calls & Signatures With Arguments (args: 571)
- `src/Dependencies/Collections/Internal/ThrowHelper.cs` (CSHARP) | Magnitude: 148.92 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 287), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Calls & Signatures With Arguments (args: 48), Branches & Conditionals (branch: 39)
- `src/ExpressionEvaluator/Core/Source/ResultProvider/ResultProvider.cs` (CSHARP) | Magnitude: 609.78 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 960), Branches & Conditionals (branch: 118), Variable Declarations (core_var_decl: 114), Structural Keywords (return/def/void/export) (structural_boundaries: 108)
- `src/Compilers/CSharp/Test/Symbol/Symbols/Source/DeclaringSyntaxNodeTests.cs` (CSHARP) | Magnitude: 205.8 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 538), Variable Declarations (core_var_decl: 147), Structural Keywords (return/def/void/export) (structural_boundaries: 118), snake_case Names (design_snake_case: 115)
- `src/Compilers/CSharp/Portable/Symbols/Source/ConstantEvaluationHelpers.cs` (CSHARP) | Magnitude: 230.58 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 243), Structural Keywords (return/def/void/export) (structural_boundaries: 87), State Mutation (state_mutation: 53), Variable Declarations (core_var_decl: 41)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `src/LanguageServer/ProtocolUnitTests/Diagnostics/PullDiagnosticTests.cs` (CSHARP) | Magnitude: 1166.36 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1717), Structural Keywords (return/def/void/export) (structural_boundaries: 844), Variable Declarations (core_var_decl: 531), Async & Concurrency (concurrency: 483)
- `src/Workspaces/Core/Portable/Options/PerLanguageOption.cs` (CSHARP) | Magnitude: 45.6 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Calls & Signatures With Arguments (args: 16), Defensive Checks (assert/try/guards) (safety: 16), Public / Exported Surface (api: 12)
- `src/Features/Core/Portable/ReplaceMethodWithProperty/AbstractReplaceMethodWithPropertyService.cs` (CSHARP) | Magnitude: 38.46 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Calls & Signatures With Arguments (args: 8), Generics & Type Parameters (generics: 7)
- `src/RoslynAnalyzers/Utilities/Compiler/PooledObjects/PooledConcurrentDictionary.cs` (CSHARP) | Magnitude: 38.4 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Generics & Type Parameters (generics: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 10)
- `src/Compilers/Core/Portable/Syntax/SyntaxList.cs` (CSHARP) | Magnitude: 36.52 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Private Scope (private/static/_name) (encapsulation: 22), Generics & Type Parameters (generics: 14), Calls & Signatures With Arguments (args: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/Features/CSharp/Portable/BraceCompletion/CurlyBraceCompletionService.cs` (CSHARP) | Magnitude: 141.08 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 181), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Branches & Conditionals (branch: 43), Calls & Signatures With Arguments (args: 22)
- `src/Features/CSharp/Portable/UsePatternMatching/CSharpIsAndCastCheckWithoutNameDiagnosticAnalyzer.cs` (CSHARP) | Magnitude: 138.66 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 174), Structural Keywords (return/def/void/export) (structural_boundaries: 71), Variable Declarations (core_var_decl: 34), Branches & Conditionals (branch: 24)
- `src/Features/Core/Portable/IntroduceVariable/AbstractIntroduceVariableService.State.cs` (CSHARP) | Magnitude: 214.16 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 223), Structural Keywords (return/def/void/export) (structural_boundaries: 76), Branches & Conditionals (branch: 45), Variable Declarations (core_var_decl: 29)
- `eng/common/tools.ps1` (POWERSHELL) | Magnitude: 880.2 | Delta: **0.148** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 566), State Mutation (state_mutation: 202), Branches & Conditionals (branch: 179), Structural Keywords (return/def/void/export) (structural_boundaries: 70)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `src/Workspaces/MSBuild/Test/Utilities/DotNetSdkMSBuildInstalled.cs` (CSHARP) | Magnitude: 28.14 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Defensive Checks (assert/try/guards) (safety: 10), Branches & Conditionals (branch: 8)
- `src/RoslynAnalyzers/PerformanceSensitiveAnalyzers/UnitTests/CallSiteImplicitAllocationAnalyzerTests.cs` (CSHARP) | Magnitude: 31.96 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 153), Function Declarations (func_start: 19), Class / Struct Declarations (class_start: 11), Variable Declarations (core_var_decl: 11)
- `src/RoslynAnalyzers/PublicApiAnalyzers/Core/Analyzers/PublicApiFile.cs` (CSHARP) | Magnitude: 21.42 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 4), Variable Declarations (core_var_decl: 4)
- `src/RoslynAnalyzers/Utilities/Compiler/Options/ValueUsageInfo.cs` (CSHARP) | Magnitude: 13.6 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Documentation Blocks (doc: 36), Space Indentation (indent_spaces: 24), Bitwise Operations (bitwise_ops: 9), Variable Declarations (core_var_decl: 9)
- `src/VisualStudio/ExternalAccess/FSharp/Structure/FSharpBlockSpan.cs` (CSHARP) | Magnitude: 27.4 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Documentation Blocks (doc: 18), Public / Exported Surface (api: 11), Variable Declarations (core_var_decl: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/Compilers/CSharp/Portable/Lowering/LocalRewriter/LocalRewriter_LockStatement.cs` (CSHARP) | Magnitude: 68.88 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 161), Variable Declarations (core_var_decl: 26), camelCase Names (design_camel_case: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 15)
- `src/Features/Core/Portable/GenerateEqualsAndGetHashCodeFromMembers/GenerateEqualsAndHashWithDialogCodeAction.cs` (CSHARP) | Magnitude: 33.32 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Variable Declarations (core_var_decl: 20), Immutability (const/readonly/final) (immutability_locks: 13)
- `src/EditorFeatures/Core/Tagging/AbstractAsynchronousTaggerProvider.TagSource_TagsChanged.cs` (CSHARP) | Magnitude: 29.76 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Branches & Conditionals (branch: 10), Imports & Includes (import: 9)
- `src/Features/CSharp/Portable/Completion/KeywordRecommenders/FieldKeywordRecommender.cs` (CSHARP) | Magnitude: 23.98 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 6), Imports & Includes (import: 4)
- `src/Features/CSharp/Portable/Organizing/Organizers/ModifiersOrganizer.Comparer.cs` (CSHARP) | Magnitude: 18.86 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 8), Private Scope (private/static/_name) (encapsulation: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/LanguageServer/Protocol.TestUtilities/LanguageServer/AbstractLanguageServerProtocolTests.cs` -> Churn: **82.34%** | Cog Load: 59.7055% | Debt: 93.0631%
- `src/Workspaces/CoreTestUtilities/Workspaces/TestWorkspace`1.cs` -> Churn: **81.46%** | Cog Load: 26.6169% | Debt: 93.1619%
- `src/LanguageServer/Microsoft.CodeAnalysis.LanguageServer/HostWorkspace/LanguageServerProjectSystem.cs` -> Churn: **81.0%** | Cog Load: 93.5253% | Debt: 68.9269%
- `src/LanguageServer/Microsoft.CodeAnalysis.LanguageServer/HostWorkspace/WorkspaceProjectFactoryService.cs` -> Churn: **80.15%** | Cog Load: 27.6684% | Debt: 99.9729%
- `src/VisualStudio/Core/Def/ProjectSystem/BrokeredService/WorkspaceProject.cs` -> Churn: **78.78%** | Cog Load: 100.0% | Debt: 99.9999%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/EditorFeatures/CSharpTest/CompleteStatement/CSharpCompleteStatementCommandHandlerTests.cs` -> **DoctorKrolic** (100.0% isolated ownership) | Magnitude: 11095.36
- `src/Features/Core/Portable/EditAndContinue/AbstractEditAndContinueAnalyzer.cs` -> **cui** (100.0% isolated ownership) | Magnitude: 6336.4
- `src/Compilers/Core/Portable/Operations/ControlFlowGraphBuilder.cs` -> **Julien Couvreur** (100.0% isolated ownership) | Magnitude: 5143.42
- `src/Compilers/CSharp/Portable/Binder/DecisionDagBuilder.cs` -> **AlekseyTs** (100.0% isolated ownership) | Magnitude: 4191.62
- `src/Compilers/CSharp/Test/Emit3/Semantics/OutVarTests.cs` -> **Stephan Bauer** (100.0% isolated ownership) | Magnitude: 3745.68

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/ExpressionEvaluator/Core/Source/ResultProvider/SystemHelpers.cs` -> **Severity: 12.056** (Embedded: 0.2446 * Error Risk: 49.2858%)
- `src/Compilers/Core/Portable/InternalUtilities/Debug.cs` -> **Severity: 8.742** (Embedded: 0.1493 * Error Risk: 58.5714%)
- `src/Compilers/Core/Portable/InternalUtilities/Hash.cs` -> **Severity: 8.414** (Embedded: 0.1373 * Error Risk: 61.2824%)
- `src/Dependencies/PooledObjects/ObjectPool`1.cs` -> **Severity: 8.167** (Embedded: 0.1385 * Error Risk: 58.9478%)
- `src/Dependencies/PooledObjects/ArrayBuilder.cs` -> **Severity: 7.778** (Embedded: 0.1274 * Error Risk: 61.0715%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/ExpressionEvaluator/Core/Source/ResultProvider/SystemHelpers.cs` -> **Severity: 6722.7** (Blast Radius: 67.227 * Doc Risk: 100.0%)
- `src/Scripting/CoreTestUtilities/ObjectFormatterFixtures/Custom.cs` -> **Severity: 1416.5** (Blast Radius: 14.165 * Doc Risk: 100.0%)
- `src/Dependencies/Contracts/Contract.InterpolatedStringHandlers.cs` -> **Severity: 1383.4** (Blast Radius: 13.834 * Doc Risk: 100.0%)
- `src/Features/CSharpTest/RemoveUnnecessaryCast/RemoveUnnecessaryCastTests_AsTests.cs` -> **Severity: 1238.8** (Blast Radius: 12.388 * Doc Risk: 100.0%)
- `src/Dependencies/Collections/Specialized/SpecializedCollections.Empty.Dictionary.cs` -> **Severity: 823.6** (Blast Radius: 8.236 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 2411 literal sites + 17 sites through wrappers = 2428
- **`panics_and_aborts`:** 8711 literal sites + 44 sites through wrappers = 8755

- `SetValueForIsNullComparisonOperator` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `src/RoslynAnalyzers/Utilities/FlowAnalysis/FlowAnalysis/Framework/DataFlow/DataFlowOperationVisitor.cs`
- `IsStringProperty` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `src/Compilers/Core/Portable/Symbols/Attributes/CommonAttributeData.cs`
- `ReportUnhandledException` (function, debug_prints, primitive): 4 call sites in 1 files -- `src/Interactive/Host/Interactive/Core/InteractiveHost.Service.cs`
- `SetValueForEqualsOrNotEqualsComparisonOperator` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `src/RoslynAnalyzers/Utilities/FlowAnalysis/FlowAnalysis/Framework/DataFlow/DataFlowOperationVisitor.cs`
- `ThrowDestinationTooShort` (function, panics_and_aborts, primitive): 3 call sites in 2 files -- `src/Compilers/Core/Portable/Hashing/NonCryptographicHashAlgorithm.cs`
- `IsReachableBlockData` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `src/RoslynAnalyzers/Utilities/FlowAnalysis/FlowAnalysis/Framework/DataFlow/DataFlowOperationVisitor.cs`
- `LogCore` (function, debug_prints, primitive): 2 call sites in 1 files -- `src/Tools/BuildValidator/DemoLogger.cs`
- `StartTrackingPredicatedData` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `src/RoslynAnalyzers/Utilities/FlowAnalysis/FlowAnalysis/Framework/DataFlow/DataFlowOperationVisitor.cs`
- `ThrowArgumentItemNullException` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `src/Workspaces/SharedUtilitiesAndExtensions/Compiler/Core/Utilities/PublicContract.cs`
- `ThrowFailedTransferExceptionForCapture` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `src/Workspaces/CoreTestUtilities/TestExportJoinableTaskContext+DenyExecutionSynchronizationContext.cs`
- `WithChangedOptionInternal` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `src/Workspaces/Core/Portable/Options/OptionSet.cs`
- `WriteLine` (function, debug_prints, primitive): 2 call sites in 1 files -- `src/Tools/AnalyzerRunner/Program.cs`
*(+22 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 646025 call pairs -- scoped 33.9%, unique 0.5%, ambiguous 50.4%, external 15.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| csharp | 644638 | 33.9% | 0.5% | 50.5% | 15.2% |
| powershell | 777 | 19.8% | 4.5% | 0.0% | 75.7% |
| shell | 499 | 29.1% | 2.8% | 0.4% | 67.7% |
| python | 110 | 11.8% | 0.0% | 0.0% | 88.2% |
| fsharp | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 11529 source files by call graph, 0 headers by include count, 3040 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/Dependencies/Threading/YieldAwaitableExtensions.cs` | 1591 | 4275 | 3406 |
| `src/Dependencies/Contracts/Contract.cs` | 796 (+134 possible) | 1359 | 1705 |
| `src/Compilers/Core/Portable/Syntax/SyntaxNode.cs` | 534 (+275 possible) | 3248 | 833 |
| `src/Dependencies/Contracts/ExceptionUtilities.cs` | 531 (+444 possible) | 1082 | 579 |
| `src/Workspaces/SharedUtilitiesAndExtensions/Workspace/Core/Extensions/DocumentExtensions.cs` | 363 (+8 possible) | 520 | 326 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| aiohttp | 1 | 1 | 0 |
| zstandard | 1 | 1 | 0 |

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
