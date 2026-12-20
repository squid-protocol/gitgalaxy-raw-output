# ARCHITECTURAL_BRIEF: PowerShell
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/PowerShell/PowerShell` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2177 analyzed artifact(s), 611123 LOC.
- **Load-bearing artifact:** `src/System.Management.Automation/utils/assert.cs` -- 370 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/Microsoft.PowerShell.ConsoleHost/host/msh/ConsoleHost.cs` -- pulls in 29 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/System.Management.Automation/engine/CommandCompletion/CompletionCompleters.cs` at magnitude 7581.64 (structural weight, not risk).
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
| Total Artifacts | 2674 |
| Analyzed Artifacts (Scanned) | 2177 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 497 |
| Total LOC | 611123 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 81.4% |
| Dominant Lang | CSHARP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5003 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1202 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 20.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.3075 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 158 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CSHARP | 1341 | 494139 | 61.6% |
| POWERSHELL | 555 | 106080 | 25.5% |
| MARKDOWN | 99 | 0 | 4.5% |
| XML | 80 | 0 | 3.7% |
| YAML | 39 | 2403 | 1.8% |
| JSON | 30 | 6734 | 1.4% |
| SHELL | 13 | 1293 | 0.6% |
| PLAINTEXT | 11 | 0 | 0.5% |
| CSV | 7 | 386 | 0.3% |
| BATCH | 1 | 1 | 0.0% |
| DOCKERFILE | 1 | 87 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 2151 |
| utf-8 | bom | 26 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Encapsulated Accessors Files 24%, Declarative / Non-Code 21%, Data / Markup / Trivial 14%, State Mutators Files 10%, Large Core Modules (3) 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2067 | 94.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 110 | 5.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 497*

**Composition by Extension & Reason:**
- `.resx`: 166x Unsupported Format (.resx)
- `.yml`: 80x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: build), 1x Excluded (Saturation: Line 59 exceeds 500 chars)
- `.png`: 61x Excluded (Explicitly Denied Extension: '.png'), 2x Excluded (Explicitly Denied Extension: '.PNG')
- `.csproj`: 33x Unsupported Format (.csproj), 8x Excluded (Unsupported Extension: '.csproj')
- `no_extension`: 13x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Unsupported Format (.undeterminable)
- `.xaml`: 16x Unsupported Format (.xaml)
- `.json`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (ignored directory: .vscode), 1x Excluded (Massive Static Asset Blob: 4630 LOC)
- `.cab`: 12x Excluded (Explicitly Denied Extension: '.cab')
- `.zip`: 10x Excluded (Explicitly Denied Extension: '.zip')
- `.ico`: 6x Excluded (Explicitly Denied Extension: '.ico')
- `.mof`: 6x Excluded (Unsupported Extension: '.mof')
- `.config`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cs`: 1x Excluded (Machine-Generated Source Code Signature: 2159 LOC), 1x Excluded (Machine-Generated Source Code Signature: 2240 LOC), 1x Excluded (Machine-Generated Source Code Signature: 10111 LOC)
- `.props`: 3x Excluded (Unsupported Extension: '.props')
- `.sln`: 2x Excluded (Unsupported Extension: '.sln'), 1x Unsupported Format (.sln)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 14.1 | 9.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 93.8 | 41.2 | 49.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 20.6 | 7.8 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 19.4 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 84.1 | 3.4 | 3.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 4.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 43.3 | 16.8 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 84.7 | 0.6 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.5 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 0.9 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 31.9 | 3.4 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 7406 | 774 | 8 | `tools/packaging/packaging.psm1` |
| cleanup | 2065 | 445 | 2 | `test/powershell/Modules/Microsoft.PowerShell.Utility/Implicit.Remoting.Tests.ps1` |
| guards | 55849 | 1537 | 65 | `src/System.Management.Automation/engine/parser/Compiler.cs` |
| danger | 8858 | 943 | 11 | `tools/packaging/packaging.psm1` |
| concurrency | 2256 | 337 | 2 | `test/powershell/Modules/Microsoft.PowerShell.Utility/Foreach-Object-Parallel.Tests.ps1` |
| connectivity | 30540 | 1413 | 34 | `src/Microsoft.PowerShell.Commands.Management/commands/management/GetComputerInfoCommand.cs` |
| io | 1833 | 278 | 1 | `test/powershell/Modules/Microsoft.PowerShell.Utility/WebCmdlets.Tests.ps1` |
| crypto | 0 | 0 | 0 | - |
| ipc | 531 | 81 | 0 | `test/powershell/Modules/Microsoft.PowerShell.Utility/WebCmdlets.Tests.ps1` |
| time | 627 | 178 | 0 | `test/powershell/Modules/Microsoft.PowerShell.Utility/Get-Date.Tests.ps1` |
| serialization | 616 | 40 | 0 | `test/powershell/Modules/Microsoft.PowerShell.Utility/ConvertTo-Json.Tests.ps1` |
| regex | 1403 | 268 | 1 | `test/powershell/Modules/Microsoft.PowerShell.Utility/WebCmdlets.Tests.ps1` |
| events | 4084 | 443 | 4 | `tools/packaging/packaging.psm1` |
| tests | 25619 | 485 | 31 | `test/powershell/Modules/Microsoft.PowerShell.Utility/WebCmdlets.Tests.ps1` |
| docs | 139189 | 1192 | 158 | `src/System.Management.Automation/engine/parser/ast.cs` |
| debt | 1400 | 322 | 1 | `tools/AttackSurfaceAnalyzer/Summarize-AsaResults.ps1` |
| mutation | 139752 | 1794 | 149 | `src/System.Management.Automation/engine/CommandCompletion/CompletionCompleters.cs` |
| dead_code | 5821 | 1113 | 6 | `src/System.Management.Automation/engine/parser/Compiler.cs` |
| credential | 76 | 29 | 0 | `tools/packaging/packaging.psm1` |
| threat | 30 | 8 | 0 | `test/powershell/Modules/Microsoft.PowerShell.Management/FileSystemProviderExtended.Tests.ps1` |
| ml_ai | 171 | 71 | 0 | `src/Microsoft.PowerShell.ConsoleHost/host/msh/ConsoleControl.cs` |
| ui | 221 | 55 | 0 | `src/Microsoft.Management.UI.Internal/ManagementList/ManagementList/ManagementList.Generated.cs` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **2.5**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `test/powershell/Modules/Microsoft.PowerShell.Utility/WebCmdlets.Tests.ps1` (Hits: 203)
- `src/System.Management.Automation/namespaces/FileSystemProvider.cs` (Hits: 63)
- `test/powershell/Modules/Microsoft.PowerShell.Management/Get-Content.Tests.ps1` (Hits: 59)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **assert.cs** (`src/System.Management.Automation/utils/assert.cs`) — 370 inbound connections
2. **cmdlet.cs** (`src/System.Management.Automation/engine/cmdlet.cs`) — 256 inbound connections
3. **MshTraceSource.cs** (`src/System.Management.Automation/utils/MshTraceSource.cs`) — 251 inbound connections
4. **StringUtil.cs** (`src/Microsoft.PowerShell.LocalAccounts/LocalAccounts/StringUtil.cs`) — 210 inbound connections
5. **MshObject.cs** (`src/System.Management.Automation/engine/MshObject.cs`) — 135 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ConsoleHost.cs** (`src/Microsoft.PowerShell.ConsoleHost/host/msh/ConsoleHost.cs`) — 29 outbound dependencies
2. **serialization.cs** (`src/System.Management.Automation/engine/serialization.cs`) — 26 outbound dependencies
3. **CompletionCompleters.cs** (`src/System.Management.Automation/engine/CommandCompletion/CompletionCompleters.cs`) — 25 outbound dependencies
4. **LanguagePrimitives.cs** (`src/System.Management.Automation/engine/LanguagePrimitives.cs`) — 24 outbound dependencies
5. **ImportModuleCommand.cs** (`src/System.Management.Automation/engine/Modules/ImportModuleCommand.cs`) — 24 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `LoadModuleManifest` **(Many-Argument Workhorses)** (@ `src/System.Management.Automation/engine/Modules/ModuleCmdletBase.cs`) -> Impact: **1533.3** | LOC: 2053
  * *Intent:* /// Routine to process the module manifest data language script. /// </summary> /// <param name="moduleManifestPath">The path to the manifest file.</p...
- `GetResultHelper` **(Many-Argument Workhorses)** (@ `src/System.Management.Automation/engine/CommandCompletion/CompletionAnalysis.cs`) -> Impact: **662.4** | LOC: 808
- `Start-PSPackage` **(Many-Argument Workhorses)** (@ `tools/packaging/packaging.psm1`) -> Impact: **461.0** | LOC: 711
- `SetValueImpl` **(Compute Cores)** (@ `src/System.Management.Automation/engine/runtime/MutableTuple.cs`) -> Impact: **455.4** | LOC: 135
- `NativeCommandArgumentCompletion` **(Many-Argument Workhorses)** (@ `src/System.Management.Automation/engine/CommandCompletion/CompletionCompleters.cs`) -> Impact: **446.1** | LOC: 403
- `Start-PSBuild` **(Many-Argument Workhorses)** (@ `build.psm1`) -> Impact: **445.6** | LOC: 481
- `ToString` **(Many-Argument Workhorses)** (@ `src/System.Management.Automation/engine/MshObject.cs`) -> Impact: **420.5** | LOC: 1170
  * *Intent:* /// If the BaseObject is not null we try enumerating. If that fails we try the BaseObject's ToString. /// </param> /// <param name="separator">The sep...
