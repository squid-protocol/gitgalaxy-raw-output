# ARCHITECTURAL_BRIEF: vscode
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/microsoft/vscode.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 8581 analyzed artifact(s), 1787404 LOC.
- **Load-bearing artifact:** `src/vs/base/common/lifecycle.ts` -- 2607 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/vs/sessions/sessions.common.main.ts` -- pulls in 252 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `extensions/git/src/commands.ts` at magnitude 5292.76 (structural weight, not risk).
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
| Total Artifacts | 10238 |
| Analyzed Artifacts (Scanned) | 8581 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1657 |
| Total LOC | 1787404 |
| Volatility Index | 0.002 |
| % Scanned of codebase = | 83.8% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4045 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1375 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 11.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.9576 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 395 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 6661 | 1546359 | 77.6% |
| JSON | 690 | 152102 | 8.0% |
| CSS | 344 | 38652 | 4.0% |
| PLAINTEXT | 230 | 44 | 2.7% |
| MARKDOWN | 160 | 0 | 1.9% |
| XML | 94 | 425 | 1.1% |
| HTML | 93 | 5794 | 1.1% |
| JAVASCRIPT | 77 | 21918 | 0.9% |
| RUST | 72 | 15022 | 0.8% |
| SHELL | 62 | 2698 | 0.7% |
| YAML | 27 | 1981 | 0.3% |
| BATCH | 20 | 700 | 0.2% |
| POWERSHELL | 10 | 536 | 0.1% |
| DOCKERFILE | 9 | 139 | 0.1% |
| CPP | 6 | 73 | 0.1% |
| PHP | 3 | 32 | 0.0% |
| SCHEME | 3 | 382 | 0.0% |
| GO | 2 | 21 | 0.0% |
| PYTHON | 2 | 65 | 0.0% |
| OBJECTIVE-C | 2 | 66 | 0.0% |
| PERL | 2 | 55 | 0.0% |
| JAVA | 1 | 23 | 0.0% |
| MAKEFILE | 1 | 68 | 0.0% |
| C | 1 | 27 | 0.0% |
| CSHARP | 1 | 27 | 0.0% |
| DART | 1 | 15 | 0.0% |
| FSHARP | 1 | 11 | 0.0% |
| GROOVY | 1 | 106 | 0.0% |
| JULIA | 1 | 23 | 0.0% |
| LUA | 1 | 10 | 0.0% |
| R | 1 | 11 | 0.0% |
| SQLITE | 1 | 6 | 0.0% |
| SWIFT | 1 | 13 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 4 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 8525 |
| unknown | unknown | 43 |
| cp1252 | cp1252-fallback | 3 |
| utf-16-le | bom | 3 |
| utf-16-be | bom | 2 |
| utf-8 | bom | 2 |
| latin-1 | latin-1-fallback | 1 |
| utf-16-be | utf-16-heuristic | 1 |
| utf-16-le | utf-16-heuristic | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 27%, Data / Markup / Trivial 20%, Declarative / Non-Code 13%, Large Core Modules (2) 7%, Parameter Forwarders Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 8179 | 95.3% |
| Unknown | 43 | 0.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 346 | 4.0% |
| Static: Minified & Vendor Opaque Mass | 13 | 0.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1657*

**Composition by Extension & Reason:**
- `.ts`: 161x Excluded (ignored directory: build), 105x Excluded (ignored directory: debug), 49x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 321x Excluded (Explicitly Denied Extension: '.png')
- `.json`: 75x Excluded: Neighborhood Micro-Mass Limit Exceeded, 60x Excluded (ignored directory: .vscode), 25x Excluded (ignored directory: build)
- `no_extension`: 124x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 16x Excluded (Unsupported Extension: '.code-snippets'), 11x Excluded (ignored directory: .vscode)
- `.snap`: 128x Unsupported Format (.snap), 6x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.tst`: 90x Unsupported Format (.tst)
- `.yml`: 42x Excluded (ignored directory: build), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ico`: 31x Excluded (Explicitly Denied Extension: '.ico')
- `.mp3`: 31x Excluded (Explicitly Denied Extension: '.mp3')
- `.js`: 14x Excluded (ignored directory: build), 4x Zero-Density Threshold (LOC: 1088, Signals: 0), 3x Zero-Density Threshold (LOC: 1183, Signals: 0)
- `.icns`: 29x Excluded (Unsupported Extension: '.icns')
- `.isl`: 17x Excluded (ignored directory: build)
- `.txt`: 6x Excluded (ignored directory: build), 3x Excluded (Embedded Array/Matrix Payload: 4660 commas in 1136 LOC), 3x Excluded (Binary Format Detected)
- `.css`: 9x Excluded (ignored directory: debug), 1x Excluded (ignored directory: build), 1x Excluded (Saturation: Line 23 exceeds 500 chars)
- `.bmp`: 14x Excluded (Explicitly Denied Extension: '.bmp')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 31.5 | 15.8 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 98.4 | 35.7 | 50.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 13.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 15.4 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 16.5 | 4.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 34.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 38.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.7 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.9 | 0.4 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 7.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 63.9 | 98.4 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 6172 | 1611 | 2 | `src/vs/workbench/contrib/chat/test/browser/agentSessions/agentHostChatContribution.test.ts` |
| cleanup | 7531 | 1935 | 3 | `src/vs/editor/contrib/find/test/browser/findModel.test.ts` |
| guards | 138328 | 5268 | 44 | `src/vscode-dts/vscode.d.ts` |
| danger | 17442 | 2863 | 5 | `extensions/html-language-features/server/lib/jquery.d.ts` |
| concurrency | 80752 | 3610 | 25 | `extensions/git/src/commands.ts` |
| connectivity | 58769 | 5433 | 16 | `src/vs/workbench/api/common/extHost.protocol.ts` |
| io | 3366 | 598 | 0 | `src/vs/workbench/services/configuration/test/browser/configurationService.test.ts` |
| crypto | 28 | 27 | 0 | `src/vs/workbench/api/node/proxyResolver.ts` |
| ipc | 306 | 111 | 0 | `src/vs/workbench/contrib/webview/browser/pre/index.html` |
| time | 1380 | 429 | 0 | `src/vs/workbench/contrib/chat/test/browser/agentSessions/agentSessionsDataSource.test.ts` |
| serialization | 2318 | 779 | 0 | `src/vs/base/test/common/oauth.test.ts` |
| regex | 5875 | 1302 | 2 | `extensions/git/src/git.ts` |
| events | 3206 | 601 | 0 | `src/vs/base/test/common/buffer.test.ts` |
| tests | 22030 | 1192 | 4 | `src/vs/base/test/browser/comparers.test.ts` |
| docs | 24808 | 2432 | 5 | `src/vscode-dts/vscode.d.ts` |
| debt | 9139 | 1681 | 2 | `src/vs/workbench/contrib/extensions/test/electron-browser/extensionsActions.test.ts` |
| mutation | 317222 | 6330 | 102 | `extensions/vscode-colorize-tests/producticons/index.html` |
| dead_code | 11132 | 2152 | 3 | `src/vscode-dts/vscode.d.ts` |
| credential | 1829 | 127 | 0 | `test/monaco/package-lock.json` |
| threat | 386 | 72 | 0 | `extensions/markdown-language-features/src/slugify.ts` |
| ml_ai | 2590 | 742 | 0 | `src/vs/base/common/color.ts` |
| ui | 4106 | 434 | 0 | `src/vs/workbench/contrib/chat/browser/widget/media/chat.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.5263**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/vs/workbench/services/configuration/test/browser/configurationService.test.ts` (Hits: 169)
- `src/vs/base/test/node/pfs/pfs.test.ts` (Hits: 144)
- `src/vs/platform/files/test/node/diskFileService.integrationTest.ts` (Hits: 116)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **lifecycle.ts** (`src/vs/base/common/lifecycle.ts`) — 2607 inbound connections
2. **uri.ts** (`src/vs/base/common/uri.ts`) — 1869 inbound connections
3. **event.ts** (`src/vs/base/common/event.ts`) — 1576 inbound connections
4. **nls.ts** (`src/vs/nls.ts`) — 1540 inbound connections
5. **instantiation.ts** (`src/vs/platform/instantiation/common/instantiation.ts`) — 1487 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **sessions.common.main.ts** (`src/vs/sessions/sessions.common.main.ts`) — 252 outbound dependencies
2. **workbench.common.main.ts** (`src/vs/workbench/workbench.common.main.ts`) — 236 outbound dependencies
3. **workbenchTestServices.ts** (`src/vs/workbench/test/browser/workbenchTestServices.ts`) — 189 outbound dependencies
4. **chat.contribution.ts** (`src/vs/workbench/contrib/chat/browser/chat.contribution.ts`) — 172 outbound dependencies
5. **app.ts** (`src/vs/code/electron-main/app.ts`) — 138 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `webviewPreloads` **(Many-Argument Workhorses)** (@ `src/vs/workbench/contrib/notebook/browser/view/renderers/webviewPreloads.ts`) -> Impact: **938.7** | LOC: 3076
- `createApiFactoryAndRegisterActors` **(Compute Cores)** (@ `src/vs/workbench/api/common/extHost.api.impl.ts`) -> Impact: **558.3** | LOC: 2058
  * *Intent:* /** * This method instantiates and returns the extension API surface */
- `_sendRequestAsync` **(Many-Argument Workhorses)** (@ `src/vs/workbench/contrib/chat/common/chatService/chatServiceImpl.ts`) -> Impact: **479.8** | LOC: 416
- `constructor` **(Many-Argument Workhorses)** (@ `src/vs/editor/contrib/inlineCompletions/browser/controller/inlineCompletionsController.ts`) -> Impact: **406.0** | LOC: 292
- `constructor` **(Many-Argument Workhorses)** (@ `src/vs/workbench/contrib/inlineChat/browser/inlineChatController.ts`) -> Impact: **405.4** | LOC: 357
- `createExtHostComments` **(Stateful Encapsulated Methods)** (@ `src/vs/workbench/api/common/extHostComments.ts`) -> Impact: **357.7** | LOC: 834
- `createDOMPurify` **(I/O & Config Routines)** (@ `src/vs/base/browser/dompurify/dompurify.js`) -> Impact: **357.4** | LOC: 1049
- `invoke` **(Many-Argument Workhorses)** (@ `src/vs/workbench/contrib/terminalContrib/chatAgentTools/browser/tools/runInTerminalTool.ts`) -> Impact: **348.4** | LOC: 529
- `buildModelPickerItems` **(Many-Argument Workhorses)** (@ `src/vs/workbench/contrib/chat/browser/widget/input/chatModelPicker.ts`) -> Impact: **344.2** | LOC: 245
  * *Intent:* /** * Builds the grouped items for the model picker dropdown. * * Layout: * 1. Auto (always first) * 2. Promoted section (selected + recently used + f...
- `constructor` **(Many-Argument Workhorses)** (@ `src/vs/workbench/contrib/chat/browser/widget/chatContentParts/toolInvocationParts/chatTerminalToolConfirmationSubPart.ts`) -> Impact: **325.2** | LOC: 315

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/vs/workbench/api/common` | 113 | 40512.7 | 55.75% | 9.07% |
| `src/vs/base/common` | 105 | 26013.81 | 39.69% | 26.37% |
| `extensions/git/src` | 48 | 18568.68 | 48.86% | 6.27% |
| `src/vs/workbench/api/browser` | 95 | 15421.06 | 50.7% | 4.5% |
| `src/vs/workbench/browser/parts/editor` | 39 | 14540.64 | 52.84% | 6.48% |
| `src/vs/base/test/common` | 75 | 9270.33 | 21.4% | 0.0% |
| `src/vs/platform/userDataSync/test/common` | 19 | 9156.25 | 69.08% | 0.0% |
| `src/vs/platform/userDataSync/common` | 30 | 8829.52 | 69.4% | 12.78% |
| `extensions/vscode-api-tests/src/singlefolder-tests` | 36 | 6735.31 | 34.34% | 0.0% |
| `test/monaco` | 10 | 6724.46 | 5.37% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `extensions/html-language-features/server/lib/jquery.d.ts` -> **100.0%** Exposure
- `extensions/references-view/src/references-view.d.ts` -> **100.0%** Exposure
- `extensions/typescript-language-features/src/commands/reloadProject.ts` -> **100.0%** Exposure
- `src/typings/base-common.d.ts` -> **100.0%** Exposure
- `src/vs/base/browser/ui/hover/hoverDelegateFactory.ts` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `extensions/css-language-features/server/src/languageModelCache.ts` -> **100.0%** Exposure
- `extensions/emmet/src/defaultCompletionProvider.ts` -> **100.0%** Exposure
- `extensions/emmet/src/incrementDecrement.ts` -> **100.0%** Exposure
- `extensions/emmet/src/toggleComment.ts` -> **100.0%** Exposure
- `extensions/extension-editing/src/packageDocumentHelper.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/vscode-dts/vscode.d.ts` -> **310** Orphaned Functions | **69** Duplicates
- `src/vs/monaco.d.ts` -> **305** Orphaned Functions | **37** Duplicates
- `src/vs/base/test/common/oauth.test.ts` -> **0** Orphaned Functions | **96** Duplicates
- `extensions/html-language-features/server/lib/jquery.d.ts` -> **87** Orphaned Functions | **6** Duplicates
- `src/vs/platform/native/electron-main/nativeHostMainService.ts` -> **87** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `src/vs/sessions/test/e2e/extensions/sessions-e2e-mock/extension.js` -> **99.9986%** Exposure
- `src/vs/platform/terminal/test/node/terminalEnvironment.test.ts` -> **99.9961%** Exposure
- `src/vs/platform/agentHost/test/electron-browser/remoteAgentHostService.test.ts` -> **40.5597%** Exposure
- `extensions/terminal-suggest/src/completions/git.ts` -> **6.8513%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `20` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `4637` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `extensions/git/src/commands.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.047)
- **Top Global Matches:** file_cluster_4: 9.047, file_cluster_12: 10.077, file_cluster_16: 10.79
- **Magnitude:** 5292.76 | **LOC:** 5775 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 41.7%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **17**; blast radius 0.051; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (98.4%), Complexity Load (formerly Cognitive Load) (97.6%), Guard Balance (formerly Safety Score) (55.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `smartCommit` **(Many-Argument Workhorses)** (Impact: 142.1)
  * `_checkout` **(Many-Argument Workhorses)** (Impact: 81.0)
  * `createCommand` **(Many-Argument Workhorses)** (Impact: 79.6)
  * `_push` **(Many-Argument Workhorses)** (Impact: 64.7)
  * `openFile` **(Defensive Guards)** (Impact: 59.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 128 instances
* *Amplified Cascading Flux:* 224 instances
* *Async & Concurrency (weighted view):* 1609
* *State Mutation (weighted view):* 737
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 953`, Structural Keywords (return/def/void/export) `structural_boundaries: 1507`, Calls & Signatures With Arguments `args: 559`, Function Declarations `func_start: 358`, Class / Struct Declarations `class_start: 35`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 289`, Commented-Out Code `dead_code: 3`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 59`, Async & Concurrency `concurrency: 969`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 148`, Immutability (const/readonly/final) `immutability_locks: 22`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.051
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.012299
  * `Imports (Out-Degree: 13):` api1, git, git.constants, cloneManager, git, model, remoteSource, repository...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `build/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/configuration-editing/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/css-language-features/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/css-language-features/server/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/debug-auto-launch/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/debug-server-ready/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/emmet/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/extension-editing/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/git-base/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/git/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/github-authentication/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/github/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/grunt/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/gulp/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/html-language-features/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/html-language-features/server/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/ipynb/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/jake/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/json-language-features/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/json-language-features/server/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/markdown-language-features/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `extensions/markdown-math/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/vs/workbench/contrib/comments/browser/commentsViewActions.ts` (TYPESCRIPT) | Magnitude: 1.2 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 185), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Calls & Signatures With Arguments (args: 21), Function Declarations (func_start: 21)