- `Start-PSPackage` **(Many-Argument Workhorses)** (@ `test/perf/benchmarks/assets/compiler.test.ps1`) -> Impact: **367.1** | LOC: 525
- `GetMessage` **(Many-Argument Workhorses)** (@ `src/System.Management.Automation/CoreCLR/EventResource.cs`) -> Impact: **361.5** | LOC: 579
  * *Intent:* /// <summary> /// Gets the message resource id for the specified event id. /// </summary> /// <param name="eventId">The event id for the message resou...
- `Start-PSPester` **(Many-Argument Workhorses)** (@ `build.psm1`) -> Impact: **355.9** | LOC: 363

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/System.Management.Automation/engine` | 147 | 51851.76 | 14.21% | 32.2% |
| `src/System.Management.Automation/engine/parser` | 18 | 26758.22 | 31.53% | 41.28% |
| `src/System.Management.Automation/engine/CommandCompletion` | 8 | 12248.54 | 26.07% | 19.09% |
| `src/System.Management.Automation/namespaces` | 33 | 11825.81 | 9.71% | 33.54% |
| `src/Microsoft.PowerShell.Commands.Utility/commands/utility` | 90 | 11474.1 | 12.87% | 24.44% |
| `src/System.Management.Automation/engine/Modules` | 16 | 11331.74 | 23.06% | 29.83% |
| `src/Microsoft.PowerShell.Commands.Management/commands/management` | 52 | 10637.06 | 12.91% | 27.68% |
| `src/System.Management.Automation/engine/hostifaces` | 33 | 10379.42 | 17.2% | 41.8% |
| `src/System.Management.Automation/engine/remoting/commands` | 28 | 9557.1 | 16.99% | 22.19% |
| `test/powershell/Modules/Microsoft.PowerShell.Utility` | 121 | 8964.6 | 11.34% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/System.Management.Automation/CoreCLR/CorePsStub.cs` -> **100.0%** Exposure
- `src/System.Management.Automation/engine/ComInterop/Errors.cs` -> **100.0%** Exposure
- `src/System.Management.Automation/engine/parser/PreOrderVisitor.cs` -> **100.0%** Exposure
- `src/System.Management.Automation/engine/remoting/client/remotingprotocol.cs` -> **100.0%** Exposure
- `src/System.Management.Automation/engine/remoting/common/PSSessionConfigurationTypeOption.cs` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `.github/skills/analyze-pester-failures/scripts/analyze-pr-test-failures.ps1` -> **100.0%** Exposure
- `assets/MicrosoftUpdate/RegisterMicrosoftUpdate.ps1` -> **100.0%** Exposure
- `build.psm1` -> **100.0%** Exposure
- `dsc/pwsh.profile.resource.ps1` -> **100.0%** Exposure
- `src/Modules/Windows/Microsoft.PowerShell.Security/Security.types.ps1xml` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/System.Management.Automation/utils/tracing/TracingGen.cs` -> **82** Orphaned Functions | **0** Duplicates
- `src/System.Management.Automation/engine/CommandCompletion/CompletionCompleters.cs` -> **71** Orphaned Functions | **4** Duplicates
- `test/xUnit/csharp/test_CommandLineParser.cs` -> **67** Orphaned Functions | **2** Duplicates
- `src/System.Management.Automation/engine/parser/TypeInferenceVisitor.cs` -> **65** Orphaned Functions | **0** Duplicates
- `src/System.Management.Automation/engine/parser/PreOrderVisitor.cs` -> **64** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `test/powershell/Modules/Microsoft.PowerShell.Security/TestData/CatalogTestData/CatalogTestFile2.xml` -> **100.0%** Exposure
- `test/powershell/Modules/Microsoft.PowerShell.Security/CmsMessage.Tests.ps1` -> **94.8688%** Exposure
- `test/powershell/Modules/Microsoft.PowerShell.Security/CmsMessage2.Tests.ps1` -> **88.341%** Exposure
- `src/System.Management.Automation/security/SecuritySupport.cs` -> **19.5611%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `10` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `7403` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/System.Management.Automation/engine/CommandCompletion/CompletionCompleters.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.235)
- **Top Global Matches:** file_cluster_6: 6.235, file_cluster_4: 11.079, file_cluster_8: 14.654
- **Magnitude:** 7581.64 | **LOC:** 9263 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **25**; blast radius 0.266; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.5%), Complexity Load (formerly Cognitive Load) (54.2%)
- **Documentation Coverage:** 82.7298% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `NativeCommandArgumentCompletion` **(Many-Argument Workhorses)** (Impact: 446.1)
  * `CompleteCommandArgument` **(Many-Argument Workhorses)** (Impact: 220.7)
  * `CompleteHashtableKey` **(Many-Argument Workhorses)** (Impact: 208.8)
  * `CompleteMember` **(Many-Argument Workhorses)** (Impact: 158.5)
  * `EscapeCharIfNeeded` **(Many-Argument Workhorses)** (Impact: 147.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 677 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 2201
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1703`, Structural Keywords (return/def/void/export) `structural_boundaries: 1007`, Calls & Signatures With Arguments `args: 287`, Function Declarations `func_start: 230`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 847`, Commented-Out Code `dead_code: 2`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 71`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 158`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 386`, Documentation Blocks `doc: 273`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.266
  * `Betweenness (structural):` 0.001611 | `Closeness (structural):` 0.067198
  * `Imports (Out-Degree: 31):` Microsoft.Management.Infrastructure, Microsoft.Management.Infrastructure.Options, Microsoft.PowerShell, Microsoft.PowerShell.Cim, Microsoft.PowerShell.Commands, Microsoft.PowerShell.Commands.Internal.Format, System.Buffers, System.Collections...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/engine/Modules/ModuleCmdletBase.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.116)
- **Top Global Matches:** file_cluster_6: 7.116, file_cluster_4: 10.478, file_cluster_8: 16.287
- **Magnitude:** 5846.62 | **LOC:** 7495 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **21**; blast radius 0.922; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.6%), Complexity Load (formerly Cognitive Load) (39.7%)
- **Documentation Coverage:** 44.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LoadModuleManifest` **(Many-Argument Workhorses)** (Impact: 1533.3)
    * *Intent:* /// Routine to process the module manifest data language script. /// </summary> /// <param name="mod...
  * `LoadModule` **(Many-Argument Workhorses)** (Impact: 299.9)
    * *Intent:* /// <summary> /// Load a module from a file... /// </summary> /// <param name="parentModule">The par...
  * `LoadBinaryModule` **(Many-Argument Workhorses)** (Impact: 252.6)
    * *Intent:* /// <param name="assemblyToLoad">The assembly to load so no lookup need be done.</param> /// <param ...
  * `LoadModuleNamedInManifest` **(Many-Argument Workhorses)** (Impact: 195.1)
  * `ImportModuleMembers` **(Many-Argument Workhorses)** (Impact: 160.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 485 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 1630
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1038`, Structural Keywords (return/def/void/export) `structural_boundaries: 333`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 89`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 660`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 85`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 140`, Documentation Blocks `doc: 527`, Locks & Synchronization `sync_locks: 10`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.922
  * `Betweenness (structural):` 0.008003 | `Closeness (structural):` 0.09074
  * `Imports (Out-Degree: 41):` Microsoft.PowerShell.Cmdletization, System, System.Collections, System.Collections.Generic, System.Collections.ObjectModel, System.Diagnostics, System.Diagnostics.CodeAnalysis, System.Globalization...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/engine/runtime/Binding/Binders.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.395)
- **Top Global Matches:** file_cluster_4: 5.395, file_cluster_16: 9.764, file_cluster_15: 11.029
- **Magnitude:** 4874.6 | **LOC:** 7952 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **21**; blast radius 2.542; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (58.4%), Guard Balance (formerly Safety Score) (56.9%)
- **Documentation Coverage:** 92.9705% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetPSMemberInfo` **(Many-Argument Workhorses)** (Impact: 155.0)
  * `InvokeMethod` **(Many-Argument Workhorses)** (Impact: 135.6)
  * `FallbackSetMember` **(Many-Argument Workhorses)** (Impact: 123.2)
  * `FallbackInvokeMember` **(Many-Argument Workhorses)** (Impact: 104.7)
  * `BinaryNumericOp` **(Many-Argument Workhorses)** (Impact: 85.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 394 instances
* *Async & Concurrency (weighted view):* 48
* *State Mutation (weighted view):* 1342
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 963`, Structural Keywords (return/def/void/export) `structural_boundaries: 1041`, Calls & Signatures With Arguments `args: 350`, Function Declarations `func_start: 268`, Class / Struct Declarations `class_start: 37`
* *Risk/State:* State Mutation `state_mutation: 554`, Commented-Out Code `dead_code: 31`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* Public / Exported Surface `api: 203`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 233`, Documentation Blocks `doc: 113`, Locks & Synchronization `sync_locks: 37`, Immutability (const/readonly/final) `immutability_locks: 62`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.542
  * `Betweenness (structural):` 0.007539 | `Closeness (structural):` 0.107568
  * `Imports (Out-Degree: 17):` System.Buffers, System.Collections, System.Collections.Concurrent, System.Collections.Generic, System.Collections.Specialized, System.Data, System.Dynamic, System.Globalization...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/engine/parser/ast.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.573)
- **Top Global Matches:** file_cluster_16: 7.573, file_cluster_0: 8.361, file_cluster_15: 8.917
- **Magnitude:** 4814.18 | **LOC:** 10846 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **31** in-repo importer(s); it depends on **15**; blast radius 1.941; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.4%), Complexity Load (formerly Cognitive Load) (25.9%)
- **Documentation Coverage:** 47.0167% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ToStringForSerialization` **(Many-Argument Workhorses)** (Impact: 48.2)
  * `InternalVisit` **(Compute Cores)** (Impact: 36.4)
  * `IsImportCommand` **(Many-Argument Workhorses)** (Impact: 35.7)
    * *Intent:* /// <summary> /// </summary> /// <param name="stmt"></param> /// <param name="resourceModulePairsToI...
  * `SwitchStatementAst` **(Many-Argument Workhorses)** (Impact: 33.0)
    * *Intent:* /// <param name="extent">The extent of the statement, from the label or switch keyword to the closin...
  * `ScriptBlockAst` **(Many-Argument Workhorses)** (Impact: 31.5)
    * *Intent:* /// This construction uses explicitly named begin/process/end/clean blocks. /// </summary> /// <para...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 434 instances
* *Async & Concurrency (weighted view):* 44
* *State Mutation (weighted view):* 1437
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 803`, Structural Keywords (return/def/void/export) `structural_boundaries: 968`, Calls & Signatures With Arguments `args: 441`, Function Declarations `func_start: 462`, Class / Struct Declarations `class_start: 98`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 569`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 12`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 761`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 202`, Documentation Blocks `doc: 2823`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 39`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.941
  * `Betweenness (structural):` 0.005129 | `Closeness (structural):` 0.101995
  * `Imports (Out-Degree: 23):` Microsoft.PowerShell, Microsoft.PowerShell.Commands, System.Collections, System.Collections.Generic, System.Collections.ObjectModel, System.Diagnostics.CodeAnalysis, System.Globalization, System.Linq...
  * `Imported By (In-Degree: 31):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/engine/parser/Parser.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.945)
- **Top Global Matches:** file_cluster_6: 5.945, file_cluster_4: 10.759, file_cluster_8: 14.702
- **Magnitude:** 4713.36 | **LOC:** 8280 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **32** in-repo importer(s); it depends on **16**; blast radius 2.614; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.6%), Guard Balance (formerly Safety Score) (57.7%)
- **Documentation Coverage:** 89.4231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SwitchStatementRule` **(Many-Argument Workhorses)** (Impact: 130.0)
  * `ConfigurationStatementRule` **(Many-Argument Workhorses)** (Impact: 123.7)
  * `DynamicKeywordStatementRule` **(Many-Argument Workhorses)** (Impact: 115.3)
    * *Intent:* /// <summary> /// Parse a dynamic keyword statement which will be either of the form /// keyword [pa...
  * `GetCommandArgument` **(Many-Argument Workhorses)** (Impact: 104.4)
  * `ClassMemberRule` **(Many-Argument Workhorses)** (Impact: 101.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 551 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 1802
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1174`, Structural Keywords (return/def/void/export) `structural_boundaries: 484`, Calls & Signatures With Arguments `args: 205`, Function Declarations `func_start: 157`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 700`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 67`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 418`, Documentation Blocks `doc: 130`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.614
  * `Betweenness (structural):` 0.004074 | `Closeness (structural):` 0.105338
  * `Imports (Out-Degree: 19):` Microsoft.PowerShell.DesiredStateConfiguration.Internal, System.Collections, System.Collections.Generic, System.Collections.ObjectModel, System.Diagnostics.Tracing, System.Globalization, System.IO, System.Linq...
  * `Imported By (In-Degree: 32):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/namespaces/FileSystemProvider.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.475)
- **Top Global Matches:** file_cluster_6: 6.475, file_cluster_4: 9.544, file_cluster_8: 16.335
- **Magnitude:** 4005.06 | **LOC:** 9539 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **22**; blast radius 0.548; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.5%), Complexity Load (formerly Cognitive Load) (12.8%)
- **Documentation Coverage:** 43.8053% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `NewItem` **(Many-Argument Workhorses)** (Impact: 214.3)
    * *Intent:* /// Specify "directory" or "container" to create a directory. /// </param> /// <param name="value"> ...
  * `Dir` **(Many-Argument Workhorses)** (Impact: 130.4)
  * `PerformCopyFileFromRemoteSession` **(Many-Argument Workhorses)** (Impact: 82.9)
  * `MoveFileInfoItem` **(Stateful Encapsulated Methods)** (Impact: 75.5)
  * `NormalizeRelativePath` **(Many-Argument Workhorses)** (Impact: 65.2)
    * *Intent:* /// </summary> /// <param name="path"> /// A fully qualifiedpath to an item. The item must exist, //...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 338 instances
* *State Mutation (weighted view):* 1137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 873`, Structural Keywords (return/def/void/export) `structural_boundaries: 348`, Calls & Signatures With Arguments `args: 161`, Function Declarations `func_start: 154`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* State Mutation `state_mutation: 461`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* File & Network I/O `io: 63`, Public / Exported Surface `api: 143`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 354`, Documentation Blocks `doc: 1040`, Immutability (const/readonly/final) `immutability_locks: 58`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.548
  * `Betweenness (structural):` 0.00286 | `Closeness (structural):` 0.080821
  * `Imports (Out-Degree: 29):` Microsoft.Win32.SafeHandles, System, System.Collections, System.Collections.Generic, System.Collections.ObjectModel, System.ComponentModel, System.Diagnostics, System.Diagnostics.CodeAnalysis...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/engine/parser/Compiler.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.269)
- **Top Global Matches:** file_cluster_4: 7.269, file_cluster_16: 10.419, file_cluster_15: 11.193
- **Magnitude:** 3778.08 | **LOC:** 7080 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **18**; blast radius 0.907; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Complexity Load (formerly Cognitive Load) (73.4%), Guard Balance (formerly Safety Score) (57.1%), Debt Markers (formerly Tech Debt) (37.3%)
- **Documentation Coverage:** 96.7359% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `VisitBinaryExpression` **(Compute Cores)** (Impact: 116.4)
  * `GetRedirectedExpression` **(Many-Argument Workhorses)** (Impact: 48.7)
    * *Intent:* // A redirected expression requires extra work because there is no CommandProcessor or PipelineProce...
  * `GetRuntimeDefinedParameter` **(Many-Argument Workhorses)** (Impact: 46.5)
  * `GetSwitchBodyGenerator` **(Many-Argument Workhorses)** (Impact: 45.2)
  * `NewParameterAttribute` **(Compute Cores)** (Impact: 43.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 391 instances
* *State Mutation (weighted view):* 1421
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 663`, Structural Keywords (return/def/void/export) `structural_boundaries: 789`, Calls & Signatures With Arguments `args: 293`, Function Declarations `func_start: 204`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* State Mutation `state_mutation: 639`, Commented-Out Code `dead_code: 69`, TODO / Stub Markers `planned_debt: 17`, Unreferenced Definitions `unreferenced_by_name: 61`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 415`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 328`, Documentation Blocks `doc: 53`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 266`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.907
  * `Betweenness (structural):` 0.006537 | `Closeness (structural):` 0.091798
  * `Imports (Out-Degree: 25):` Microsoft.PowerShell.Commands, System.Collections, System.Collections.Generic, System.Collections.ObjectModel, System.Collections.Specialized, System.Diagnostics, System.Dynamic, System.Globalization...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `src/Microsoft.WSMan.Management/ConfigProvider.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.741)