- `src/vs/base/common/keybindingLabels.ts` (TYPESCRIPT) | Magnitude: 63.58 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 20), State Mutation (state_mutation: 11), Branches & Conditionals (branch: 9)
- `src/vs/workbench/services/themes/common/workbenchThemeService.ts` (TYPESCRIPT) | Magnitude: 126.22 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 423), Structural Keywords (return/def/void/export) (structural_boundaries: 92), Public / Exported Surface (api: 57), Branches & Conditionals (branch: 51)
- `src/vs/base/parts/ipc/electron-browser/ipc.electron.ts` (TYPESCRIPT) | Magnitude: 6.66 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 6), Calls & Signatures With Arguments (args: 4)
- `src/vs/editor/contrib/dropOrPasteInto/test/browser/editSort.test.ts` (TYPESCRIPT) | Magnitude: 0.05 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Calls & Signatures With Arguments (args: 10), Closures & Lambdas (closures: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `src/vs/sessions/contrib/sessions/browser/aiCustomizationShortcutsWidget.ts` (TYPESCRIPT) | Magnitude: 0.72 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Imports & Includes (import: 20), Variable Declarations (core_var_decl: 18)
- `src/vs/workbench/contrib/url/browser/url.contribution.ts` (TYPESCRIPT) | Magnitude: 0.09 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Imports & Includes (import: 20), Variable Declarations (core_var_decl: 7)
- `extensions/terminal-suggest/src/test/terminalSuggestMain.test.ts` (TYPESCRIPT) | Magnitude: 28.38 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 106), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Imports & Includes (import: 20), Branches & Conditionals (branch: 15)
- `src/vs/base/browser/ui/hover/hoverDelegateFactory.ts` (TYPESCRIPT) | Magnitude: 14.84 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Calls & Signatures With Arguments (args: 10), Tab Indentation (indent_tabs: 9), Function Declarations (func_start: 7)
- `src/vs/workbench/contrib/chat/test/browser/widget/chatContentParts/chatInlineAnchorWidget.test.ts` (TYPESCRIPT) | Magnitude: 0.14 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 96), Variable Declarations (core_var_decl: 33), snake_case Names (design_snake_case: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `src/vs/workbench/api/browser/mainThreadEditSessionIdentityParticipant.ts` (TYPESCRIPT) | Magnitude: 17.2 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Imports & Includes (import: 9), Calls & Signatures With Arguments (args: 6)
- `.github/workflows/screenshot-test.yml` (YAML) | Magnitude: 12.5 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Function Declarations (func_start: 7), Commented-Out Code (dead_code: 6), Calls & Signatures With Arguments (args: 4)
- `src/vs/workbench/contrib/terminal/browser/terminalContextMenu.ts` (TYPESCRIPT) | Magnitude: 0.45 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Calls & Signatures With Arguments (args: 10), Imports & Includes (import: 10)
- `src/vs/platform/remote/node/wsl.ts` (TYPESCRIPT) | Magnitude: 42.78 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Branches & Conditionals (branch: 9), Async & Concurrency (concurrency: 8)
- `extensions/vscode-colorize-tests/test/colorize-fixtures/test.groovy` (GROOVY) | Magnitude: 62.32 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 38), snake_case Names (design_snake_case: 32), State Mutation (state_mutation: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/vs/workbench/contrib/chat/test/browser/chatAttachmentResolveService.test.ts` (TYPESCRIPT) | Magnitude: 1.1 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 140), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Variable Declarations (core_var_decl: 35), State Mutation (state_mutation: 26)
- `src/vs/workbench/contrib/dropOrPasteInto/browser/configurationSchema.ts` (TYPESCRIPT) | Magnitude: 2.59 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Imports & Includes (import: 14), Branches & Conditionals (branch: 11)
- `extensions/vscode-api-tests/src/singlefolder-tests/state.test.ts` (TYPESCRIPT) | Magnitude: 208.09 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 51), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 10)
- `src/vs/workbench/contrib/chat/test/browser/chatEditing/chatEditingModifiedNotebookEntry.test.ts` (TYPESCRIPT) | Magnitude: 1.61 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1956), Structural Keywords (return/def/void/export) (structural_boundaries: 365), Calls & Signatures With Arguments (args: 82), Variable Declarations (core_var_decl: 62)
- `src/vs/workbench/contrib/externalTerminal/browser/externalTerminal.contribution.ts` (TYPESCRIPT) | Magnitude: 0.94 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Imports & Includes (import: 24), Variable Declarations (core_var_decl: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `src/vs/workbench/contrib/logs/browser/logs.contribution.ts` (TYPESCRIPT) | Magnitude: 0.08 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 9), Calls & Signatures With Arguments (args: 4)
- `src/vs/platform/userDataProfile/node/userDataProfile.ts` (TYPESCRIPT) | Magnitude: 38.26 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Decorators, Annotations & Attributes (decorators: 14), Calls & Signatures With Arguments (args: 11)
- `src/vs/workbench/common/editor/textResourceEditorModel.ts` (TYPESCRIPT) | Magnitude: 8.86 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 6), Decorators, Annotations & Attributes (decorators: 4)
- `src/vs/workbench/api/browser/extensionHost.contribution.ts` (TYPESCRIPT) | Magnitude: 5.18 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 97), Imports & Includes (import: 94), Tab Indentation (indent_tabs: 12), Immutability (const/readonly/final) (immutability_locks: 2)
- `extensions/vscode-colorize-tests/test/colorize-fixtures/25920.html` (HTML) | Magnitude: 15.26 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Tab Indentation (indent_tabs: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `src/vs/editor/browser/controller/editContext/native/editContextFactory.ts` (TYPESCRIPT) | Magnitude: 7.4 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Tab Indentation (indent_tabs: 3), Branches & Conditionals (branch: 2), Calls & Signatures With Arguments (args: 2)
- `src/vs/platform/instantiation/common/extensions.ts` (TYPESCRIPT) | Magnitude: 21.56 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Generics & Type Parameters (generics: 7), Tab Indentation (indent_tabs: 7), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 6)
- `src/vs/base/parts/ipc/test/browser/ipc.mp.test.ts` (TYPESCRIPT) | Magnitude: 44.7 | Delta: **0.152** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Branches & Conditionals (branch: 12), Async & Concurrency (concurrency: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/vs/workbench/browser/parts/editor/editorPane.ts` (TYPESCRIPT) | Magnitude: 239.08 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 237), Structural Keywords (return/def/void/export) (structural_boundaries: 77), Calls & Signatures With Arguments (args: 41), Branches & Conditionals (branch: 39)
- `src/vs/editor/browser/viewParts/viewLines/viewLines.ts` (TYPESCRIPT) | Magnitude: 654.46 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 630), Variable Declarations (core_var_decl: 164), camelCase Names (design_camel_case: 134), Structural Keywords (return/def/void/export) (structural_boundaries: 115)
- `src/vs/platform/extensions/common/extensionHostStarter.ts` (TYPESCRIPT) | Magnitude: 24.22 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 9), Function Declarations (func_start: 9)
- `src/vs/platform/files/node/watcher/watcherStats.ts` (TYPESCRIPT) | Magnitude: 199.98 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 158), Variable Declarations (core_var_decl: 41), Branches & Conditionals (branch: 39), State Mutation (state_mutation: 38)
- `src/vs/workbench/contrib/chat/browser/widget/chatContentParts/toolInvocationParts/chatExtensionsInstallToolSubPart.ts` (TYPESCRIPT) | Magnitude: 0.48 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Imports & Includes (import: 18), Branches & Conditionals (branch: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `extensions/media-preview/src/ownedStatusBarEntry.ts` (TYPESCRIPT) | Magnitude: 19.04 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 8), State Mutation (state_mutation: 5), Public / Exported Surface (api: 4)
- `src/vs/base/browser/ui/dropdown/dropdown.ts` (TYPESCRIPT) | Magnitude: 146.1 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 157), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Branches & Conditionals (branch: 37), Calls & Signatures With Arguments (args: 30)
- `src/vs/workbench/contrib/chat/browser/chatOutputItemRenderer.ts` (TYPESCRIPT) | Magnitude: 1.04 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 142), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Immutability (const/readonly/final) (immutability_locks: 21), Imports & Includes (import: 18)
- `src/vs/workbench/contrib/chat/browser/tools/toolSetsContribution.ts` (TYPESCRIPT) | Magnitude: 0.2 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 298), Structural Keywords (return/def/void/export) (structural_boundaries: 104), Variable Declarations (core_var_decl: 39), Imports & Includes (import: 35)
- `src/vs/workbench/contrib/notebook/browser/view/cellParts/cellFocusIndicator.ts` (TYPESCRIPT) | Magnitude: 0.68 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 84), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Branches & Conditionals (branch: 14), State Mutation (state_mutation: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/vs/workbench/api/worker/extHost.worker.services.ts` (TYPESCRIPT) | Magnitude: 15.28 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 9)
- `src/vs/workbench/contrib/accessibility/browser/accessibility.contribution.ts` (TYPESCRIPT) | Magnitude: 0.16 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 16), Generics & Type Parameters (generics: 1), Variable Declarations (core_var_decl: 1)
- `src/vs/editor/contrib/inlineCompletions/browser/inlineCompletions.contribution.ts` (TYPESCRIPT) | Magnitude: 0.16 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 10), Dependency Injection (dependency_injection: 2)
- `src/vs/workbench/contrib/chat/common/actions/chatActions.ts` (TYPESCRIPT) | Magnitude: 0.07 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Tab Indentation (indent_tabs: 5), Short-Circuit Boolean Operators (short_circuit: 2), Public / Exported Surface (api: 2)
- `src/vs/workbench/contrib/chat/browser/widget/chatContentParts/toolInvocationParts/autoApproveMessageWidget.ts` (TYPESCRIPT) | Magnitude: 0.04 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `extensions/configuration-editing/src/node/net.ts` (TYPESCRIPT) | Magnitude: 7.66 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 4), Variable Declarations (core_var_decl: 3)
- `src/vs/base/test/common/charCode.test.ts` (TYPESCRIPT) | Magnitude: 4.08 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 104), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 3), Imports & Includes (import: 3)
- `src/vs/platform/action/common/actionCommonCategories.ts` (TYPESCRIPT) | Magnitude: 15.68 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Defensive Checks (assert/try/guards) (safety: 1), Public / Exported Surface (api: 1)
- `extensions/vscode-colorize-tests/test/colorize-fixtures/test-members.ts` (TYPESCRIPT) | Magnitude: 3.6 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `src/vs/workbench/workbench.web.main.internal.ts` (TYPESCRIPT) | Magnitude: 16.52 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 9), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/vs/workbench/services/search/node/ripgrepTextSearchEngine.ts` (TYPESCRIPT) | Magnitude: 612.08 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 547), Structural Keywords (return/def/void/export) (structural_boundaries: 129), Branches & Conditionals (branch: 117), Variable Declarations (core_var_decl: 114)
- `src/vs/editor/contrib/suggest/browser/suggestWidget.ts` (TYPESCRIPT) | Magnitude: 7.18 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 812), Structural Keywords (return/def/void/export) (structural_boundaries: 161), Branches & Conditionals (branch: 147), State Mutation (state_mutation: 115)
- `src/vs/workbench/contrib/chat/browser/agentSessions/agentSessionsModel.ts` (TYPESCRIPT) | Magnitude: 5.64 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 595), Structural Keywords (return/def/void/export) (structural_boundaries: 180), Branches & Conditionals (branch: 124), Immutability (const/readonly/final) (immutability_locks: 85)
- `src/vs/workbench/contrib/scm/browser/scmViewPane.ts` (TYPESCRIPT) | Magnitude: 14.01 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1758), Structural Keywords (return/def/void/export) (structural_boundaries: 482), Branches & Conditionals (branch: 304), Calls & Signatures With Arguments (args: 233)
- `src/vs/workbench/browser/parts/editor/auxiliaryEditorPart.ts` (TYPESCRIPT) | Magnitude: 314.94 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 331), Structural Keywords (return/def/void/export) (structural_boundaries: 91), Branches & Conditionals (branch: 53), Variable Declarations (core_var_decl: 50)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `src/vs/platform/extensionManagement/common/implicitActivationEvents.ts` (TYPESCRIPT) | Magnitude: 48.76 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Branches & Conditionals (branch: 11), Variable Declarations (core_var_decl: 8)
- `extensions/vscode-api-tests/src/singlefolder-tests/quickInput.test.ts` (TYPESCRIPT) | Magnitude: 300.64 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 336), Structural Keywords (return/def/void/export) (structural_boundaries: 100), Calls & Signatures With Arguments (args: 85), Closures & Lambdas (closures: 82)
- `src/vs/workbench/contrib/chat/test/browser/actions/chatTitleActions.test.ts` (TYPESCRIPT) | Magnitude: 1.75 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 180), Structural Keywords (return/def/void/export) (structural_boundaries: 74), Variable Declarations (core_var_decl: 48), camelCase Names (design_camel_case: 43)
- `cli/src/self_update.rs` (RUST) | Magnitude: 84.24 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 118), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Branches & Conditionals (branch: 28), Calls & Signatures With Arguments (args: 23)
- `extensions/microsoft-authentication/src/common/async.ts` (TYPESCRIPT) | Magnitude: 132.4 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Calls & Signatures With Arguments (args: 35), Generics & Type Parameters (generics: 26)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/vs/workbench/api/common/configurationExtensionPoint.ts` (TYPESCRIPT) | Magnitude: 173.92 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 441), Structural Keywords (return/def/void/export) (structural_boundaries: 92), Branches & Conditionals (branch: 61), State Mutation (state_mutation: 33)
- `src/vs/workbench/contrib/chat/browser/agentSessions/agentSessionHoverWidget.ts` (TYPESCRIPT) | Magnitude: 1.91 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 217), Branches & Conditionals (branch: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Variable Declarations (core_var_decl: 40)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `src/vs/base/test/common/resourceTree.test.ts` (TYPESCRIPT) | Magnitude: 25.1 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 49), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 11), Test Assertions (test: 10), State Mutation (state_mutation: 9)
- `extensions/typescript-language-features/src/test/smoke/jsDocCompletions.test.ts` (TYPESCRIPT) | Magnitude: 85.6 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Async & Concurrency (concurrency: 10), Calls & Signatures With Arguments (args: 7)
- `extensions/emmet/src/typings/EmmetNode.d.ts` (TYPESCRIPT) | Magnitude: 0.79 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Class / Struct Declarations (class_start: 11), Public / Exported Surface (api: 11)
- `src/vs/workbench/contrib/terminalContrib/links/test/browser/terminalWordLinkDetector.test.ts` (TYPESCRIPT) | Magnitude: 1.01 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 76), Async & Concurrency (concurrency: 50), Calls & Signatures With Arguments (args: 26)
- `src/vs/workbench/services/extensions/test/common/extensionRunningLocationTracker.test.ts` (TYPESCRIPT) | Magnitude: 22.86 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 113), Variable Declarations (core_var_decl: 46), camelCase Names (design_camel_case: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 31)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `scripts/code-sessions-web.js` (JAVASCRIPT) | Magnitude: 61.68 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 118), Variable Declarations (core_var_decl: 35), snake_case Names (design_snake_case: 21), Branches & Conditionals (branch: 15)
- `extensions/markdown-language-features/src/languageFeatures/linkUpdater.ts` (TYPESCRIPT) | Magnitude: 163.82 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 172), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Branches & Conditionals (branch: 36), Async & Concurrency (concurrency: 21)
- `extensions/markdown-language-features/src/languageFeatures/copyFiles/snippets.ts` (TYPESCRIPT) | Magnitude: 14.26 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Branches & Conditionals (branch: 4), Regex & String Matching (regex_execution: 4)
- `src/vs/workbench/services/files/electron-browser/watcherClient.ts` (TYPESCRIPT) | Magnitude: 29.58 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Branches & Conditionals (branch: 5), Imports & Includes (import: 5)
- `src/vs/platform/telemetry/node/telemetry.ts` (TYPESCRIPT) | Magnitude: 65.88 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Variable Declarations (core_var_decl: 9), Async & Concurrency (concurrency: 8)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/vs/workbench/contrib/chat/browser/widget/input/chatInputPart.ts` -> Churn: **95.7%** | Cog Load: 81.6275% | Debt: 91.2846%
- `src/vs/workbench/contrib/chat/browser/agentSessions/agentSessionsViewer.ts` -> Churn: **91.81%** | Cog Load: 68.205% | Debt: 22.1448%
- `src/vs/workbench/contrib/chat/browser/widget/chatWidget.ts` -> Churn: **89.22%** | Cog Load: 84.3979% | Debt: 8.2408%
- `src/vs/workbench/contrib/chat/browser/widget/chatListRenderer.ts` -> Churn: **87.7%** | Cog Load: 87.6994% | Debt: 24.4318%
- `src/vs/workbench/contrib/terminalContrib/chatAgentTools/browser/tools/runInTerminalTool.ts` -> Churn: **86.88%** | Cog Load: 93.059% | Debt: 8.2404%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/vs/base/common/async.ts` -> **Matt Bierner** (100.0% isolated ownership) | Magnitude: 2076.96
- `src/vs/workbench/browser/parts/editor/multiEditorTabsControl.ts` -> **Copilot** (100.0% isolated ownership) | Magnitude: 1720.8
- `src/vs/workbench/browser/parts/editor/editorGroupView.ts` -> **gjsjohnmurray** (100.0% isolated ownership) | Magnitude: 1508.54
- `src/vs/platform/contextkey/common/contextkey.ts` -> **Alex Ross** (100.0% isolated ownership) | Magnitude: 1392.56
- `src/vs/platform/extensionManagement/common/abstractExtensionManagementService.ts` -> **Sandeep Somavarapu** (100.0% isolated ownership) | Magnitude: 1178.54

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/vs/base/common/uri.ts` -> **Severity: 23.685** (Embedded: 0.3308 * Error Risk: 71.5896%)
- `src/vs/platform/instantiation/common/instantiation.ts` -> **Severity: 22.378** (Embedded: 0.2797 * Error Risk: 80.0%)
- `src/vs/base/common/lifecycle.ts` -> **Severity: 21.379** (Embedded: 0.3555 * Error Risk: 60.1318%)
- `src/vs/base/common/event.ts` -> **Severity: 20.135** (Embedded: 0.2972 * Error Risk: 67.7418%)
- `src/vs/base/common/errors.ts` -> **Severity: 19.452** (Embedded: 0.2747 * Error Risk: 70.8163%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/vs/base/common/platform.ts` -> **Severity: 1971.749** (Blast Radius: 23.661 * Doc Risk: 83.3333%)
- `src/vs/base/common/errors.ts` -> **Severity: 1928.763** (Blast Radius: 23.03 * Doc Risk: 83.75%)
- `src/vs/base/common/lifecycle.ts` -> **Severity: 1606.537** (Blast Radius: 29.868 * Doc Risk: 53.7879%)
- `src/vs/base/common/event.ts` -> **Severity: 1116.663** (Blast Radius: 20.045 * Doc Risk: 55.7078%)
- `src/vs/base/common/process.ts` -> **Severity: 1007.7** (Blast Radius: 10.077 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1845 literal sites + 23 sites through wrappers = 1868
- **`panics_and_aborts`:** 4811 literal sites + 100 sites through wrappers = 4911

- `fail` (function, panics_and_aborts, primitive): 41 call sites in 1 files -- `src/vs/workbench/services/themes/common/plistParser.ts`
- `assertNever` (function, panics_and_aborts, primitive): 34 call sites in 28 files -- `src/vs/base/common/assert.ts`
- `fatal` (function, debug_prints, primitive): 5 call sites in 1 files -- `extensions/git/src/askpass-main.ts`
- `fatal` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `extensions/git/src/askpass-main.ts`
- `missingAttribute` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `src/vs/workbench/services/configurationResolver/browser/baseConfigurationResolverService.ts`
- `displayNextSteps` (function, debug_prints, primitive): 2 call sites in 1 files -- `.github/skills/azure-pipelines/azure-pipeline.ts`
- `eventuallyExit` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `src/vs/server/node/remoteExtensionHostAgentCli.ts`
- `fatal` (function, debug_prints, primitive): 2 call sites in 1 files -- `src/vs/server/node/server.cli.ts`
- `fatal` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `src/vs/server/node/server.cli.ts`
- `handleBugIndicatingErrorRecovery` (function, debug_prints, primitive): 2 call sites in 1 files -- `src/vs/base/common/observableInternal/base.ts`
- `onError` (function, debug_prints, primitive): 2 call sites in 1 files -- `src/vs/base/browser/indexedDB.ts`
- `print_forwarding_addr` (function, debug_prints, primitive): 2 call sites in 1 files -- `cli/src/tunnels/local_forwarding.rs`
*(+19 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 287895 call pairs -- scoped 46.9%, unique 0.0%, ambiguous 39.5%, external 13.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 280255 | 47.6% | 0.0% | 40.2% | 12.2% |
| rust | 4778 | 24.7% | 0.0% | 7.4% | 67.9% |
| javascript | 1714 | 17.4% | 0.0% | 44.5% | 38.1% |
| html | 531 | 10.2% | 0.0% | 0.0% | 89.8% |
| shell | 504 | 21.2% | 0.0% | 0.0% | 78.8% |
| objective-c | 26 | 0.0% | 0.0% | 0.0% | 100.0% |
| powershell | 25 | 12.0% | 0.0% | 0.0% | 88.0% |
| python | 13 | 7.7% | 0.0% | 0.0% | 92.3% |
| cpp | 10 | 20.0% | 0.0% | 0.0% | 80.0% |
| julia | 7 | 71.4% | 0.0% | 0.0% | 28.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 5963 source files by call graph, 0 headers by include count, 2618 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/vs/nls.ts` | 1535 | 4935 | 6238 |
| `src/vs/base/browser/dom.ts` | 695 (+311 possible) | 1888 | 2314 |
| `src/vs/base/common/lifecycle.ts` | 427 (+1945 possible) | 310 | 289 |
| `src/vs/platform/contextkey/common/contextkey.ts` | 377 (+336 possible) | 744 | 558 |
| `src/vs/base/common/async.ts` | 335 (+473 possible) | 408 | 366 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| vscode | 621 | 621 | 0 |
| mocha | 101 | 104 | 0 |
| @xterm/xterm | 83 | 83 | 0 |
| sinon | 51 | 51 | 0 |
| vscode-uri | 37 | 37 | 0 |
| tokio | 24 | 94 | 0 |
| @modelcontextprotocol/sdk | 23 | 24 | 0 |
| vscode-languageserver | 22 | 22 | 0 |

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