- **Top Global Matches:** file_cluster_6: 5.741, file_cluster_4: 11.738, file_cluster_8: 13.506
- **Magnitude:** 3618.96 | **LOC:** 6578 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.199; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.4%), Complexity Load (formerly Cognitive Load) (22.9%)
- **Documentation Coverage:** 34.6939% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetChildItemsOrNames` **(Many-Argument Workhorses)** (Impact: 240.1)
    * *Intent:* /// <summary> /// Get the child items or Names. Used by GetChildItems and GetChildNames. /// </summa...
  * `SetItem` **(Many-Argument Workhorses)** (Impact: 158.6)
    * *Intent:* /// <summary> /// This cmdlet is used to set the value of a particular item. /// cd wsman:\localhost...
  * `GetItem` **(Many-Argument Workhorses)** (Impact: 99.5)
    * *Intent:* /// <summary> /// This cmdlet is used to get a particular item. /// cd wsman:\localhost\client> Get-...
  * `GetCorrectCaseOfName` **(Many-Argument Workhorses)** (Impact: 92.5)
  * `NewItemPluginOrPluginChild` **(Many-Argument Workhorses)** (Impact: 92.0)
    * *Intent:* /// <summary> /// This method creates the Plugin and its child items in wsman provider. /// This is ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 351 instances
* *State Mutation (weighted view):* 1246
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 895`, Structural Keywords (return/def/void/export) `structural_boundaries: 304`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 89`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* State Mutation `state_mutation: 544`, Commented-Out Code `dead_code: 33`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 108`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 81`, Documentation Blocks `doc: 723`, Locks & Synchronization `sync_locks: 10`, Immutability (const/readonly/final) `immutability_locks: 58`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.199
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` System, System.Collections, System.Collections.Generic, System.Collections.ObjectModel, System.Diagnostics.CodeAnalysis, System.Globalization, System.IO, System.Management.Automation...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `build.psm1` (POWERSHELL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.06)
- **Top Global Matches:** file_cluster_4: 7.06, file_cluster_6: 10.558, file_cluster_12: 12.608
- **Magnitude:** 3573.62 | **LOC:** 4068 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **2**; blast radius 1.883; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.2%)
- **Documentation Coverage:** 48.6014% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Start-PSBuild` **(Many-Argument Workhorses)** (Impact: 445.6)
  * `Start-PSPester` **(Many-Argument Workhorses)** (Impact: 355.9)
  * `Start-PSBootstrap` **(Many-Argument Workhorses)** (Impact: 171.9)
  * `Install-Dotnet` **(Many-Argument Workhorses)** (Impact: 94.5)
  * `New-PSOptions` **(Many-Argument Workhorses)** (Impact: 80.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 445 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 1529
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 465`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 72`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 639`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 34`, Public / Exported Surface `api: 47`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.883
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.006128
  * `Imports (Out-Degree: 2):` $PSScriptRoot\tools\buildCommon\startNativeExecution.ps1, $PSScriptRoot\tools\wix\wix.psm1
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/engine/parser/tokenizer.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.885)
- **Top Global Matches:** file_cluster_6: 5.885, file_cluster_4: 10.253, file_cluster_8: 15.114
- **Magnitude:** 3549.24 | **LOC:** 5084 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **13**; blast radius 0.391; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.6%), Complexity Load (formerly Cognitive Load) (42.9%)
- **Documentation Coverage:** 85.1613% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ScanVariable` **(Many-Argument Workhorses)** (Impact: 256.2)
    * *Intent:* // Scan a variable - the first character ($ or @) has been consumed already.
  * `TryGetNumberValue` **(Many-Argument Workhorses)** (Impact: 254.5)
  * `ScanNumberHelper` **(Many-Argument Workhorses)** (Impact: 249.2)
    * *Intent:* /// <summary> /// Scans a numeric string to determine its characteristics. /// </summary> /// <param...
  * `NextToken` **(I/O & Config Routines)** (Impact: 198.5)
  * `HandleRequiresParameter` **(Many-Argument Workhorses)** (Impact: 165.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 335 instances
* *State Mutation (weighted view):* 1069
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1049`, Structural Keywords (return/def/void/export) `structural_boundaries: 357`, Calls & Signatures With Arguments `args: 129`, Function Declarations `func_start: 119`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* State Mutation `state_mutation: 399`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* Public / Exported Surface `api: 88`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 90`, Documentation Blocks `doc: 235`, Immutability (const/readonly/final) `immutability_locks: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.391
  * `Betweenness (structural):` 3.3e-05 | `Closeness (structural):` 0.082666
  * `Imports (Out-Degree: 12):` Microsoft.PowerShell.Commands, Microsoft.PowerShell.DesiredStateConfiguration.Internal, System.Collections, System.Collections.Generic, System.Collections.ObjectModel, System.Diagnostics, System.Globalization, System.Linq...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/engine/CoreAdapter.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 8.319)
- **Top Global Matches:** file_cluster_16: 8.319, file_cluster_4: 8.386, file_cluster_0: 10.425
- **Magnitude:** 3127.98 | **LOC:** 6260 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **21**; blast radius 2.217; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.2%), Complexity Load (formerly Cognitive Load) (33.8%)
- **Documentation Coverage:** 62.6943% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `FindBestMethodImpl` **(Many-Argument Workhorses)** (Impact: 208.6)
  * `CompareOverloadCandidates` **(Many-Argument Workhorses)** (Impact: 81.0)
    * *Intent:* /// <summary> /// Compare the 2 methods, determining which method is better. /// </summary> /// <ret...
  * `GetMethodInvoker` **(Many-Argument Workhorses)** (Impact: 76.4)
  * `DoBoxingIfNecessary` **(Many-Argument Workhorses)** (Impact: 47.4)
  * `PopulatePropertyReflectionTable` **(Many-Argument Workhorses)** (Impact: 44.0)
    * *Intent:* /// <summary> /// Called from GetPropertyReflectionTable within a lock to fill the /// property cach...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 263 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 877
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 646`, Structural Keywords (return/def/void/export) `structural_boundaries: 488`, Calls & Signatures With Arguments `args: 276`, Function Declarations `func_start: 226`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 351`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 5`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 134`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 216`, Documentation Blocks `doc: 851`, Locks & Synchronization `sync_locks: 7`, Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.217
  * `Betweenness (structural):` 0.003092 | `Closeness (structural):` 0.108719
  * `Imports (Out-Degree: 13):` Microsoft.PowerShell, System.Collections.Concurrent, System.Collections.Generic, System.Collections.ObjectModel, System.ComponentModel, System.Data, System.Diagnostics, System.Diagnostics.CodeAnalysis...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/engine/serialization.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.789)
- **Top Global Matches:** file_cluster_16: 6.789, file_cluster_15: 8.304, file_cluster_4: 8.542
- **Magnitude:** 3100.76 | **LOC:** 7680 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **49** in-repo importer(s); it depends on **26**; blast radius 4.099; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.1%), Complexity Load (formerly Cognitive Load) (20.7%)
- **Documentation Coverage:** 44.6985% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HandleKnownContainerTypes` **(Many-Argument Workhorses)** (Impact: 60.1)
  * `HandleComplexTypePSObject` **(Many-Argument Workhorses)** (Impact: 51.9)
  * `GetKnownContainerTypeInfo` **(Many-Argument Workhorses)** (Impact: 51.9)
    * *Intent:* /// <summary> /// Checks if source is known container type and returns appropriate /// information. ...
  * `RehydrateCimInstance` **(Defensive Guards)** (Impact: 37.4)
    * *Intent:* // NOTE: Win7 change for refid-s that span multiple xml documents: ADMIN: changelist #226414
  * `RehydrateCimInstanceProperty` **(Many-Argument Workhorses)** (Impact: 37.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 206 instances
* *State Mutation (weighted view):* 958
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 548`, Structural Keywords (return/def/void/export) `structural_boundaries: 393`, Calls & Signatures With Arguments `args: 325`, Function Declarations `func_start: 295`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 546`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 248`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 201`, Documentation Blocks `doc: 1125`, Immutability (const/readonly/final) `immutability_locks: 53`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.099
  * `Betweenness (structural):` 0.005414 | `Closeness (structural):` 0.118361
  * `Imports (Out-Degree: 24):` Microsoft.Management.Infrastructure, Microsoft.Management.Infrastructure.Serialization, Microsoft.PowerShell.Commands, System, System.Collections, System.Collections.Generic, System.Collections.ObjectModel, System.Collections.Specialized...
  * `Imported By (In-Degree: 49):` (Excluded from Brief to save tokens)

### `test/perf/benchmarks/assets/compiler.test.ps1` (POWERSHELL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.513)
- **Top Global Matches:** file_cluster_8: 6.513, file_cluster_6: 15.164, file_cluster_3: 22.418
- **Magnitude:** 2899.12 | **LOC:** 2686 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (72.8%), Complexity Load (formerly Cognitive Load) (44.7%), Connectivity (formerly Api Exposure) (5.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Start-PSPackage` **(Many-Argument Workhorses)** (Impact: 367.1)
  * `Start-PSPester` **(Many-Argument Workhorses)** (Impact: 338.5)
  * `Start-PSBuild` **(Many-Argument Workhorses)** (Impact: 333.2)
  * `New-UnixPackage` **(Many-Argument Workhorses)** (Impact: 156.4)
  * `Start-PSBootstrap` **(Many-Argument Workhorses)** (Impact: 119.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 327 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 1118
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 352`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 464`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.199
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/System.Management.Automation/engine/CommandCompletion/CompletionAnalysis.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.664)
- **Top Global Matches:** file_cluster_6: 7.664, file_cluster_8: 11.911, file_cluster_4: 14.427
- **Magnitude:** 2837.38 | **LOC:** 2944 | **CtrlFlow:** 33.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 0.338; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.0%), Guard Balance (formerly Safety Score) (63.0%)
- **Documentation Coverage:** 85.4839% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetResultHelper` **(Many-Argument Workhorses)** (Impact: 662.4)
  * `GetResultForIdentifier` **(Many-Argument Workhorses)** (Impact: 246.8)
  * `GetResultForEnumPropertyValueOfDSCResource` **(Many-Argument Workhorses)** (Impact: 111.2)
  * `TryGetInferredCompletionsForAssignment` **(Many-Argument Workhorses)** (Impact: 56.7)
  * `CompleteAgainstStatementFlags` **(Many-Argument Workhorses)** (Impact: 54.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 302 instances
* *State Mutation (weighted view):* 1014
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 585`, Structural Keywords (return/def/void/export) `structural_boundaries: 276`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 410`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 194`, Documentation Blocks `doc: 56`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.338
  * `Betweenness (structural):` 0.00011 | `Closeness (structural):` 0.057391
  * `Imports (Out-Degree: 11):` System, System.Collections, System.Collections.Generic, System.Linq, System.Management.Automation.Language, System.Management.Automation.Subsystem, System.Management.Automation.Subsystem.DSC, System.Reflection...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/engine/LanguagePrimitives.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.673)
- **Top Global Matches:** file_cluster_4: 6.673, file_cluster_16: 7.913, file_cluster_15: 9.079
- **Magnitude:** 2696.3 | **LOC:** 5889 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **127** in-repo importer(s); it depends on **24**; blast radius 9.89; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.5%), Complexity Load (formerly Cognitive Load) (17.7%)
- **Documentation Coverage:** 60.8563% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `FigureLanguageConversion` **(Many-Argument Workhorses)** (Impact: 114.5)
  * `FigureConversion` **(Many-Argument Workhorses)** (Impact: 97.6)
  * `SetObjectProperties` **(Many-Argument Workhorses)** (Impact: 80.5)
  * `BaseConvertFrom` **(Many-Argument Workhorses)** (Impact: 80.3)
  * `FigureIEnumerableConstructorConversion` **(Many-Argument Workhorses)** (Impact: 43.7)
    * *Intent:* /// <summary> /// Figure conversion when following conditions are satisfied: /// 1. toType is a clos...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 171 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 606
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 495`, Structural Keywords (return/def/void/export) `structural_boundaries: 488`, Calls & Signatures With Arguments `args: 218`, Function Declarations `func_start: 209`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 264`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 5`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 144`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 260`, Documentation Blocks `doc: 660`, Locks & Synchronization `sync_locks: 9`, Immutability (const/readonly/final) `immutability_locks: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.89
  * `Betweenness (structural):` 0.010918 | `Closeness (structural):` 0.133741
  * `Imports (Out-Degree: 23):` System.Collections, System.Collections.Generic, System.Collections.Specialized, System.ComponentModel, System.Data, System.Diagnostics.CodeAnalysis, System.DirectoryServices, System.Globalization...
  * `Imported By (In-Degree: 127):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/engine/runtime/Operations/MiscOps.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.378)
- **Top Global Matches:** file_cluster_4: 6.378, file_cluster_6: 8.431, file_cluster_16: 12.692
- **Magnitude:** 2532.5 | **LOC:** 3752 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **19**; blast radius 0.855; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.1%), Debt Markers (formerly Tech Debt) (54.2%)
- **Documentation Coverage:** 80.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AddCommand` **(Many-Argument Workhorses)** (Impact: 214.0)
  * `Where` **(Many-Argument Workhorses)** (Impact: 163.3)
    * *Intent:* /// <summary> /// Implements the Where(expression) operation on collections. /// </summary> /// <par...
  * `ForEach` **(Many-Argument Workhorses)** (Impact: 123.0)
    * *Intent:* /// <summary> /// Implements the ForEach() operator. /// </summary> /// <param name="enumerator">The...
  * `GetSteppablePipeline` **(Many-Argument Workhorses)** (Impact: 55.9)
  * `Bind` **(Many-Argument Workhorses)** (Impact: 53.1)
    * *Intent:* // Handle binding file redirection for commands, like: // dir > out
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 241 instances
* *State Mutation (weighted view):* 809
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 520`, Structural Keywords (return/def/void/export) `structural_boundaries: 306`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 327`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 49`
* *Architecture:* Public / Exported Surface `api: 103`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 162`, Documentation Blocks `doc: 157`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.855
  * `Betweenness (structural):` 0.001889 | `Closeness (structural):` 0.095298
  * `Imports (Out-Degree: 31):` Microsoft.PowerShell.Commands, Microsoft.PowerShell.Commands.Internal.Format, System.Collections, System.Collections.Generic, System.Collections.ObjectModel, System.Collections.Specialized, System.Globalization, System.IO...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/engine/InitialSessionState.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.909)
- **Top Global Matches:** file_cluster_4: 6.909, file_cluster_16: 9.135, file_cluster_15: 9.902
- **Magnitude:** 2520.7 | **LOC:** 5683 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **34** in-repo importer(s); it depends on **20**; blast radius 2.195; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.5%), Complexity Load (formerly Cognitive Load) (28.6%)
- **Documentation Coverage:** 44.8505% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AnalyzePSSnapInAssembly` **(Many-Argument Workhorses)** (Impact: 130.4)
  * `AnalyzeModuleAssemblyWithReflection` **(Many-Argument Workhorses)** (Impact: 95.9)
  * `ProcessModulesToImport` **(Many-Argument Workhorses)** (Impact: 83.1)
  * `UpdateFormats` **(Many-Argument Workhorses)** (Impact: 53.4)
    * *Intent:* /// <summary> /// Update the formatting information for a runspace. /// </summary> /// <param name="...
  * `LookupCommands` **(Many-Argument Workhorses)** (Impact: 53.0)
    * *Intent:* /// <summary> /// Helper method to search for commands matching the provided commandPattern. /// Sup...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 198 instances
* *Async & Concurrency (weighted view):* 86
* *State Mutation (weighted view):* 776
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 429`, Structural Keywords (return/def/void/export) `structural_boundaries: 228`, Calls & Signatures With Arguments `args: 185`, Function Declarations `func_start: 174`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* State Mutation `state_mutation: 380`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 239`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 98`, Documentation Blocks `doc: 709`, Locks & Synchronization `sync_locks: 24`, Immutability (const/readonly/final) `immutability_locks: 40`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.195
  * `Betweenness (structural):` 0.007807 | `Closeness (structural):` 0.10021
  * `Imports (Out-Degree: 43):` Microsoft.PowerShell.Commands, System.Collections, System.Collections.Concurrent, System.Collections.Generic, System.Collections.ObjectModel, System.Diagnostics.CodeAnalysis, System.Diagnostics.Tracing, System.IO...
  * `Imported By (In-Degree: 34):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/engine/parser/TypeInferenceVisitor.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.944)
- **Top Global Matches:** file_cluster_4: 5.944, file_cluster_6: 10.614, file_cluster_16: 11.847
- **Magnitude:** 2494.02 | **LOC:** 3339 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (77.6%), Guard Balance (formerly Safety Score) (56.4%)
- **Documentation Coverage:** 88.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `InferTypeFrom` **(Many-Argument Workhorses)** (Impact: 166.8)
  * `TryGetTypeFromMember` **(Many-Argument Workhorses)** (Impact: 124.1)
  * `InferTypesFrom` **(Many-Argument Workhorses)** (Impact: 107.0)
  * `ICustomAstVisitor.VisitBinaryExpression` **(I/O & Config Routines)** (Impact: 90.7)
  * `VisitCommand` **(Defensive Guards)** (Impact: 83.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 213 instances
* *State Mutation (weighted view):* 685
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 635`, Structural Keywords (return/def/void/export) `structural_boundaries: 407`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 135`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 259`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 65`
* *Architecture:* Public / Exported Surface `api: 54`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 158`, Documentation Blocks `doc: 119`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 2.8e-05 | `Closeness (structural):` 0.057244
  * `Imports (Out-Degree: 13):` Microsoft.Management.Infrastructure.CimClass, Microsoft.Management.Infrastructure.CimInstance, Microsoft.PowerShell.Commands, System.Collections, System.Collections.Generic, System.Globalization, System.Linq, System.Management.Automation.Language...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/engine/debugger/debugger.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.642)
- **Top Global Matches:** file_cluster_16: 6.642, file_cluster_0: 8.321, file_cluster_15: 8.344
- **Magnitude:** 2450.06 | **LOC:** 5955 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **18**; blast radius 2.653; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.9%), Complexity Load (formerly Cognitive Load) (26.4%)
- **Documentation Coverage:** 31.4904% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `OnDebuggerStop` **(Many-Argument Workhorses)** (Impact: 40.5)
    * *Intent:* /// <summary> /// Raises the DebuggerStop event. /// </summary>
  * `OnSequencePointHit` **(Compute Cores)** (Impact: 33.1)
  * `ProcessCommand` **(Many-Argument Workhorses)** (Impact: 30.5)
    * *Intent:* /// <summary> /// ProcessCommand. /// </summary> /// <param name="command">PowerShell command.</para...
  * `CreateInvocationInfoFromParent` **(Many-Argument Workhorses)** (Impact: 30.3)
  * `DisplayScript` **(Many-Argument Workhorses)** (Impact: 26.1)
    * *Intent:* /// <summary> /// Executes the list command. /// </summary>
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 199 instances
* *Async & Concurrency (weighted view):* 25
* *State Mutation (weighted view):* 764
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 434`, Structural Keywords (return/def/void/export) `structural_boundaries: 304`, Calls & Signatures With Arguments `args: 264`, Function Declarations `func_start: 254`, Class / Struct Declarations `class_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 366`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 255`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 131`, Documentation Blocks `doc: 1088`, Locks & Synchronization `sync_locks: 36`, Immutability (const/readonly/final) `immutability_locks: 46`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.653
  * `Betweenness (structural):` 0.008439 | `Closeness (structural):` 0.113786
  * `Imports (Out-Degree: 23):` Microsoft.PowerShell.Commands.Internal.Format, System.Collections, System.Collections.Concurrent, System.Collections.Generic, System.Collections.ObjectModel, System.Diagnostics, System.Diagnostics.CodeAnalysis, System.Globalization...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/engine/TypeTable.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.219)
- **Top Global Matches:** file_cluster_4: 6.219, file_cluster_6: 9.323, file_cluster_16: 12.075
- **Magnitude:** 2398.94 | **LOC:** 4780 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **17**; blast radius 2.973; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.4%), Complexity Load (formerly Cognitive Load) (33.8%)
- **Documentation Coverage:** 51.2931% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CheckStandardMembers` **(Many-Argument Workhorses)** (Impact: 105.1)
    * *Intent:* /// Issue appropriate errors and remove members as necessary if: /// - The serialization settings do...
  * `Read_Type` **(I/O & Config Routines)** (Impact: 60.5)
  * `Read_Members` **(Compute Cores)** (Impact: 53.6)
  * `LoadStandardMembersToTypeData` **(Many-Argument Workhorses)** (Impact: 39.3)
    * *Intent:* /// <summary> /// Load the standard members into the passed-in TypeData. /// </summary>
  * `ProcessTypeDataToAdd` **(Many-Argument Workhorses)** (Impact: 34.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 223 instances
* *State Mutation (weighted view):* 846
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 592`, Structural Keywords (return/def/void/export) `structural_boundaries: 285`, Calls & Signatures With Arguments `args: 155`, Function Declarations `func_start: 143`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 400`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 169`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 503`, Immutability (const/readonly/final) `immutability_locks: 41`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.973
  * `Betweenness (structural):` 0.003738 | `Closeness (structural):` 0.113951
  * `Imports (Out-Degree: 19):` System.Collections.Concurrent, System.Collections.Generic, System.Collections.ObjectModel, System.ComponentModel, System.Diagnostics, System.Diagnostics.Debug, System.Globalization, System.IO...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/engine/runtime/MutableTuple.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.158)
- **Top Global Matches:** file_cluster_6: 9.158, file_cluster_4: 12.31, file_cluster_8: 16.785
- **Magnitude:** 2392.8 | **LOC:** 2537 | **CtrlFlow:** 42.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **10**; blast radius 0.795; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.6%), Guard Balance (formerly Safety Score) (63.4%)
- **Documentation Coverage:** 82.1053% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SetValueImpl` **(Compute Cores)** (Impact: 455.4)
  * `SetValueImpl` **(Compute Cores)** (Impact: 230.4)
  * `GetValueImpl` **(Compute Cores)** (Impact: 192.0)
  * `SetValueImpl` **(Compute Cores)** (Impact: 118.0)
  * `GetValueImpl` **(Compute Cores)** (Impact: 98.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 71 instances
* *State Mutation (weighted view):* 584
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 863`, Structural Keywords (return/def/void/export) `structural_boundaries: 455`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* State Mutation `state_mutation: 442`, Commented-Out Code `dead_code: 6`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 181`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 37`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.795
  * `Betweenness (structural):` 7e-05 | `Closeness (structural):` 0.089809
  * `Imports (Out-Degree: 4):` System.CodeDom.Compiler, System.Collections, System.Collections.Concurrent, System.Collections.Generic, System.Globalization, System.Linq, System.Linq.Expressions, System.Management.Automation.Language...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/DscSupport/CimDSCParser.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.612)
- **Top Global Matches:** file_cluster_4: 5.612, file_cluster_6: 8.593, file_cluster_16: 12.77
- **Magnitude:** 2207.36 | **LOC:** 4077 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **20**; blast radius 0.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.1%), Complexity Load (formerly Cognitive Load) (29.6%)
- **Documentation Coverage:** 18.8312% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CreateKeywordFromCimClass` **(Many-Argument Workhorses)** (Impact: 149.9)
    * *Intent:* /// <summary> /// A method to generate a keyword from a CIM class object. This is used for DSC. /// ...
  * `LoadResourcesFromModule` **(Many-Argument Workhorses)** (Impact: 94.7)
    * *Intent:* /// <summary> /// Load DSC resources from specified module. /// </summary> /// <param name="scriptEx...
  * `ConvertCimInstanceToObject` **(Many-Argument Workhorses)** (Impact: 73.0)
    * *Intent:* /// <summary> /// Convert Cim Instance representing Resource desired state to Powershell Class Objec...
  * `ImportResourcePostParse` **(Compute Cores)** (Impact: 71.3)
    * *Intent:* // This function is called after parsing the Import-DscResource keyword and it's arguments, but befo...
  * `MapTypeToMofType` **(Many-Argument Workhorses)** (Impact: 66.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 185 instances
* *State Mutation (weighted view):* 634
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 445`, Structural Keywords (return/def/void/export) `structural_boundaries: 334`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 264`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* File & Network I/O `io: 28`, Public / Exported Surface `api: 67`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 89`, Documentation Blocks `doc: 472`, Immutability (const/readonly/final) `immutability_locks: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.342
  * `Betweenness (structural):` 0.00032 | `Closeness (structural):` 0.082536
  * `Imports (Out-Degree: 16):` Microsoft.Management.Infrastructure, Microsoft.Management.Infrastructure.Generic, Microsoft.Management.Infrastructure.Serialization, Microsoft.PowerShell.Commands, Microsoft.PowerShell.SecureStringHelper, System, System.Collections, System.Collections.Generic...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/engine/CmdletParameterBinderController.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.245)
- **Top Global Matches:** file_cluster_6: 6.245, file_cluster_8: 12.624, file_cluster_4: 12.744
- **Magnitude:** 2178.3 | **LOC:** 4654 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 0.349; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.7%), Complexity Load (formerly Cognitive Load) (24.6%)
- **Documentation Coverage:** 19.5122% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetMissingMandatoryParameters` **(Many-Argument Workhorses)** (Impact: 225.9)
    * *Intent:* /// more than one valid parameter sets and the unbound mandatory parameters are not /// consistent a...
  * `GetDefaultParameterValuePairs` **(Compute Cores)** (Impact: 69.0)
    * *Intent:* /// <summary> /// Get all available default parameter value pairs. /// </summary> /// <returns>Retur...
  * `ValidateParameterSets` **(Many-Argument Workhorses)** (Impact: 55.7)
    * *Intent:* /// </param> /// <param name="setDefault"> /// If true, the default parameter set will be selected i...
  * `BindParameter` **(Many-Argument Workhorses)** (Impact: 54.0)
    * *Intent:* /// </summary> /// <param name="argument"> /// The argument to be bound. /// </param> /// <param nam...
  * `BindParameter` **(Many-Argument Workhorses)** (Impact: 50.7)
    * *Intent:* /// The metadata for the parameter to bind the argument to. /// </param> /// <param name="flags"> //...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 236 instances
* *State Mutation (weighted view):* 791
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 503`, Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 319`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 79`, Documentation Blocks `doc: 569`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.349
  * `Betweenness (structural):` 0.000647 | `Closeness (structural):` 0.075205
  * `Imports (Out-Degree: 22):` System.Collections, System.Collections.Generic, System.Collections.ObjectModel, System.Diagnostics.CodeAnalysis, System.Globalization, System.Linq, System.Management.Automation.Host, System.Management.Automation.Internal...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/cimSupport/cmdletization/xml/CoreCLR/cmdlets-over-objects.xmlSerializer.autogen.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.976)
- **Top Global Matches:** file_cluster_9: 6.976, file_cluster_16: 8.554, file_cluster_15: 10.009
- **Magnitude:** 2171.46 | **LOC:** 6689 | **CtrlFlow:** 35.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.222; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.7%), Guard Balance (formerly Safety Score) (62.7%)
- **Documentation Coverage:** 99.0566% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ToXmlQualifiedName` **(Stateful Encapsulated Methods)** (Impact: 15.3)
  * `UnknownNode` **(Stateful Encapsulated Methods)** (Impact: 15.1)
  * `CurrentTag` **(Stateful Encapsulated Methods)** (Impact: 10.0)
  * `ShrinkArray` **(Stateful Encapsulated Methods)** (Impact: 9.6)
  * `ReadString` **(Stateful Encapsulated Methods)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 346 instances
* *State Mutation (weighted view):* 1598
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1491`, Structural Keywords (return/def/void/export) `structural_boundaries: 304`, Calls & Signatures With Arguments `args: 148`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 906`, Commented-Out Code `dead_code: 4`, Unreferenced Definitions `unreferenced_by_name: 38`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.222
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.061556
  * `Imports (Out-Degree: 0):` System, System.Collections, System.Globalization, System.Xml, System.Xml.Schema
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/System.Management.Automation/namespaces/LocationGlobber.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.498)
- **Top Global Matches:** file_cluster_8: 5.498, file_cluster_6: 13.135, file_cluster_4: 21.884
- **Magnitude:** 1919.12 | **LOC:** 4733 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **5**; blast radius 0.809; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.5%), Complexity Load (formerly Cognitive Load) (12.3%)
- **Documentation Coverage:** 7.4074% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GenerateRelativePath` **(Many-Argument Workhorses)** (Impact: 117.3)
    * *Intent:* /// If <paramref name="path"/> or <paramref name="drive"/> is null. /// </exception> /// <exception ...
  * `ExpandMshGlobPath` **(Many-Argument Workhorses)** (Impact: 112.0)
    * *Intent:* /// processing the <paramref name="path"/>. /// </exception> /// <exception cref="ItemNotFoundExcept...
  * `ExpandGlobPath` **(Many-Argument Workhorses)** (Impact: 98.7)
    * *Intent:* /// <exception cref="InvalidOperationException"> /// If the <paramref name="path"/> starts with "~" ...
  * `ResolveDriveQualifiedPath` **(Many-Argument Workhorses)** (Impact: 71.3)
  * `GenerateNewPSPathsWithGlobLeaf` **(Many-Argument Workhorses)** (Impact: 64.2)
    * *Intent:* /// </exception> /// <exception cref="ProviderInvocationException"> /// If the provider associated w...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 167 instances
* *State Mutation (weighted view):* 574
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 375`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 240`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 1321`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.809
  * `Betweenness (structural):` 0.000614 | `Closeness (structural):` 0.083944
  * `Imports (Out-Degree: 13):` System.Collections.Generic, System.Collections.ObjectModel, System.Management.Automation, System.Management.Automation.Provider, System.Text
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/System.Management.Automation/engine/remoting/commands/runspacerepository.cs` (CSHARP) | Magnitude: 11.68 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Documentation Blocks (doc: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 4)
- `src/System.Management.Automation/engine/interpreter/Interpreter.cs` (CSHARP) | Magnitude: 38.98 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Documentation Blocks (doc: 18), Public / Exported Surface (api: 16), Private Scope (private/static/_name) (encapsulation: 15)
- `src/System.Management.Automation/FormatAndOutput/DefaultFormatters/Registry_format_ps1xml.cs` (CSHARP) | Magnitude: 15.94 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Private Scope (private/static/_name) (encapsulation: 3), Variable Declarations (core_var_decl: 3)
- `src/System.Management.Automation/engine/interpreter/DynamicSplatInstruction.cs` (CSHARP) | Magnitude: 15.66 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 6), State Mutation (state_mutation: 4)
- `test/powershell/Language/Parser/UsingNamespace.Tests.ps1` (POWERSHELL) | Magnitude: 13.98 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Test Assertions (test: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `test/tools/WebListener/Controllers/ResponseHeadersController.cs` (CSHARP) | Magnitude: 0.03 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Imports & Includes (import: 12), Branches & Conditionals (branch: 5)
- `test/powershell/Language/Parser/LanguageAndParser.TestFollowup.Tests.ps1` (POWERSHELL) | Magnitude: 52.36 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 238), Test Assertions (test: 91), State Mutation (state_mutation: 33), Variable Declarations (core_var_decl: 33)
- `test/powershell/Modules/Microsoft.PowerShell.LocalAccounts/Pester.Command.Cmdlets.LocalAccounts.LocalGroupMember.Tests.ps1` (POWERSHELL) | Magnitude: 165.4 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 468), Test Assertions (test: 143), State Mutation (state_mutation: 95), Branches & Conditionals (branch: 24)
- `test/powershell/Language/Scripting/PipelineBehaviour.Tests.ps1` (POWERSHELL) | Magnitude: 107.8 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 456), Structural Keywords (return/def/void/export) (structural_boundaries: 126), Test Assertions (test: 122), State Mutation (state_mutation: 42)
- `test/perf/dotnet-tools/Reporting/Reporter.cs` (CSHARP) | Magnitude: 69.22 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 119), Variable Declarations (core_var_decl: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 32), State Mutation (state_mutation: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tools/AttackSurfaceAnalyzer/docker/Dockerfile` (DOCKERFILE) | Magnitude: 0.03 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Branches & Conditionals (branch: 12), Function Declarations (func_start: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `src/System.Management.Automation/engine/remoting/common/PSSessionConfigurationTypeOption.cs` (CSHARP) | Magnitude: 23.94 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Documentation Blocks (doc: 44), Space Indentation (indent_spaces: 42), Private Scope (private/static/_name) (encapsulation: 12), Public / Exported Surface (api: 11)
- `src/System.Management.Automation/CoreCLR/CorePsStub.cs` (CSHARP) | Magnitude: 244.04 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 438), Documentation Blocks (doc: 260), Public / Exported Surface (api: 102), Calls & Signatures With Arguments (args: 70)
- `test/tools/WebListener/Controllers/MultipartController.cs` (CSHARP) | Magnitude: 0.04 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Imports & Includes (import: 12), Variable Declarations (core_var_decl: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `test/powershell/engine/ExperimentalFeature/Get-ExperimentalFeature.Tests.ps1` (POWERSHELL) | Magnitude: 61.38 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 154), Test Assertions (test: 55), State Mutation (state_mutation: 22), Branches & Conditionals (branch: 16)
- `test/powershell/Modules/Microsoft.PowerShell.Utility/Out-File.Tests.ps1` (POWERSHELL) | Magnitude: 40.16 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 104), Test Assertions (test: 66), File & Network I/O (io: 24), State Mutation (state_mutation: 15)
- `test/powershell/Language/Classes/Scripting.Classes.Modules.Tests.ps1` (POWERSHELL) | Magnitude: 21.14 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Test Assertions (test: 22), State Mutation (state_mutation: 13), Closures & Lambdas (closures: 4)
- `test/powershell/Modules/Microsoft.PowerShell.PSResourceGet/Microsoft.PowerShell.PSResourceGet.Tests.ps1` (POWERSHELL) | Magnitude: 121.94 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 241), Test Assertions (test: 66), State Mutation (state_mutation: 53), Global State (globals: 48)
- `test/powershell/Modules/Microsoft.PowerShell.Management/FunctionProvider.Tests.ps1` (POWERSHELL) | Magnitude: 30.04 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 100), Test Assertions (test: 47), Error Exits (raise/throw/abort) (panics_and_aborts: 16), State Mutation (state_mutation: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `src/Microsoft.Management.UI.Internal/ManagementList/Common/PropertyChangedEventArgs.cs` (CSHARP) | Magnitude: 8.46 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Documentation Blocks (doc: 15), Public / Exported Surface (api: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `src/Microsoft.Management.UI.Internal/ManagementList/Common/ExtendedFrameworkElementAutomationPeer.cs` (CSHARP) | Magnitude: 16.4 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Documentation Blocks (doc: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 6)
- `src/System.Management.Automation/namespaces/ProviderDeclarationAttribute.cs` (CSHARP) | Magnitude: 14.14 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Documentation Blocks (doc: 100), Space Indentation (indent_spaces: 39), Variable Declarations (core_var_decl: 12), PascalCase Names (design_pascal_case: 11)
- `src/Microsoft.Management.Infrastructure.CimCmdlets/GetCimClassCommand.cs` (CSHARP) | Magnitude: 35.24 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 128), Documentation Blocks (doc: 105), Variable Declarations (core_var_decl: 20), Preprocessor Directives & Macros (macros: 16)
- `src/Microsoft.PowerShell.Commands.Utility/commands/utility/Tee-Object.cs` (CSHARP) | Magnitude: 36.44 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 100), Documentation Blocks (doc: 30), Decorators, Annotations & Attributes (decorators: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/powershell-native/Install-PowerShellRemoting.ps1` (POWERSHELL) | Magnitude: 98.88 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 144), State Mutation (state_mutation: 20), Branches & Conditionals (branch: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 9)
- `src/System.Management.Automation/engine/interpreter/TypeOperations.cs` (CSHARP) | Magnitude: 122.96 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), Public / Exported Surface (api: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 32), State Mutation (state_mutation: 23)
- `src/System.Management.Automation/engine/OrderedHashtable.cs` (CSHARP) | Magnitude: 57.76 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Documentation Blocks (doc: 81), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Public / Exported Surface (api: 19)
- `src/System.Management.Automation/engine/PseudoParameters.cs` (CSHARP) | Magnitude: 68.34 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 112), Documentation Blocks (doc: 95), Variable Declarations (core_var_decl: 16), Public / Exported Surface (api: 14)
- `src/System.Management.Automation/utils/ObjectWriter.cs` (CSHARP) | Magnitude: 34.64 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Documentation Blocks (doc: 115), Space Indentation (indent_spaces: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/System.Management.Automation/engine/Interop/Windows/CreateJobObject.cs` (CSHARP) | Magnitude: 11.62 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Public / Exported Surface (api: 6), Pointers & Addressing (pointers: 6), Private Scope (private/static/_name) (encapsulation: 6)
- `src/Microsoft.PowerShell.Commands.Management/commands/management/ClearContentCommand.cs` (CSHARP) | Magnitude: 18.02 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Documentation Blocks (doc: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Defensive Checks (assert/try/guards) (safety: 5)
- `src/System.Management.Automation/engine/ScriptCommandProcessor.cs` (CSHARP) | Magnitude: 295.58 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 428), Documentation Blocks (doc: 112), Branches & Conditionals (branch: 58), State Mutation (state_mutation: 58)
- `src/Microsoft.Management.UI.Internal/ManagementList/FilterCore/DefaultFilterRuleCustomizationFactory.cs` (CSHARP) | Magnitude: 147.08 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 205), Documentation Blocks (doc: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 30), State Mutation (state_mutation: 27)
- `src/System.Management.Automation/engine/Subsystem/SubsystemInfo.cs` (CSHARP) | Magnitude: 139.36 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 219), Documentation Blocks (doc: 72), Variable Declarations (core_var_decl: 43), State Mutation (state_mutation: 31)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `.github/workflows/scorecards.yml` (YAML) | Magnitude: 15.78 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Calls & Signatures With Arguments (args: 8), Imports & Includes (import: 4), Immutability (const/readonly/final) (immutability_locks: 4)
- `src/System.Management.Automation/utils/CommandProcessorExceptions.cs` (CSHARP) | Magnitude: 18.26 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Documentation Blocks (doc: 41), Calls & Signatures With Arguments (args: 6), Function Declarations (func_start: 6)
- `.github/workflows/dependency-review.yml` (YAML) | Magnitude: 15.24 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Imports & Includes (import: 2), Immutability (const/readonly/final) (immutability_locks: 2)
- `src/System.Management.Automation/utils/MshObjectDisposedException.cs` (CSHARP) | Magnitude: 16.26 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Documentation Blocks (doc: 49), Space Indentation (indent_spaces: 39), Public / Exported Surface (api: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `src/System.Management.Automation/utils/MshArgumentOutOfRangeException.cs` (CSHARP) | Magnitude: 18.98 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Documentation Blocks (doc: 56), Space Indentation (indent_spaces: 45), Public / Exported Surface (api: 6), Calls & Signatures With Arguments (args: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/System.Management.Automation/engine/remoting/common/remotingexceptions.cs` (CSHARP) | Magnitude: 77.32 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 360), Variable Declarations (core_var_decl: 207), Documentation Blocks (doc: 203), PascalCase Names (design_pascal_case: 203)
- `test/powershell/Modules/Microsoft.PowerShell.Utility/Get-Error.Tests.ps1` (POWERSHELL) | Magnitude: 53.44 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 130), Test Assertions (test: 34), State Mutation (state_mutation: 28), Defensive Checks (assert/try/guards) (safety: 16)
- `test/powershell/Modules/Microsoft.PowerShell.Utility/RunspaceCmdlets.Tests.ps1` (POWERSHELL) | Magnitude: 38.8 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Test Assertions (test: 16), State Mutation (state_mutation: 11), Async & Concurrency (concurrency: 2)
- `src/System.Management.Automation/engine/MshSecurityException.cs` (CSHARP) | Magnitude: 27.14 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Documentation Blocks (doc: 32), State Mutation (state_mutation: 10), Variable Declarations (core_var_decl: 7)
- `test/powershell/Modules/Microsoft.PowerShell.Management/Set-Content.Tests.ps1` (POWERSHELL) | Magnitude: 48.5 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 121), Test Assertions (test: 45), File & Network I/O (io: 28), State Mutation (state_mutation: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/System.Management.Automation/help/HelpFileHelpProvider.cs` (CSHARP) | Magnitude: 196.42 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 267), Branches & Conditionals (branch: 48), Variable Declarations (core_var_decl: 48), Documentation Blocks (doc: 38)
- `src/System.Management.Automation/engine/lang/parserutils.cs` (CSHARP) | Magnitude: 1138.44 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1320), Documentation Blocks (doc: 278), Variable Declarations (core_var_decl: 201), Branches & Conditionals (branch: 191)
- `src/System.Management.Automation/engine/interpreter/CallInstruction.Generated.cs` (CSHARP) | Magnitude: 1231.3 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 717), Branches & Conditionals (branch: 319), Structural Keywords (return/def/void/export) (structural_boundaries: 233), Generics & Type Parameters (generics: 199)
- `src/System.Management.Automation/engine/remoting/commands/SuspendJob.cs` (CSHARP) | Magnitude: 179.78 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 281), Branches & Conditionals (branch: 51), Variable Declarations (core_var_decl: 40), State Mutation (state_mutation: 29)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `test/hosting/test_HostingBasic.cs` (CSHARP) | Magnitude: 49.38 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 164), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Variable Declarations (core_var_decl: 33), snake_case Names (design_snake_case: 32)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/System.Management.Automation/engine/COM/ComUtil.cs` (CSHARP) | Magnitude: 186.9 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 222), Branches & Conditionals (branch: 49), Variable Declarations (core_var_decl: 45), Documentation Blocks (doc: 44)
- `src/System.Management.Automation/FormatAndOutput/common/ComplexWriter.cs` (CSHARP) | Magnitude: 531.06 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 592), Variable Declarations (core_var_decl: 116), Branches & Conditionals (branch: 108), State Mutation (state_mutation: 90)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `.github/skills/analyze-pester-failures/scripts/analyze-pr-test-failures.ps1` (POWERSHELL) | Magnitude: 172.0 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 185), State Mutation (state_mutation: 60), Branches & Conditionals (branch: 53), Print / Console Output (debug_prints: 46)
- `test/powershell/Modules/Microsoft.PowerShell.Utility/RunspaceBreakpointManagement.Tests.ps1` (POWERSHELL) | Magnitude: 33.74 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 140), Test Assertions (test: 59), Branches & Conditionals (branch: 14), State Mutation (state_mutation: 11)
- `test/powershell/Language/Scripting/Array.Tests.ps1` (POWERSHELL) | Magnitude: 39.24 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 108), Test Assertions (test: 60), State Mutation (state_mutation: 22), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 9)
- `test/powershell/Modules/Microsoft.PowerShell.Utility/Trace-Command.Tests.ps1` (POWERSHELL) | Magnitude: 53.54 | Delta: **0.161** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 205), Test Assertions (test: 62), State Mutation (state_mutation: 35), Closures & Lambdas (closures: 34)
- `test/infrastructure/ciModule.Tests.ps1` (POWERSHELL) | Magnitude: 57.52 | Delta: **0.165** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 172), Global State (globals: 80), Test Assertions (test: 71), State Mutation (state_mutation: 37)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/Microsoft.PowerShell.Commands.Utility/commands/utility/WebCmdlet/CoreCLR/InvokeWebRequestCommand.CoreClr.cs` (CSHARP) | Magnitude: 24.56 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Documentation Blocks (doc: 11), Variable Declarations (core_var_decl: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7)
- `src/Microsoft.PowerShell.ConsoleHost/host/msh/ConsoleHostUserInterfaceSecurity.cs` (CSHARP) | Magnitude: 61.32 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Documentation Blocks (doc: 25), Variable Declarations (core_var_decl: 11), Branches & Conditionals (branch: 10)
- `src/ResGen/Program.cs` (CSHARP) | Magnitude: 56.84 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 117), Variable Declarations (core_var_decl: 33), camelCase Names (design_camel_case: 22), Documentation Blocks (doc: 15)
- `src/Microsoft.PowerShell.Commands.Utility/commands/utility/TestJsonCommand.cs` (CSHARP) | Magnitude: 92.32 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 228), Variable Declarations (core_var_decl: 45), Documentation Blocks (doc: 39), Branches & Conditionals (branch: 23)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `build.psm1` -> Churn: **62.75%** | Cog Load: 86.9211% | Debt: 8.0714%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/System.Management.Automation/engine/runtime/Binding/Binders.cs` -> **Jordan Borean** (100.0% isolated ownership) | Magnitude: 4874.6
- `src/System.Management.Automation/engine/hostifaces/PowerShell.cs` -> **xtqqczze** (100.0% isolated ownership) | Magnitude: 1905.4
- `src/System.Management.Automation/engine/remoting/fanin/WSManTransportManager.cs` -> **xtqqczze** (100.0% isolated ownership) | Magnitude: 1539.6
- `src/Microsoft.PowerShell.Security/security/CertificateProvider.cs` -> **xtqqczze** (100.0% isolated ownership) | Magnitude: 1327.96
- `src/System.Management.Automation/engine/MshCommandRuntime.cs` -> **xtqqczze** (100.0% isolated ownership) | Magnitude: 1237.32

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/System.Management.Automation/engine/MshObject.cs` -> **Severity: 1.538** (Bridge: 0.0156 * Flux: 98.5321%)
- `src/System.Management.Automation/engine/ErrorPackage.cs` -> **Severity: 1.308** (Bridge: 0.0133 * Flux: 98.4167%)
- `src/System.Management.Automation/engine/LanguagePrimitives.cs` -> **Severity: 1.038** (Bridge: 0.0109 * Flux: 95.0904%)
- `src/System.Management.Automation/engine/ExecutionContext.cs` -> **Severity: 0.993** (Bridge: 0.0099 * Flux: 99.9485%)
- `src/System.Management.Automation/engine/cmdlet.cs` -> **Severity: 0.931** (Bridge: 0.0118 * Flux: 78.8418%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/System.Management.Automation/utils/assert.cs` -> **Severity: 10.262** (Embedded: 0.2107 * Error Risk: 48.71%)
- `src/Microsoft.PowerShell.LocalAccounts/LocalAccounts/StringUtil.cs` -> **Severity: 10.04** (Embedded: 0.1879 * Error Risk: 53.4232%)
- `src/System.Management.Automation/utils/MshTraceSource.cs` -> **Severity: 7.756** (Embedded: 0.1848 * Error Risk: 41.9611%)
- `src/System.Management.Automation/engine/MshObject.cs` -> **Severity: 7.08** (Embedded: 0.1401 * Error Risk: 50.5351%)
- `src/System.Management.Automation/engine/regex.cs` -> **Severity: 7.061** (Embedded: 0.1234 * Error Risk: 57.2335%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/Microsoft.PowerShell.LocalAccounts/LocalAccounts/Native.cs` -> **Severity: 2680.9** (Blast Radius: 26.809 * Doc Risk: 100.0%)
- `src/Microsoft.PowerShell.LocalAccounts/LocalAccounts/StringUtil.cs` -> **Severity: 2485.84** (Blast Radius: 31.073 * Doc Risk: 80.0%)
- `src/System.Management.Automation/utils/assert.cs` -> **Severity: 1699.243** (Blast Radius: 38.233 * Doc Risk: 44.4444%)
- `src/Microsoft.PowerShell.CoreCLR.Eventing/DotNetCode/Eventing/UnsafeNativeMethods.cs` -> **Severity: 1105.0** (Blast Radius: 11.05 * Doc Risk: 100.0%)
- `src/System.Management.Automation/engine/LanguagePrimitives.cs` -> **Severity: 601.869** (Blast Radius: 9.89 * Doc Risk: 60.8563%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 6986 literal sites + 38 sites through wrappers = 7024

- `ThrowError` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `src/System.Management.Automation/engine/runtime/ScriptBlockToPowerShell.cs`
- `ThrowWin32Error` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `src/Microsoft.PowerShell.Commands.Management/commands/management/TimeZoneCommands.cs`
- `ThrowCommandNotFoundException` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `src/System.Management.Automation/engine/ExternalScriptInfo.cs`
- `ThrowInvalidCastException` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `src/System.Management.Automation/engine/LanguagePrimitives.cs`
- `GetExceptionWhenAuthenticationRequiresCredential` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `src/System.Management.Automation/engine/Modules/RemoteDiscoveryHelper.cs`
- `ThrowTypeOrFormatErrors` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `src/System.Management.Automation/engine/InitialSessionState.cs`
- `ThrowPSInvalidBooleanArgumentCastException` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `src/System.Management.Automation/engine/ArgumentTypeConverterAttribute.cs`
- `ThrowPathMustBeValidContainersException` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `src/System.Management.Automation/help/UpdateHelpCommand.cs`
- `CompileListInitExpression` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `src/System.Management.Automation/engine/interpreter/LightCompiler.cs`
- `CompileMemberInitExpression` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `src/System.Management.Automation/engine/interpreter/LightCompiler.cs`
- `CompileQuoteUnaryExpression` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `src/System.Management.Automation/engine/interpreter/LightCompiler.cs`
- `CompileReducibleExpression` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `src/System.Management.Automation/engine/interpreter/LightCompiler.cs`
*(+3 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 71314 call pairs -- scoped 47.7%, unique 2.2%, ambiguous 21.9%, external 28.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| csharp | 67319 | 49.7% | 2.0% | 23.0% | 25.2% |
| powershell | 3802 | 13.6% | 5.9% | 3.7% | 76.8% |
| shell | 193 | 10.9% | 0.0% | 0.5% | 88.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1491 source files by call graph, 0 headers by include count, 686 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/System.Management.Automation/utils/MshTraceSource.cs` | 251 | 1262 | 2099 |
| `src/System.Management.Automation/engine/ErrorPackage.cs` | 203 (+14 possible) | 595 | 927 |
| `src/System.Management.Automation/engine/MshObject.cs` | 109 (+47 possible) | 327 | 539 |
| `src/System.Management.Automation/engine/MshMemberInfo.cs` | 102 (+24 possible) | 276 | 309 |
| `src/System.Management.Automation/engine/interpreter/Utilities.cs` | 91 (+14 possible) | 167 | 181 |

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
