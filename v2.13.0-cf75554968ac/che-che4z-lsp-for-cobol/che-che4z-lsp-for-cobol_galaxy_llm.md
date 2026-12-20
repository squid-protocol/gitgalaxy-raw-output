# ARCHITECTURAL_BRIEF: che-che4z-lsp-for-cobol
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/eclipse/che-che4z-lsp-for-cobol.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2545 analyzed artifact(s), 214153 LOC.
- **Load-bearing artifact:** `server/test/src/main/java/org/eclipse/lsp/cobol/test/engine/UseCaseEngine.java` -- 579 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `server/engine/src/main/java/org/eclipse/lsp/cobol/cli/di/CliModule.java` -- pulls in 63 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `clients/cobol-lsp-vscode-extension/.npmrc` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 3535 |
| Analyzed Artifacts (Scanned) | 2545 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 990 |
| Total LOC | 214153 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 72.0% |
| Dominant Lang | JAVA |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6706 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2514 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 5.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.1553 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 103 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVA | 1570 | 119516 | 61.7% |
| COBOL | 383 | 34843 | 15.0% |
| JSON | 283 | 35866 | 11.1% |
| TYPESCRIPT | 195 | 22281 | 7.7% |
| PLAINTEXT | 33 | 2 | 1.3% |
| MARKDOWN | 31 | 0 | 1.2% |
| XML | 25 | 0 | 1.0% |
| JAVASCRIPT | 15 | 409 | 0.6% |
| YAML | 6 | 627 | 0.2% |
| SHELL | 3 | 47 | 0.1% |
| BMS | 1 | 562 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 2543 |
| unknown | unknown | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 29%, Data / Markup / Trivial 20%, Encapsulated Accessors Files 10%, Large Core Modules (3) 9%, Interface Declarations Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2481 | 97.5% |
| Unknown | 2 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 62 | 2.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 990*

**Composition by Extension & Reason:**
- `.cbl`: 701x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.dot`: 118x Unsupported Format (.dot), 2x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `no_extension`: 77x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Unsupported Format (.undeterminable), 1x Unsupported Format (.configurator)
- `.json`: 18x Excluded (ignored directory: .vscode), 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: release)
- `.g4`: 24x Unsupported Format (.g4)
- `.gif`: 8x Excluded (Explicitly Denied Extension: '.gif')
- `.png`: 5x Excluded (Explicitly Denied Extension: '.png')
- `.2`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 2x Excluded (ignored directory: dist), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.original`: 2x Unsupported Format (.original)
- `.txt`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.sh`: 1x Excluded (ignored directory: release)
- `.js`: 1x Excluded (ignored directory: release)
- `.tree`: 1x Unsupported Format (.tree)
- `.extension`: 1x Unsupported Format (.extension)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 4.9 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 86.6 | 22.2 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 6.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.5 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 8.3 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 4.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 9.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 4.4 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 61.7 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1457 | 288 | 1 | `tests/test_files/cicsGenApp/copybooks/ssmap.cpy` |
| cleanup | 209 | 98 | 0 | `tests/test_files/cicsGenApp/positive/lgsetup.cbl` |
| guards | 13269 | 1464 | 13 | `server/engine/src/test/java/org/eclipse/lsp/cobol/usecases/TestCicsSysSetStatement.java` |
| danger | 2750 | 649 | 3 | `server/engine/src/main/java/org/eclipse/lsp/cobol/core/visitor/CobolVisitor.java` |
| concurrency | 1920 | 150 | 0 | `clients/cobol-lsp-vscode-extension/src/test/suite/lsp.spec.test.ts` |
| connectivity | 4757 | 1214 | 5 | `server/engine/src/main/java/org/eclipse/lsp/cobol/core/visitor/CobolVisitor.java` |
| io | 564 | 133 | 0 | `tests/test_files/cicsGenApp/positive/lgsetup.cbl` |
| crypto | 0 | 0 | 0 | - |
| ipc | 366 | 73 | 0 | `tests/test_files/cicsGenApp/positive/lgipdb01.cbl` |
| time | 101 | 56 | 0 | `server/engine/src/test/resources/CM101M.CBL` |
| serialization | 174 | 58 | 0 | `tests/test_files/aws-mainframe-modernization-carddemo/positive/COACTUPC.cbl` |
| regex | 380 | 130 | 0 | `tests/test_files/aws-mainframe-modernization-carddemo/positive/COACTUPC.cbl` |
| events | 245 | 170 | 0 | `clients/cobol-lsp-vscode-extension/src/services/util/TarUtil.ts` |
| tests | 6963 | 897 | 6 | `server/common/src/test/java/org/eclipse/lsp/cobol/common/mapping/ExtendedTextTest.java` |
| docs | 2931 | 1618 | 2 | `clients/analysis/src/vm/vm.ts` |
| debt | 937 | 264 | 1 | `tests/test_files/cicsGenApp/positive/lgwebst5.cbl` |
| mutation | 22629 | 1700 | 21 | `tests/test_files/aws-mainframe-modernization-carddemo/positive/COACTUPC.cbl` |
| dead_code | 3415 | 811 | 3 | `server/engine/src/test/java/org/eclipse/lsp/cobol/usecases/TestCicsSysSetStatement.java` |
| credential | 29 | 10 | 0 | `clients/analysis/src/__tests__/__resources__/cfgraph/case121.cfast.json` |
| threat | 3 | 3 | 0 | `clients/cobol-lsp-vscode-extension/src/services/reporter/index.ts` |
| ml_ai | 33 | 17 | 0 | `clients/cobol-lsp-vscode-extension/src/commands/SmartTabCommand.ts` |
| ui | 375 | 28 | 0 | `tests/test_files/cicsGenApp/copybooks/ssmap.bms` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/test_files/cicsGenApp/positive/lgsetup.cbl` (Hits: 81)
- `tests/test_files/cicsGenApp/positive/lgwebst5.cbl` (Hits: 45)
- `tests/test_files/cicsGenApp/positive/lgipdb01.cbl` (Hits: 24)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **UseCaseEngine.java** (`server/test/src/main/java/org/eclipse/lsp/cobol/test/engine/UseCaseEngine.java`) — 579 inbound connections
2. **ErrorSource.java** (`server/common/src/main/java/org/eclipse/lsp/cobol/common/error/ErrorSource.java`) — 398 inbound connections
3. **SyntaxError.java** (`server/common/src/main/java/org/eclipse/lsp/cobol/common/error/SyntaxError.java`) — 213 inbound connections
4. **Locality.java** (`server/common/src/main/java/org/eclipse/lsp/cobol/common/model/Locality.java`) — 189 inbound connections
5. **Node.java** (`server/common/src/main/java/org/eclipse/lsp/cobol/common/model/tree/Node.java`) — 177 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **CliModule.java** (`server/engine/src/main/java/org/eclipse/lsp/cobol/cli/di/CliModule.java`) — 63 outbound dependencies
2. **CobolLanguageServerTest.java** (`server/engine/src/test/java/org/eclipse/lsp/cobol/service/CobolLanguageServerTest.java`) — 60 outbound dependencies
3. **TestModule.java** (`server/engine/src/test/java/org/eclipse/lsp/cobol/TestModule.java`) — 58 outbound dependencies
4. **CICSVisitor.java** (`server/engine/src/main/java/org/eclipse/lsp/cobol/implicitDialects/cics/CICSVisitor.java`) — 49 outbound dependencies
5. **ServiceModule.java** (`server/engine/src/main/java/org/eclipse/lsp/cobol/domain/modules/ServiceModule.java`) — 48 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `checkOptions` **(Many-Argument Workhorses)** (@ `server/engine/src/main/java/org/eclipse/lsp/cobol/implicitDialects/cics/utility/CICSInquireSPOptionsCheckUtility.java`) -> Impact: **292.7** | LOC: 707
  * *Intent:* /** * Entrypoint to check CICS SP Inquire rule options * */
- `traverse` **(Defensive Guards)** (@ `server/engine/src/main/java/org/eclipse/lsp/cobol/cfg/CFASTBuilderImpl.java`) -> Impact: **148.1** | LOC: 191
- `1100-RECEIVE-MAP` **(I/O & Config Routines)** (@ `tests/test_files/aws-mainframe-modernization-carddemo/positive/COACTUPC.cbl`) -> Impact: **117.3** | LOC: 387
- `3300-SETUP-SCREEN-ATTRS` **(I/O & Config Routines)** (@ `tests/test_files/aws-mainframe-modernization-carddemo/positive/COACTUPC.cbl`) -> Impact: **116.5** | LOC: 451
- `checkOptions` **(Type Conversions)** (@ `server/engine/src/main/java/org/eclipse/lsp/cobol/implicitDialects/cics/utility/CICSSysSetOptionsCheckUtility.java`) -> Impact: **107.8** | LOC: 205
  * *Intent:* /** * Entrypoint to check CICS SET ASSOCIATION USERCORRDATA rules for required and invalid options * */
- `addInstructionsForNode` **(Compute Cores)** (@ `clients/analysis/src/vm/listing.ts`) -> Impact: **73.2** | LOC: 247
- `VALIDATE-INPUT-DATA-FIELDS` **(I/O & Config Routines)** (@ `tests/test_files/aws-mainframe-modernization-carddemo/positive/COTRN02C.cbl`) -> Impact: **56.1** | LOC: 203
  * *Intent:* *----------------------------------------------------------------* * VALIDATE-INPUT-DATA-FIELDS *-----------------------------------------------------...
- `processLine` **(Many-Argument Workhorses)** (@ `server/engine/src/main/java/org/eclipse/lsp/cobol/service/delegates/formations/CapitalFormation.java`) -> Impact: **49.9** | LOC: 77
- `3300-SETUP-SCREEN-ATTRS` **(I/O & Config Routines)** (@ `tests/test_files/aws-mainframe-modernization-carddemo/positive/COCRDUPC.cbl`) -> Impact: **47.5** | LOC: 151
- `PROCESS-ENTER-KEY` **(I/O & Config Routines)** (@ `tests/test_files/aws-mainframe-modernization-carddemo/positive/CORPT00C.cbl`) -> Impact: **41.5** | LOC: 249
  * *Intent:* *----------------------------------------------------------------* * PROCESS-ENTER-KEY *--------------------------------------------------------------...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Type Conversions**: cast- and conversion-heavy function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `clients/cobol-lsp-vscode-extension` | 10 | 10117.3 | 1.51% | 0.0% |
| `tests/test_files/aws-mainframe-modernization-carddemo/positive` | 26 | 10099.88 | 38.24% | 0.0% |
| `clients/analysis/src/__tests__/__resources__/cfgraph` | 321 | 4532.36 | 1.69% | 13.73% |
| `server/engine/src/test/java/org/eclipse/lsp/cobol/usecases` | 404 | 4147.26 | 0.11% | 0.0% |
| `clients/cobol-lsp-vscode-extension/src/test/suite` | 15 | 4029.52 | 43.03% | 0.0% |
| `server/engine/src/main/java/org/eclipse/lsp/cobol/implicitDialects/cics/utility` | 109 | 3741.64 | 5.38% | 27.93% |
| `tests/test_files/cicsGenApp/positive` | 31 | 3412.02 | 41.43% | 0.0% |
| `server/engine/src/main/java/org/eclipse/lsp/cobol/core/engine/processors` | 39 | 1974.86 | 10.17% | 32.55% |
| `clients/cobol-lsp-vscode-extension/src/__tests__/services` | 8 | 1439.41 | 52.13% | 9.19% |
| `clients/analysis/src/vm` | 9 | 1289.3 | 30.26% | 14.29% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `clients/cobol-lsp-vscode-extension/src/type/zoweApi.d.ts` -> **100.0%** Exposure
- `server/engine/src/main/java/org/eclipse/lsp/cobol/core/semantics/GroupContext.java` -> **99.9994%** Exposure
- `server/dialect-idms/src/main/java/org/eclipse/lsp/cobol/dialects/idms/IdmsVisitor.java` -> **99.9977%** Exposure
- `server/dialect-daco/src/main/java/org/eclipse/lsp/cobol/dialects/daco/MessageServiceParser.java` -> **99.9788%** Exposure
- `server/dialect-daco/src/main/java/org/eclipse/lsp/cobol/dialects/daco/DaCoVisitor.java` -> **99.9729%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `clients/analysis/src/vm/utils.ts` -> **100.0%** Exposure
- `clients/cobol-lsp-vscode-extension/src/services/util/FSUtils.ts` -> **100.0%** Exposure
- `clients/cobol-lsp-vscode-extension/src/services/util/Memoize.ts` -> **100.0%** Exposure
- `clients/cobol-lsp-vscode-extension/src/services/util/SubroutineUtils.ts` -> **100.0%** Exposure
- `clients/cobol-lsp-vscode-extension/src/services/util/TarUtil.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `server/engine/src/test/java/org/eclipse/lsp/cobol/usecases/TestCicsSysSetStatement.java` -> **127** Orphaned Functions | **0** Duplicates
- `server/engine/src/test/java/org/eclipse/lsp/cobol/usecases/TestCicsSendStatement.java` -> **84** Orphaned Functions | **0** Duplicates
- `server/engine/src/test/java/org/eclipse/lsp/cobol/usecases/TestCICSIssue.java` -> **66** Orphaned Functions | **0** Duplicates
- `server/engine/src/test/java/org/eclipse/lsp/cobol/usecases/TestCicsReceive.java` -> **56** Orphaned Functions | **0** Duplicates
- `server/engine/src/test/java/org/eclipse/lsp/cobol/usecases/TestCICSInquireSP.java` -> **49** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `tests/test_files/cicsGenApp/positive/lgacdb02.cbl` -> **99.9618%** Exposure
- `tests/test_files/cicsGenApp/positive/lgacdb01.cbl` -> **98.86%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `14473` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `clients/cobol-lsp-vscode-extension/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `clients/cobol-lsp-vscode-extension/telemetry.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_files/aws-mainframe-modernization-carddemo/positive/COACTUPC.cbl` (COBOL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.699)
- **Top Global Matches:** file_cluster_4: 8.699, file_cluster_12: 8.782, file_cluster_11: 10.161
- **Magnitude:** 2165.24 | **LOC:** 4245 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (71.9%), Complexity Load (formerly Cognitive Load) (45.9%), Dead Code Surface (formerly Dead Code) (5.8%), Connectivity (formerly Api Exposure) (1.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `1100-RECEIVE-MAP` **(I/O & Config Routines)** (Impact: 117.3)
  * `3300-SETUP-SCREEN-ATTRS` **(I/O & Config Routines)** (Impact: 116.5)
  * `2000-DECIDE-ACTION` **(I/O & Config Routines)** (Impact: 24.1)
  * `0000-MAIN` **(I/O & Config Routines)** (Impact: 23.4)
  * `1200-EDIT-MAP-INPUTS` **(I/O & Config Routines)** (Impact: 23.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 384 instances
* *State Mutation (weighted view):* 1468
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 401`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 52`, State Mutation `state_mutation: 700`, Commented-Out Code `dead_code: 10`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 1`, Imports & Includes `import: 56`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 18):` COACTUP, COCOM01Y, COTTL01Y, CSDAT01Y, CSLKPCDY, CSMSG01Y, CSMSG02Y, CSSETATY...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `clients/cobol-lsp-vscode-extension/src/test/suite/lsp.spec.xmlparse.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.737)
- **Top Global Matches:** file_cluster_7: 7.737, file_cluster_12: 8.28, file_cluster_10: 9.821
- **Magnitude:** 1093.84 | **LOC:** 246 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (54.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Async & Concurrency (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 88`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 8`
* *Architecture:* Async & Concurrency `concurrency: 59`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` testHelper, assert, vscode
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `server/engine/src/main/java/org/eclipse/lsp/cobol/core/visitor/CobolVisitor.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.04)
- **Top Global Matches:** file_cluster_5: 7.04, file_cluster_12: 10.596, file_cluster_7: 10.658
- **Magnitude:** 919.02 | **LOC:** 2280 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **46**; blast radius 0.189; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.0%), Mutation Surface (formerly State Flux) (61.6%), Connectivity (formerly Api Exposure) (50.3%)
- **Documentation Coverage:** 98.7013% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validateJavaDirectives` **(Compute Cores)** (Impact: 31.5)
  * `getValidShareableRanges` **(Compute Cores)** (Impact: 24.5)
  * `getCompilerLineTokenType` **(Compute Cores)** (Impact: 13.8)
  * `visitJsonParse` **(Defensive Guards)** (Impact: 13.7)
  * `visitJsonGenerate` **(Defensive Guards)** (Impact: 10.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 162
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 480`, Calls & Signatures With Arguments `args: 287`, Function Declarations `func_start: 176`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 170`, State Mutation `state_mutation: 84`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 140`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 107`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 40`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.189
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.000524
  * `Imports (Out-Degree: 26):` com.google.common.collect.ImmutableList, java.util.*, java.util.Collections.emptyList, java.util.Optional.ofNullable, java.util.function.Function, java.util.regex.Matcher, java.util.regex.Pattern, java.util.stream.Collectors...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/test_files/aws-mainframe-modernization-carddemo/positive/COCRDUPC.cbl` (COBOL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.076)
- **Top Global Matches:** file_cluster_4: 8.076, file_cluster_12: 9.6, file_cluster_11: 11.184
- **Magnitude:** 798.68 | **LOC:** 1561 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (71.6%), Complexity Load (formerly Cognitive Load) (45.7%), Dead Code Surface (formerly Dead Code) (5.6%), Connectivity (formerly Api Exposure) (1.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `3300-SETUP-SCREEN-ATTRS` **(I/O & Config Routines)** (Impact: 47.5)
  * `0000-MAIN` **(I/O & Config Routines)** (Impact: 29.9)
  * `2000-DECIDE-ACTION` **(I/O & Config Routines)** (Impact: 24.1)
  * `1100-RECEIVE-MAP` **(I/O & Config Routines)** (Impact: 15.9)
  * `3200-SETUP-SCREEN-VARS` **(I/O & Config Routines)** (Impact: 14.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 113 instances
* *State Mutation (weighted view):* 509
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 166`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 283`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` COCOM01Y, COCRDUP, COTTL01Y, CSDAT01Y, CSMSG01Y, CSMSG02Y, CSSTRPFY, CSUSR01Y...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_files/aws-mainframe-modernization-carddemo/positive/COCRDLIC.cbl` (COBOL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.922)
- **Top Global Matches:** file_cluster_4: 7.922, file_cluster_6: 10.479, file_cluster_12: 12.064
- **Magnitude:** 713.06 | **LOC:** 1460 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (70.4%), Complexity Load (formerly Cognitive Load) (46.0%), Dead Code Surface (formerly Dead Code) (7.1%), Connectivity (formerly Api Exposure) (1.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `0000-MAIN` **(I/O & Config Routines)** (Impact: 38.2)
  * `9000-READ-FORWARD` **(I/O & Config Routines)** (Impact: 28.9)
  * `1250-SETUP-ARRAY-ATTRIBS` **(I/O & Config Routines)** (Impact: 27.2)
  * `9100-READ-BACKWARDS` **(I/O & Config Routines)** (Impact: 19.4)
  * `1300-SETUP-SCREEN-ATTRS` **(I/O & Config Routines)** (Impact: 18.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 79 instances
* *State Mutation (weighted view):* 455
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 148`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 297`, Commented-Out Code `dead_code: 7`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 1`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` COCOM01Y, COCRDLI, COTTL01Y, CSDAT01Y, CSMSG01Y, CSSTRPFY, CSUSR01Y, CVACT02Y...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_files/aws-mainframe-modernization-carddemo/positive/COTRN00C.cbl` (COBOL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.308)
- **Top Global Matches:** file_cluster_4: 7.308, file_cluster_2: 9.574, file_cluster_15: 9.66
- **Magnitude:** 681.08 | **LOC:** 700 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (86.6%), Complexity Load (formerly Cognitive Load) (38.4%), Dead Code Surface (formerly Dead Code) (5.4%), Connectivity (formerly Api Exposure) (2.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PROCESS-ENTER-KEY` **(I/O & Config Routines)** (Impact: 27.2)
    * *Intent:* *----------------------------------------------------------------* * PROCESS-ENTER-KEY *------------...
  * `POPULATE-TRAN-DATA` **(I/O & Config Routines)** (Impact: 16.2)
    * *Intent:* *----------------------------------------------------------------* * POPULATE-TRAN-DATA *-----------...
  * `INITIALIZE-TRAN-DATA` **(I/O & Config Routines)** (Impact: 15.8)
    * *Intent:* *----------------------------------------------------------------* * INITIALIZE-TRAN-DATA *---------...
  * `PROCESS-PAGE-FORWARD` **(I/O & Config Routines)** (Impact: 15.5)
    * *Intent:* *----------------------------------------------------------------* * PROCESS-PAGE-FORWARD *---------...
  * `PROCESS-PAGE-BACKWARD` **(I/O & Config Routines)** (Impact: 14.2)
    * *Intent:* *----------------------------------------------------------------* * PROCESS-PAGE-BACKWARD *--------...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 164 instances
* *State Mutation (weighted view):* 525
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 104`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 197`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 1`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` COCOM01Y, COTRN00, COTTL01Y, CSDAT01Y, CSMSG01Y, CVTRA05Y, DFHAID, DFHBMSCA
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_files/aws-mainframe-modernization-carddemo/positive/COUSR00C.cbl` (COBOL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.322)
- **Top Global Matches:** file_cluster_4: 7.322, file_cluster_2: 9.587, file_cluster_15: 9.674
- **Magnitude:** 667.82 | **LOC:** 696 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (86.0%), Complexity Load (formerly Cognitive Load) (38.8%), Connectivity (formerly Api Exposure) (2.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PROCESS-ENTER-KEY` **(I/O & Config Routines)** (Impact: 27.2)
    * *Intent:* *----------------------------------------------------------------* * PROCESS-ENTER-KEY *------------...
  * `POPULATE-USER-DATA` **(I/O & Config Routines)** (Impact: 15.9)
    * *Intent:* *----------------------------------------------------------------* * POPULATE-USER-DATA *-----------...
  * `INITIALIZE-USER-DATA` **(I/O & Config Routines)** (Impact: 15.8)
    * *Intent:* *----------------------------------------------------------------* * INITIALIZE-USER-DATA *---------...
  * `PROCESS-PAGE-FORWARD` **(I/O & Config Routines)** (Impact: 15.5)
    * *Intent:* *----------------------------------------------------------------* * PROCESS-PAGE-FORWARD *---------...
  * `PROCESS-PAGE-BACKWARD` **(I/O & Config Routines)** (Impact: 14.2)
    * *Intent:* *----------------------------------------------------------------* * PROCESS-PAGE-BACKWARD *--------...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 160 instances
* *State Mutation (weighted view):* 512
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 192`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 1`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` COCOM01Y, COTTL01Y, COUSR00, CSDAT01Y, CSMSG01Y, CSUSR01Y, DFHAID, DFHBMSCA
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `clients/cobol-lsp-vscode-extension/src/__tests__/provider/TarCopybookFileSystemProvider.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.18)
- **Top Global Matches:** file_cluster_10: 4.18, file_cluster_2: 6.542, file_cluster_13: 7.203
- **Magnitude:** 575.25 | **LOC:** 287 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (54.5%), Guard Balance (formerly Safety Score) (39.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (29.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 61
* *State Mutation (weighted view):* 5
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* File & Network I/O `io: 9`, Async & Concurrency `concurrency: 41`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 49`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` TarCopybookFileSystemProvider, TarUtil, promises, vscode
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_files/aws-mainframe-modernization-carddemo/positive/COTRN02C.cbl` (COBOL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.397)
- **Top Global Matches:** file_cluster_4: 7.397, file_cluster_15: 8.997, file_cluster_2: 9.121
- **Magnitude:** 558.38 | **LOC:** 784 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (76.9%), Complexity Load (formerly Cognitive Load) (46.8%), Connectivity (formerly Api Exposure) (2.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `VALIDATE-INPUT-DATA-FIELDS` **(I/O & Config Routines)** (Impact: 56.1)
    * *Intent:* *----------------------------------------------------------------* * VALIDATE-INPUT-DATA-FIELDS *---...
  * `MAIN-PARA` **(I/O & Config Routines)** (Impact: 16.6)
  * `PROCESS-ENTER-KEY` **(I/O & Config Routines)** (Impact: 10.2)
    * *Intent:* *----------------------------------------------------------------* * PROCESS-ENTER-KEY *------------...
  * `VALIDATE-INPUT-KEY-FIELDS` **(I/O & Config Routines)** (Impact: 8.9)
    * *Intent:* *----------------------------------------------------------------* * VALIDATE-INPUT-KEY-FIELDS *----...
  * `WRITE-TRANSACT-FILE` **(I/O & Config Routines)** (Impact: 8.0)
    * *Intent:* *----------------------------------------------------------------* * WRITE-TRANSACT-FILE *----------...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 110 instances
* *State Mutation (weighted view):* 403
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 183`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 1`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` COCOM01Y, COTRN02, COTTL01Y, CSDAT01Y, CSMSG01Y, CVACT01Y, CVACT03Y, CVTRA05Y...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_files/cicsGenApp/positive/lgipdb01.cbl` (COBOL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 7.879)
- **Top Global Matches:** file_cluster_2: 7.879, file_cluster_9: 7.902, file_cluster_15: 8.106
- **Magnitude:** 546.46 | **LOC:** 1238 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 0.246; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (68.3%), Complexity Load (formerly Cognitive Load) (38.1%), Dead Code Surface (formerly Dead Code) (6.2%), Connectivity (formerly Api Exposure) (1.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MAINLINE` **(I/O & Config Routines)** (Impact: 20.2)
    * *Intent:* *----------------------------------------------------------------*
  * `GET-ENDOW-DB2-INFO` **(I/O & Config Routines)** (Impact: 16.3)
    * *Intent:* *----------------------------------------------------------------* *================================...
  * `GET-MOTOR-DB2-INFO` **(I/O & Config Routines)** (Impact: 13.7)
    * *Intent:* *================================================================* * Use Select on join of Policy an...
  * `GET-HOUSE-DB2-INFO` **(I/O & Config Routines)** (Impact: 13.2)
    * *Intent:* *================================================================* * Use Select on join of Policy an...
  * `GET-Commercial-DB2-INFO-1` **(I/O & Config Routines)** (Impact: 11.5)
    * *Intent:* *================================================================* * Use Select on join of Policy an...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 104 instances
* *State Mutation (weighted view):* 394
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 74`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 186`, Commented-Out Code `dead_code: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 24`, Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.246
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001092
  * `Imports (Out-Degree: 3):` LGCMAREA, LGPOLICY, SQLCA
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `clients/analysis/src/vm/listing.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.385)
- **Top Global Matches:** file_cluster_4: 7.385, file_cluster_16: 7.812, file_cluster_15: 7.967
- **Magnitude:** 523.0 | **LOC:** 888 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 0.459; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.9%), Guard Balance (formerly Safety Score) (64.8%)
- **Documentation Coverage:** 78.4615% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addInstructionsForNode` **(Compute Cores)** (Impact: 73.2)
  * `processPlaceholders` **(I/O & Config Routines)** (Impact: 30.4)
  * `getProcedurePositionsByNames` **(Compute Cores)** (Impact: 15.3)
  * `addChildren` **(Stateful Encapsulated Methods)** (Impact: 14.1)
  * `getProcedurePositionByName` **(Defensive Guards)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 74 instances
* *State Mutation (weighted view):* 250
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 93`, Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* State Mutation `state_mutation: 102`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.459
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.002378
  * `Imports (Out-Degree: 4):` cfast, instructions, utils, vm
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `clients/cobol-lsp-vscode-extension/src/test/suite/lsp.spec.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.063)
- **Top Global Matches:** file_cluster_10: 7.063, file_cluster_15: 7.846, file_cluster_2: 8.404
- **Magnitude:** 473.04 | **LOC:** 910 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (48.9%), Dead Code Surface (formerly Dead Code) (7.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `normalizeLineEndings` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 50 instances
* *Async & Concurrency (weighted view):* 430
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 217`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 26`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 180`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Test Assertions `test: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` testHelper, assert, path, vscode
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `clients/cobol-lsp-vscode-extension/src/__tests__/services/ProcessorGroupsLoader.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.151)
- **Top Global Matches:** file_cluster_10: 4.151, file_cluster_2: 6.798, file_cluster_13: 7.196
- **Magnitude:** 467.67 | **LOC:** 240 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.5%), Mutation Surface (formerly State Flux) (75.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (59.2%), Guard Balance (formerly Safety Score) (42.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 18`
* *Architecture:* Async & Concurrency `concurrency: 11`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Test Assertions `test: 43`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` getE4EMock.utility, vscode, constants, ExternalAPIsService, ProcessorGroupsLoader, CopybookDownloaderForE4E, DatasetLib, LocalPathLib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `clients/cobol-lsp-vscode-extension/src/test/suite/cfast.spec.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.338)
- **Top Global Matches:** file_cluster_10: 5.338, file_cluster_0: 6.307, file_cluster_2: 6.499
- **Magnitude:** 408.89 | **LOC:** 213 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (26.9%), Connectivity (formerly Api Exposure) (7.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 27`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` testHelper, assert, vscode
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `clients/cobol-lsp-vscode-extension/src/__tests__/services/BridgeForGitSupport.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.8)
- **Top Global Matches:** file_cluster_10: 4.8, file_cluster_2: 7.54, file_cluster_13: 7.79
- **Magnitude:** 407.14 | **LOC:** 135 | **CtrlFlow:** 5.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (95.9%), Guard Balance (formerly Safety Score) (42.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 39
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Async & Concurrency `concurrency: 14`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` vscode, BridgeForGitLoader, ExternalAPIsService, ProcessorGroups, ProcessorGroupsLoader, vscode
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_files/aws-mainframe-modernization-carddemo/positive/CBTRN02C.cbl` (COBOL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.467)
- **Top Global Matches:** file_cluster_2: 6.467, file_cluster_11: 6.651, file_cluster_15: 6.901
- **Magnitude:** 401.88 | **LOC:** 732 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (67.8%), Complexity Load (formerly Cognitive Load) (33.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `1000-DALYTRAN-GET-NEXT` **(I/O & Config Routines)** (Impact: 10.2)
    * *Intent:* *---------------------------------------------------------------*
  * `2700-UPDATE-TCATBAL` **(I/O & Config Routines)** (Impact: 9.8)
    * *Intent:* *---------------------------------------------------------------*
  * `CBTRN02C` **(I/O & Config Routines)** (Impact: 9.1)
    * *Intent:* *****************************************************************
  * `1500-B-LOOKUP-ACCT` **(I/O & Config Routines)** (Impact: 8.5)
  * `2700-A-CREATE-TCATBAL-REC` **(I/O & Config Routines)** (Impact: 6.1)
    * *Intent:* *---------------------------------------------------------------*
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 238
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 136`
* *Architecture:* File & Network I/O `io: 15`, Imports & Includes `import: 5`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` CVACT01Y, CVACT03Y, CVTRA01Y, CVTRA05Y, CVTRA06Y
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_files/aws-mainframe-modernization-carddemo/positive/COCRDSLC.cbl` (COBOL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.117)
- **Top Global Matches:** file_cluster_4: 8.117, file_cluster_12: 8.615, file_cluster_11: 9.7
- **Magnitude:** 389.64 | **LOC:** 888 | **CtrlFlow:** 10.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (69.0%), Complexity Load (formerly Cognitive Load) (45.7%), Dead Code Surface (formerly Dead Code) (5.2%), Connectivity (formerly Api Exposure) (2.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `0000-MAIN` **(I/O & Config Routines)** (Impact: 25.2)
  * `1300-SETUP-SCREEN-ATTRS` **(I/O & Config Routines)** (Impact: 18.9)
  * `1200-SETUP-SCREEN-VARS` **(I/O & Config Routines)** (Impact: 11.1)
  * `9100-GETCARD-BYACCTCARD` **(I/O & Config Routines)** (Impact: 8.9)
  * `2220-EDIT-CARD` **(I/O & Config Routines)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 248
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 138`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` COCOM01Y, COCRDSL, COTTL01Y, CSDAT01Y, CSMSG01Y, CSMSG02Y, CSSTRPFY, CSUSR01Y...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `server/engine/src/main/java/org/eclipse/lsp/cobol/core/engine/processors/SectionNodeProcessorHelper.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.294)
- **Top Global Matches:** file_cluster_5: 6.294, file_cluster_12: 8.729, file_cluster_7: 9.536
- **Magnitude:** 387.86 | **LOC:** 774 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **28**; blast radius 0.247; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.4%), Guard Balance (formerly Safety Score) (63.1%), Complexity Load (formerly Cognitive Load) (23.9%), Debt Markers (formerly Tech Debt) (12.2%)
- **Documentation Coverage:** 89.4737% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processDefinition` **(Many-Argument Workhorses)** (Impact: 28.2)
  * `handleRedefines` **(Stateful Encapsulated Methods)** (Impact: 16.4)
    * *Intent:* // TODO: 66 and 88 cannot be redefined
  * `processRenamesClauseAndGetIndex` **(Stateful Encapsulated Methods)** (Impact: 15.7)
  * `adjustVariableNodeInsideCopyNode` **(Stateful Encapsulated Methods)** (Impact: 14.5)
  * `insertCopybook` **(Stateful Encapsulated Methods)** (Impact: 13.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 96
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 158`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 36`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.247
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.001179
  * `Imports (Out-Degree: 15):` com.google.common.collect.ImmutableList, com.google.common.collect.ImmutableSet, com.google.common.collect.Iterables, java.util.*, java.util.function.Function, java.util.stream.Collectors, java.util.stream.Collectors.groupingBy, lombok.experimental.UtilityClass...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tests/test_files/aws-mainframe-modernization-carddemo/positive/COACTVWC.cbl` (COBOL | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.129)
- **Top Global Matches:** file_cluster_12: 7.129, file_cluster_11: 8.128, file_cluster_2: 8.869
- **Magnitude:** 383.26 | **LOC:** 942 | **CtrlFlow:** 8.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (67.2%), Complexity Load (formerly Cognitive Load) (43.5%), Dead Code Surface (formerly Dead Code) (6.8%), Connectivity (formerly Api Exposure) (2.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `0000-MAIN` **(I/O & Config Routines)** (Impact: 23.6)
  * `1200-SETUP-SCREEN-VARS` **(I/O & Config Routines)** (Impact: 11.8)
  * `1300-SETUP-SCREEN-ATTRS` **(I/O & Config Routines)** (Impact: 10.6)
  * `9200-GETCARDXREF-BYACCT` **(I/O & Config Routines)** (Impact: 8.4)
  * `9300-GETACCTDATA-BYACCT` **(I/O & Config Routines)** (Impact: 8.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 245
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 153`, Commented-Out Code `dead_code: 4`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` COACTVW, COCOM01Y, COTTL01Y, CSDAT01Y, CSMSG01Y, CSMSG02Y, CSSTRPFY, CSUSR01Y...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `clients/cobol-lsp-vscode-extension/src/__tests__/services/copybook/libs/DatasetLib.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.017)
- **Top Global Matches:** file_cluster_10: 4.017, file_cluster_2: 6.631, file_cluster_13: 7.189
- **Magnitude:** 381.32 | **LOC:** 312 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (49.9%), Complexity Load (formerly Cognitive Load) (47.1%), Guard Balance (formerly Safety Score) (42.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 49
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 12`
* *Architecture:* File & Network I/O `io: 4`, Async & Concurrency `concurrency: 29`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 57`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` vscode, constants, ExternalAPIsService, ZoweExplorerDownloader, DatasetLib, Utils, vscode
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `clients/cobol-lsp-vscode-extension/src/test/suite/lsp.spec.copybooks.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.675)
- **Top Global Matches:** file_cluster_10: 4.675, file_cluster_2: 7.164, file_cluster_13: 7.748
- **Magnitude:** 380.12 | **LOC:** 278 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (80.0%), Guard Balance (formerly Safety Score) (48.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Async & Concurrency (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Async & Concurrency `concurrency: 55`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` testHelper, assert, path, vscode
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_files/aws-mainframe-modernization-carddemo/positive/CORPT00C.cbl` (COBOL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.079)
- **Top Global Matches:** file_cluster_4: 7.079, file_cluster_6: 9.981, file_cluster_2: 12.081
- **Magnitude:** 363.46 | **LOC:** 650 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (74.0%), Complexity Load (formerly Cognitive Load) (45.3%), Connectivity (formerly Api Exposure) (2.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PROCESS-ENTER-KEY` **(I/O & Config Routines)** (Impact: 41.5)
    * *Intent:* *----------------------------------------------------------------* * PROCESS-ENTER-KEY *------------...
  * `SUBMIT-JOB-TO-INTRDR` **(I/O & Config Routines)** (Impact: 12.4)
    * *Intent:* *----------------------------------------------------------------* * SUBMIT-JOB-TO-INTRDR *---------...
  * `MAIN-PARA` **(I/O & Config Routines)** (Impact: 11.0)
  * `WIRTE-JOBSUB-TDQ` **(I/O & Config Routines)** (Impact: 5.0)
    * *Intent:* *----------------------------------------------------------------* * WIRTE-JOBSUB-TDQ *-------------...
  * `SEND-TRNRPT-SCREEN` **(I/O & Config Routines)** (Impact: 4.2)
    * *Intent:* *----------------------------------------------------------------* * SEND-TRNRPT-SCREEN *-----------...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 63 instances
* *State Mutation (weighted view):* 270
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 144`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` COCOM01Y, CORPT00, COTTL01Y, CSDAT01Y, CSMSG01Y, CVTRA05Y, DFHAID, DFHBMSCA
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `clients/cobol-lsp-vscode-extension/src/commands/SmartTabCommand.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.395)
- **Top Global Matches:** file_cluster_12: 6.395, file_cluster_16: 7.193, file_cluster_15: 7.294
- **Magnitude:** 360.9 | **LOC:** 637 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **2**; blast radius 0.263; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.0%), Connectivity (formerly Api Exposure) (26.6%)
- **Documentation Coverage:** 56.7568% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleRangeSelectionSmartOutCommand` **(Many-Argument Workhorses)** (Impact: 28.9)
  * `handleRangeSelection` **(Many-Argument Workhorses)** (Impact: 20.7)
  * `getActualSelectionForTab` **(Compute Cores)** (Impact: 19.0)
    * *Intent:* /** * * @param editor is a vscode text editor * @returns array of selection for tabbing */
  * `getRule` **(Compute Cores)** (Impact: 17.2)
    * *Intent:* /** * Founds a tab rule for current line * @param editor * @param line is a current line number for ...
  * `getPrevPosition` **(Many-Argument Workhorses)** (Impact: 14.6)
    * *Intent:* /** * Calculate previous column predefined position * @param character is the current cursor positio...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 49`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.263
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.001572
  * `Imports (Out-Degree: 1):` SmartTabSettings, vscode
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `server/engine/src/test/java/org/eclipse/lsp/cobol/positive/PositiveTest.java` (JAVA) | Magnitude: 60.7 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 148), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Imports & Includes (import: 36), Calls & Signatures With Arguments (args: 26)
- `server/engine/src/main/java/org/eclipse/lsp/cobol/lsp/handlers/workspace/DidChangeConfigurationHandler.java` (JAVA) | Magnitude: 37.62 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Imports & Includes (import: 19), Private Scope (private/static/_name) (encapsulation: 14)
- `server/engine/src/main/java/org/eclipse/lsp/cobol/implicitDialects/cics/utility/CICSQueryOptionsCheckUtility.java` (JAVA) | Magnitude: 25.18 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Imports & Includes (import: 10), Branches & Conditionals (branch: 7)
- `server/engine/src/main/java/org/eclipse/lsp/cobol/core/engine/processors/ExitPerformValidator.java` (JAVA) | Magnitude: 9.68 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 7), Public / Exported Surface (api: 2)
- `server/engine/src/main/java/org/eclipse/lsp/cobol/core/visitor/KeywordSuggestions.java` (JAVA) | Magnitude: 4.06 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 7), Comprehensions & Collection Pipelines (comprehensions: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `server/engine/src/main/java/org/eclipse/lsp/cobol/core/engine/processors/FunctionReferenceProcessor.java` (JAVA) | Magnitude: 8.96 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 5), Calls & Signatures With Arguments (args: 4)
- `clients/cobol-lsp-vscode-extension/src/services/copybookLibs/DatasetLib.ts` (TYPESCRIPT) | Magnitude: 49.34 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Async & Concurrency (concurrency: 11), Branches & Conditionals (branch: 10)
- `clients/cobol-lsp-vscode-extension/src/services/copybookLibs/LocalPathLib.ts` (TYPESCRIPT) | Magnitude: 50.34 | Delta: **0.145** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Async & Concurrency (concurrency: 12), Variable Declarations (core_var_decl: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/test_files/aws-mainframe-modernization-carddemo/positive/COUSR02C.cbl` (COBOL) | Magnitude: 289.96 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 303), State Mutation (state_mutation: 88), Branches & Conditionals (branch: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 43)
- `tests/test_files/aws-mainframe-modernization-carddemo/positive/CBACT04C.cbl` (COBOL) | Magnitude: 337.14 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 552), Structural Keywords (return/def/void/export) (structural_boundaries: 130), State Mutation (state_mutation: 111), Branches & Conditionals (branch: 86)
- `server/engine/src/test/java/org/eclipse/lsp/cobol/ClientServerTestModule.java` (JAVA) | Magnitude: 12.88 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 115), Space Indentation (indent_spaces: 69), Imports & Includes (import: 44), Private Scope (private/static/_name) (encapsulation: 8)
- `tests/test_files/cicsGenApp/positive/lgipvs01.cbl` (COBOL) | Magnitude: 58.16 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 128), State Mutation (state_mutation: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 10)
- `tests/test_files/aws-mainframe-modernization-carddemo/positive/COUSR03C.cbl` (COBOL) | Magnitude: 209.22 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 251), State Mutation (state_mutation: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Branches & Conditionals (branch: 34)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `server/common/src/main/java/org/eclipse/lsp/cobol/common/mapping/MappingHelper.java` (JAVA) | Magnitude: 20.44 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 6), Error Exits (raise/throw/abort) (panics_and_aborts: 6)
- `server/engine/src/main/java/org/eclipse/lsp/cobol/implicitDialects/cics/processor/CICSImplicitVariablesProcessor.java` (JAVA) | Magnitude: 18.36 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 8), Branches & Conditionals (branch: 5)
- `server/engine/src/test/java/org/eclipse/lsp/cobol/service/delegates/completions/VariableCompletionTest.java` (JAVA) | Magnitude: 15.28 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Imports & Includes (import: 13), Variable Declarations (core_var_decl: 8)
- `server/engine/src/test/java/org/eclipse/lsp/cobol/usecases/TestNestedCopybookMultipleUseInCobolDocument.java` (JAVA) | Magnitude: 6.6 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Imports & Includes (import: 13), Test Assertions (test: 7)
- `server/engine/src/main/java/org/eclipse/lsp/cobol/core/engine/processors/ProgramEndCheck.java` (JAVA) | Magnitude: 25.0 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 9), Branches & Conditionals (branch: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `server/engine/src/main/java/org/eclipse/lsp/cobol/service/delegates/completions/VariableCompletion.java` (JAVA) | Magnitude: 33.0 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Imports & Includes (import: 23), Comprehensions & Collection Pipelines (comprehensions: 11)
- `server/dialect-daco/src/main/java/org/eclipse/lsp/cobol/dialects/daco/DialectParserListener.java` (JAVA) | Magnitude: 14.76 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Imports & Includes (import: 15), Calls & Signatures With Arguments (args: 6)
- `server/dialect-idms/src/main/java/org/eclipse/lsp/cobol/dialects/idms/DialectParserListener.java` (JAVA) | Magnitude: 14.76 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Imports & Includes (import: 15), Calls & Signatures With Arguments (args: 6)
- `server/common/src/main/java/org/eclipse/lsp/cobol/common/model/tree/ProgramIdNode.java` (JAVA) | Magnitude: 13.54 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 10), Decorators, Annotations & Attributes (decorators: 8)
- `server/common/src/main/java/org/eclipse/lsp/cobol/common/model/tree/ParagraphNode.java` (JAVA) | Magnitude: 6.84 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 6), Imports & Includes (import: 5), Public / Exported Surface (api: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `clients/analysis/src/__tests__/__resources__/cfgraph/case91.cbl` (COBOL) | Magnitude: 5.96 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Function Declarations (func_start: 4), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 3)
- `server/engine/src/test/java/org/eclipse/lsp/cobol/utils/AstToJsonTest.java` (JAVA) | Magnitude: 5.44 | Delta: **0.162** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 6), Test Assertions (test: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `server/dialect-daco/src/test/java/org/eclipse/lsp/cobol/dialects/daco/utils/Fixtures.java` (JAVA) | Magnitude: 6.46 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 6), Public / Exported Surface (api: 3), Documentation Blocks (doc: 3)
- `server/dialect-idms/src/test/java/org/eclipse/lsp/cobol/dialects/idms/utils/Fixtures.java` (JAVA) | Magnitude: 6.46 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 6), Public / Exported Surface (api: 3), Documentation Blocks (doc: 3)
- `server/engine/src/main/java/org/eclipse/lsp/cobol/core/model/NodeUtils.java` (JAVA) | Magnitude: 12.4 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Comprehensions & Collection Pipelines (comprehensions: 9), Imports & Includes (import: 7)
- `clients/cobol-lsp-vscode-extension/src/services/BridgeForGitLoader.ts` (TYPESCRIPT) | Magnitude: 42.88 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Variable Declarations (core_var_decl: 12), Calls & Signatures With Arguments (args: 6)
- `server/common/src/main/java/org/eclipse/lsp/cobol/common/copybook/CopybookId.java` (JAVA) | Magnitude: 7.24 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Space Indentation (indent_spaces: 10), Documentation Blocks (doc: 4), Imports & Includes (import: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `server/engine/src/test/java/org/eclipse/lsp/cobol/core/engine/processors/RootNodeUpdateCopyNodesByPositionInTreeTest.java` (JAVA) | Magnitude: 13.62 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Structural Keywords (return/def/void/export) (structural_boundaries: 58), Imports & Includes (import: 14), Variable Declarations (core_var_decl: 12)
- `server/engine/src/main/java/org/eclipse/lsp/cobol/implicitDialects/cics/utility/CICSTransformOptionsCheckUtility.java` (JAVA) | Magnitude: 28.46 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 8), Imports & Includes (import: 7)
- `server/engine/src/main/java/org/eclipse/lsp/cobol/dialects/hp/CopybookParser.java` (JAVA) | Magnitude: 39.88 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 12)
- `clients/cobol-lsp-vscode-extension/src/services/ControlFlowService.ts` (TYPESCRIPT) | Magnitude: 356.6 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 426), Branches & Conditionals (branch: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 88), Calls & Signatures With Arguments (args: 52)
- `server/common/src/main/java/org/eclipse/lsp/cobol/common/mapping/TextMapReplacer.java` (JAVA) | Magnitude: 117.78 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 195), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Variable Declarations (core_var_decl: 37), Branches & Conditionals (branch: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `clients/analysis/src/vm/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `server/engine/src/test/java/org/eclipse/lsp/cobol/service/delegates/completions/MockCompletionModel.java` (JAVA) | Magnitude: 16.16 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Imports & Includes (import: 14), Variable Declarations (core_var_decl: 10)
- `server/common/src/main/java/org/eclipse/lsp/cobol/common/model/tree/ProgramSubtype.java` (JAVA) | Magnitude: 4.78 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `server/common/src/main/java/org/eclipse/lsp/cobol/common/mapping/ReplaceStrategy.java` (JAVA) | Magnitude: 2.44 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Documentation Blocks (doc: 2), Imports & Includes (import: 2), Space Indentation (indent_spaces: 2)
- `tests/test_files/cicsGenApp/positive/lgipdb01.cbl` (COBOL) | Magnitude: 546.46 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 893), State Mutation (state_mutation: 186), Branches & Conditionals (branch: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 54)
- `server/engine/src/test/java/org/eclipse/lsp/cobol/usecases/TestExecCicsSendStatementsArgumentsOrder.java` (JAVA) | Magnitude: 3.74 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 4), Calls & Signatures With Arguments (args: 1)
- `server/test/src/main/java/org/eclipse/lsp/cobol/test/UseCaseInitializer.java` (JAVA) | Magnitude: 3.2 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 2), Documentation Blocks (doc: 2), Calls & Signatures With Arguments (args: 1)
- `clients/cobol-lsp-vscode-extension/src/services/reporter/model.ts` (TYPESCRIPT) | Magnitude: 18.28 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Class / Struct Declarations (class_start: 3), Public / Exported Surface (api: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `server/engine/src/main/java/org/eclipse/lsp/cobol/implicitDialects/cics/utility/CICSIssueOptionsCheckUtility.java` (JAVA) | Magnitude: 125.8 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 310), Structural Keywords (return/def/void/export) (structural_boundaries: 62), Branches & Conditionals (branch: 47), Calls & Signatures With Arguments (args: 28)
- `server/engine/src/main/java/org/eclipse/lsp/cobol/cfg/CFASTBuilderImpl.java` (JAVA) | Magnitude: 209.64 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 282), Structural Keywords (return/def/void/export) (structural_boundaries: 96), Branches & Conditionals (branch: 85), Defensive Checks (assert/try/guards) (safety: 43)
- `tests/test_files/aws-mainframe-modernization-carddemo/positive/COACTUPC.cbl` (COBOL) | Magnitude: 2165.24 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3372), State Mutation (state_mutation: 700), Branches & Conditionals (branch: 401), Structural Keywords (return/def/void/export) (structural_boundaries: 155)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `server/dialect-idms/src/main/java/org/eclipse/lsp/cobol/dialects/idms/IdmsCopybookService.java` (JAVA) | Magnitude: 24.54 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Imports & Includes (import: 21), Variable Declarations (core_var_decl: 13)
- `server/dialect-daco/src/main/java/org/eclipse/lsp/cobol/dialects/daco/DaCoMaidProcessor.java` (JAVA) | Magnitude: 112.4 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 247), Structural Keywords (return/def/void/export) (structural_boundaries: 70), Variable Declarations (core_var_decl: 59), camelCase Names (design_camel_case: 34)
- `server/engine/src/test/java/org/eclipse/lsp/cobol/usecases/TestLineContinuationForVariable.java` (JAVA) | Magnitude: 3.02 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Imports & Includes (import: 13), Comprehensions & Collection Pipelines (comprehensions: 5)
- `server/engine/src/test/java/org/eclipse/lsp/cobol/service/delegates/completions/ParagraphCompletionTest.java` (JAVA) | Magnitude: 11.52 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Imports & Includes (import: 11), Test Assertions (test: 6)
- `server/engine/src/test/java/org/eclipse/lsp/cobol/service/delegates/completions/SectionCompletionTest.java` (JAVA) | Magnitude: 11.52 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Imports & Includes (import: 11), Test Assertions (test: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `server/common/src/main/java/org/eclipse/lsp/cobol/common/model/Locality.java` (JAVA) | Magnitude: 5.64 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Space Indentation (indent_spaces: 11), Decorators, Annotations & Attributes (decorators: 7), Imports & Includes (import: 6)
- `server/engine/src/test/java/org/eclipse/lsp/cobol/core/MessageServiceParserTest.java` (JAVA) | Magnitude: 22.18 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 109), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Test Assertions (test: 37), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 26)
- `server/engine/src/test/java/org/eclipse/lsp/cobol/core/utils/CustomToken.java` (JAVA) | Magnitude: 44.3 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Public / Exported Surface (api: 22), Decorators, Annotations & Attributes (decorators: 17)
- `tests/native-executable-tests/src/util/util.ts` (TYPESCRIPT) | Magnitude: 13.24 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 11), Calls & Signatures With Arguments (args: 4), Imports & Includes (import: 4)
- `tests/test_files/aws-mainframe-modernization-carddemo/copybooks/CSUTLDPY.cpy` (COBOL) | Magnitude: 13.97 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 289), State Mutation (state_mutation: 69), Branches & Conditionals (branch: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `tests/test_files/cicsGenApp/positive/lgastat1.cbl` (COBOL) | Magnitude: 44.52 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 106), State Mutation (state_mutation: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `clients/cobol-lsp-vscode-extension/src/__tests__/services/ControlFlowService.spec.ts` -> Churn: **67.94%** | Cog Load: 100.0% | Debt: 41.3513%
- `clients/cobol-lsp-vscode-extension/src/services/ExternalAPIsService.ts` -> Churn: **67.93%** | Cog Load: 57.9499% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `clients/cobol-lsp-vscode-extension/src/__tests__/provider/TarCopybookFileSystemProvider.spec.ts` -> **Aman Prashant** (100.0% isolated ownership) | Magnitude: 575.25
- `clients/cobol-lsp-vscode-extension/src/__tests__/services/copybook/libs/DatasetLib.spec.ts` -> **slavek-kucera** (100.0% isolated ownership) | Magnitude: 381.32
- `clients/cobol-lsp-vscode-extension/src/test/suite/testHelper.ts` -> **Leonid Baranov** (100.0% isolated ownership) | Magnitude: 299.82
- `clients/cobol-lsp-vscode-extension/src/__tests__/services/copybook/libs/USSPathLib.spec.ts` -> **slavek-kucera** (100.0% isolated ownership) | Magnitude: 223.85
- `server/engine/src/main/java/org/eclipse/lsp/cobol/lsp/SourceUnitGraph.java` -> **slavek-kucera** (100.0% isolated ownership) | Magnitude: 199.38

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `server/engine/src/main/java/org/eclipse/lsp/cobol/service/DocumentModelService.java` -> **Severity: 0.248** (Bridge: 0.0029 * Flux: 86.8266%)
- `server/engine/src/main/java/org/eclipse/lsp/cobol/implicitDialects/cics/CICSVisitor.java` -> **Severity: 0.22** (Bridge: 0.0023 * Flux: 97.2313%)
- `server/engine/src/main/java/org/eclipse/lsp/cobol/implicitDialects/cics/utility/CICSOptionsCheckUtility.java` -> **Severity: 0.208** (Bridge: 0.0021 * Flux: 99.9947%)
- `server/common/src/main/java/org/eclipse/lsp/cobol/common/mapping/ExtendedText.java` -> **Severity: 0.158** (Bridge: 0.0016 * Flux: 100.0%)
- `server/engine/src/main/java/org/eclipse/lsp/cobol/implicitDialects/cics/CICSDialect.java` -> **Severity: 0.121** (Bridge: 0.0029 * Flux: 41.2281%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `server/common/src/main/java/org/eclipse/lsp/cobol/common/model/tree/Node.java` -> **Severity: 15.274** (Embedded: 0.2251 * Error Risk: 67.8497%)
- `server/common/src/main/java/org/eclipse/lsp/cobol/common/error/SyntaxError.java` -> **Severity: 13.805** (Embedded: 0.1726 * Error Risk: 80.0%)
- `server/common/src/main/java/org/eclipse/lsp/cobol/common/symbols/ProcedureId.java` -> **Severity: 10.729** (Embedded: 0.1341 * Error Risk: 80.0%)
- `server/common/src/main/java/org/eclipse/lsp/cobol/common/model/Locality.java` -> **Severity: 10.49** (Embedded: 0.1948 * Error Risk: 53.8495%)
- `server/test/src/main/java/org/eclipse/lsp/cobol/test/engine/UseCaseEngine.java` -> **Severity: 9.088** (Embedded: 0.1925 * Error Risk: 47.216%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `server/test/src/main/java/org/eclipse/lsp/cobol/test/engine/UseCaseEngine.java` -> **Severity: 2677.035** (Blast Radius: 57.365 * Doc Risk: 46.6667%)
- `server/common/src/main/java/org/eclipse/lsp/cobol/common/error/ErrorSource.java` -> **Severity: 2344.1** (Blast Radius: 23.441 * Doc Risk: 100.0%)
- `server/common/src/main/java/org/eclipse/lsp/cobol/common/error/SyntaxError.java` -> **Severity: 1187.2** (Blast Radius: 11.872 * Doc Risk: 100.0%)
- `server/test/src/main/java/org/eclipse/lsp/cobol/test/CobolText.java` -> **Severity: 1176.2** (Blast Radius: 11.762 * Doc Risk: 100.0%)
- `server/common/src/main/java/org/eclipse/lsp/cobol/common/model/tree/ProgramNode.java` -> **Severity: 530.5** (Blast Radius: 5.305 * Doc Risk: 100.0%)

## 13. MAINFRAME SYSTEM FACTS (Named Relations & Record Layouts)
> **AI CONTEXT:** Named mainframe relations the structural signal counts flatten -- the call graph (`CALL`/CICS `LINK`·`XCTL`/JCL `EXEC PGM=`), the dataset boundary (`SELECT…ASSIGN` + `OPEN` modes, JCL `DD`→dataset), and record layouts (COBOL DATA DIVISION items, PL/I `DECLARE`d structures). BMS screen maps (every field's position, length and attributes, `screen_field_data`) are the 3270 UI surface. These are the schema of the system: use them to trace which program runs which, which dataset a job binds, and the shape of the records that flow between them. Extracted by the engine (`core/mainframe_boundary.py`) and carried in the master DB (`call_site_data`/`dataset_data`/`record_data`); resolution to files is redone per scan.

- **Coverage:** `256` files carry mainframe facts -- `180` call sites, `38` dataset bindings, `10925` record items.

- **DB2 table access:** `48` embedded SQL statements touching `9` tables (SELECT/INSERT/UPDATE/DELETE, cursors, host variables) in `sql_statement_data`; the program x table read/write matrix is `GalaxyIR.sql_table_access()`.

- **CICS operations:** `188` EXEC CICS operations naming a resource (`5` CONTAINER, `60` FILE, `89` MAP, `34` QUEUE); verb, direction, VALUE-resolved name and INTO/FROM record in `cics_resource_data`.

- **CICS task control:** `9` commands (`4` DELAY, `2` DEQ, `2` ENQ, `1` START); child transid (or its STRING-built pattern), channel, CHILD/REQID token and timing in `cics_task_data`.

### `tests/test_files/aws-mainframe-modernization-carddemo/positive/COACTUPC.cbl` (COBOL)
- **Calls:** `XCTL CDEMO-TO-PROGRAM`, `RETURN TRANSID LIT-THISTRANID`
- **COMMAREA passed:** `XCTL CDEMO-TO-PROGRAM ← CARDDEMO-COMMAREA`, `RETURN TRANSID CAUP ← WS-COMMAREA LENGTH(LENGTH OF WS-COMMAREA)`
- **Record layouts (580 items):** `WS-MISC-STORAGE (376)`, `WS-THIS-PROGCOMMAREA (162)`, `WS-LITERALS (33)`, `DFHCOMMAREA (2)`, `LIT-ALL-ALPHA-FROM (1)`, `LIT-ALL-ALPHANUM-FROM (1)`, `LIT-ALL-NUM-FROM (1)`, `LIT-ALPHA-SPACES-TO (1)`, `LIT-ALPHANUM-SPACES-TO (1)`, `LIT-NUM-SPACES-TO (1)`, `WS-COMMAREA (1)`
- **CICS operations:** `MAP CACTUPA (read/write)`, `FILE CXACAIX (read)`, `FILE ACCTDAT (read/update)`, `FILE CUSTDAT (read/update)`
- **Data moves:** 751 (COMPUTE 5, INITIALIZE 14, MOVE 620, STRING 112); most-fed items `WS-EDIT-ALPHANUM-ONLY`, `WS-RETURN-MSG`, `WS-EDIT-CURRENCY-9-2-F`, `ERROR-RESP`, `ERROR-RESP2`, `WS-EDIT-SIGNED-NUMBER-9V2-X`
- **Unit of work:** `1` commit / `1` rollback points; handlers `ABEND->ABEND-ROUTINE`, `ABEND->CANCEL`; `7/10` RESP results tested

### `tests/test_files/aws-mainframe-modernization-carddemo/copybooks/COTRN00.CPY` (COBOL)
- **Record layouts (712 items):** `COTRN0AI (356)`, `COTRN0AO (356)`

### `tests/test_files/aws-mainframe-modernization-carddemo/copybooks/COUSR00.CPY` (COBOL)
- **Record layouts (712 items):** `COUSR0AI (356)`, `COUSR0AO (356)`

### `tests/test_files/aws-mainframe-modernization-carddemo/copybooks/COACTUP.CPY` (COBOL)
- **Record layouts (652 items):** `CACTUPAI (326)`, `CACTUPAO (326)`

### `tests/test_files/cicsGenApp/copybooks/ssmap.cpy` (COBOL)
- **Record layouts (612 items):** `SSMAPP4I (112)`, `SSMAPP1I (77)`, `SSMAPP2I (67)`, `SSMAPC1I (62)`, `SSMAPP3I (62)`, `SSMAPP5I (52)`, `SSMAPP4O (46)`, `SSMAPP1O (32)`, `SSMAPP2O (28)`, `SSMAPC1O (26)`, `SSMAPP3O (26)`, `SSMAPP5O (22)`

### `tests/test_files/cicsGenApp/positive/lgwebst5.cbl` (COBOL)
- **Calls:** `START TRANSID SSST`
- **Record layouts (218 items):** `SYMBLIST (81)`, `WS-HEADER (6)`, `DFHCOMMAREA (5)`, `WS-HHMMSS (4)`, `WS-OLDV (4)`, `COUNTVAL (1)`, `COUNTSUCCESS (1)`, `COUNTERRORS (1)`, `COUNTINQ (1)`, `COUNTADD (1)`, `COUNTUPD (1)`, `COUNTDEL (1)` … (+111 more)
- **CICS operations:** `QUEUE WS-TSQname? (delete/read/write)`, `QUEUE WS-TSQNAME? (delete/write)`
- **CICS task control:** `START SSST`
- **Data moves:** 275 (COMPUTE 100, INITIALIZE 1, MOVE 124, STRING 50); most-fed items `COUNTERRORS`, `COUNTSUCCESS`, `WS-TSQNAME`, `NRATEVAL`, `COUNTADD`, `COUNTINQ`
- **Unit of work:** `0` commit / `0` rollback points; handlers none; `1/46` RESP results tested

### `tests/test_files/aws-mainframe-modernization-carddemo/copybooks/COCRDLI.CPY` (COBOL)
- **Record layouts (544 items):** `CCRDLIAI (272)`, `CCRDLIAO (272)`

### `tests/test_files/aws-mainframe-modernization-carddemo/copybooks/COACTVW.CPY` (COBOL)
- **Record layouts (448 items):** `CACTVWAI (224)`, `CACTVWAO (224)`

### `tests/test_files/aws-mainframe-modernization-carddemo/positive/COCRDUPC.cbl` (COBOL)
- **Calls:** `XCTL CDEMO-TO-PROGRAM`, `RETURN TRANSID LIT-THISTRANID`
- **COMMAREA passed:** `XCTL CDEMO-TO-PROGRAM ← CARDDEMO-COMMAREA`, `RETURN TRANSID CCUP ← WS-COMMAREA LENGTH(LENGTH OF WS-COMMAREA)`
- **Record layouts (179 items):** `WS-MISC-STORAGE (111)`, `WS-THIS-PROGCOMMAREA (42)`, `WS-LITERALS (23)`, `DFHCOMMAREA (2)`, `WS-COMMAREA (1)`
- **CICS operations:** `MAP CCRDUPA (read/write)`, `FILE CARDDAT (read/update)`
- **Data moves:** 219 (INITIALIZE 13, MOVE 201, STRING 5); most-fed items `ACCTSIDA OF CCRDUPAI`, `CARDSIDA OF CCRDUPAI`, `CRDNAMEA OF CCRDUPAI`, `CRDSTCDA OF CCRDUPAI`, `EXPMONA OF CCRDUPAI`, `EXPYEARA OF CCRDUPAI`
- **Unit of work:** `1` commit / `0` rollback points; handlers `ABEND->ABEND-ROUTINE`, `ABEND->CANCEL`; `3/6` RESP results tested

### `server/engine/src/test/resources/CM101M.CBL` (COBOL)
- **Datasets:** `XXXXX055(OUTPUT)`
- **Record layouts (174 items):** `LOG-LINE (22)`, `TEST-RESULTS (19)`, `LOG-HDR-4 (15)`, `COLUMNS-LINE-2 (13)`, `LOG-HDR-3 (9)`, `COLUMNS-LINE-1 (8)`, `CCVS-E-2 (7)`, `XXINFO (7)`, `LOG-HDR-2 (6)`, `CCVS-E-3 (6)`, `CCVS-H-2 (5)`, `CCVS-E-1 (5)` … (+27 more)
- **Data moves:** 212 (ACCEPT 9, ADD 6, COMPUTE 13, MOVE 184); most-fed items `PRINT-REC`, `COMPUTED-STATUS`, `MAIN-QUEUE`, `LAG-TIME`, `DUMMY-RECORD`, `COMP-TIME`

### `tests/test_files/aws-mainframe-modernization-carddemo/positive/COCRDLIC.cbl` (COBOL)
- **Calls:** `XCTL LIT-MENUPGM`, `XCTL CCARD-NEXT-PROG`, `RETURN TRANSID LIT-THISTRANID`
- **COMMAREA passed:** `XCTL COMEN01C ← CARDDEMO-COMMAREA`, `XCTL CCARD-NEXT-PROG ← CARDDEMO-COMMAREA`, `RETURN TRANSID CCLI ← WS-COMMAREA LENGTH(LENGTH OF WS-COMMAREA)`
- **Record layouts (129 items):** `WS-MISC-STORAGE (79)`, `WS-THIS-PROGCOMMAREA (27)`, `WS-CONSTANTS (20)`, `DFHCOMMAREA (2)`, `WS-COMMAREA (1)`
- **CICS operations:** `MAP CCRDLIA (read/write)`, `FILE CARDDAT (browse/read)`
- **Data moves:** 237 (ADD 3, COMPUTE 1, INITIALIZE 8, MOVE 222, SUBTRACT 3); most-fed items `CDEMO-LAST-MAP`, `CDEMO-FROM-PROGRAM`, `CDEMO-LAST-MAPSET`, `WS-EDIT-SELECT`, `CDEMO-FROM-TRANID`, `CCARD-NEXT-MAP`
- **Unit of work:** `0` commit / `0` rollback points; handlers none; `4/8` RESP results tested

### `tests/test_files/cicsGenApp/positive/lgipdb01.cbl` (COBOL)
- **Calls:** `LINK LGSTSQ`
- **COMMAREA passed:** `LINK LGSTSQ ← ERROR-MSG LENGTH(LENGTH OF ERROR-MSG)`, `LINK LGSTSQ ← CA-ERROR-MSG LENGTH(LENGTH OF CA-ERROR-MSG)`
- **Record layouts (82 items):** `DB2-OUT-INTEGERS (23)`, `ERROR-MSG (13)`, `WS-HEADER (8)`, `TSAREA (7)`, `DB2-IN-INTEGERS (4)`, `CA-ERROR-MSG (3)`, `WS-COMMAREA-LENGTHS (3)`, `ABS-TIME (1)`, `TIME1 (1)`, `DATE1 (1)`, `MINUS-ONE (1)`, `END-POLICY-POS (1)` … (+16 more)
- **DB2 table access:** `POLICY (read)`, `COMMERCIAL (read)`, `CLAIM (read)`, `ENDOWMENT (read)`, `HOUSE (read)`, `MOTOR (read)`
- **CICS operations:** `CONTAINER ICOM-Data (read/write)`, `CONTAINER ICOM-Count (write)`
- **Data moves:** 178 (ADD 15, INITIALIZE 13, MOVE 148, MULTIPLY 2); most-fed items `WS-REQUIRED-CA-LEN`, `CA-POLICY-COMMON`, `CA-CUSTOMER-NUM`, `CA-COMMERCIAL`, `CA-POLICY-NUM`, `DB2-B-CRIMEPERIL`
- **Unit of work:** `0` commit / `0` rollback points; handlers none; `1/1` RESP results tested

### `tests/test_files/cicsGenApp/copybooks/ssmap.bms` (BMS)
- **Screen maps:** `SSMAPC1 (12 named / 41 fields)`, `SSMAPP1 (15 named / 52 fields)`, `SSMAPP2 (13 named / 45 fields)`, `SSMAPP3 (12 named / 42 fields)`, `SSMAPP4 (22 named / 66 fields)`, `SSMAPP5 (10 named / 33 fields)`

### `tests/test_files/aws-mainframe-modernization-carddemo/positive/COTRN02C.cbl` (COBOL)
- **Calls:** `RETURN TRANSID WS-TRANID`, `CALL CSUTLDTC`, `XCTL CDEMO-TO-PROGRAM`
- **COMMAREA passed:** `RETURN TRANSID CT02 ← CARDDEMO-COMMAREA`, `XCTL CDEMO-TO-PROGRAM ← CARDDEMO-COMMAREA`
- **Record layouts (43 items):** `WS-VARIABLES (24)`, `CSUTLDTC-PARM (17)`, `DFHCOMMAREA (2)`
- **CICS operations:** `MAP COTRN2A (read/write)`, `FILE CXACAIX (read)`, `FILE CCXREF (read)`, `FILE TRANSACT (browse/read/write)`
- **Data moves:** 210 (ADD 1, COMPUTE 4, INITIALIZE 1, MOVE 200, STRING 4); most-fed items `CARDNINI OF COTRN2AI`, `ACTIDINI OF COTRN2AI`, `CSUTLDTC-DATE`, `CSUTLDTC-DATE-FORMAT`, `TRNAMTI OF COTRN2AI`, `WS-MESSAGE`
- **Unit of work:** `0` commit / `0` rollback points; handlers none; `5/6` RESP results tested

### `tests/test_files/aws-mainframe-modernization-carddemo/copybooks/COTRN01.CPY` (COBOL)
- **Record layouts (256 items):** `COTRN1AI (128)`, `COTRN1AO (128)`

### `tests/test_files/aws-mainframe-modernization-carddemo/copybooks/COTRN02.CPY` (COBOL)
- **Record layouts (256 items):** `COTRN2AI (128)`, `COTRN2AO (128)`

### `tests/test_files/aws-mainframe-modernization-carddemo/positive/CBTRN02C.cbl` (COBOL)
- **Calls:** `CALL CEE3ABD`
- **Datasets:** `DALYTRAN(INPUT)`, `TRANFILE(OUTPUT)`, `XREFFILE(INPUT)`, `DALYREJS(OUTPUT)`, `ACCTFILE(I-O)`, `TCATBALF(I-O)`
- **Record layouts (92 items):** `FILLER (15)`, `COBOL-TS (9)`, `FD-TRAN-CAT-BAL-RECORD⟵TCATBAL-FILE (6)`, `WS-COUNTERS (4)`, `FD-TRAN-RECORD⟵DALYTRAN-FILE (3)`, `FD-TRANFILE-REC⟵TRANSACT-FILE (3)`, `FD-XREFFILE-REC⟵XREF-FILE (3)`, `FD-REJS-RECORD⟵DALYREJS-FILE (3)`, `FD-ACCTFILE-REC⟵ACCOUNT-FILE (3)`, `DALYTRAN-STATUS (3)`, `TRANFILE-STATUS (3)`, `XREFFILE-STATUS (3)` … (+15 more)
- **Keyed files:** `TRANSACT-FILE INDEXED/RANDOM key FD-TRANS-ID`, `XREF-FILE INDEXED/RANDOM key FD-XREF-CARD-NUM`, `ACCOUNT-FILE INDEXED/RANDOM key FD-ACCT-ID`, `TCATBAL-FILE INDEXED/RANDOM key FD-TRAN-CAT-KEY`
- **Data moves:** 151 (ADD 7, COMPUTE 3, INITIALIZE 1, MOVE 131, READ 4, REWRITE 2, WRITE 3); most-fed items `IO-STATUS`, `WS-TEMP-BAL`, `FD-TRAN-CAT-BAL-RECORD`, `IO-STATUS-04`, `TRAN-CAT-BAL`, `ACCT-CURR-BAL`

### `tests/test_files/aws-mainframe-modernization-carddemo/positive/COACTVWC.cbl` (COBOL)
- **Calls:** `XCTL CDEMO-TO-PROGRAM`, `RETURN TRANSID LIT-THISTRANID`
- **COMMAREA passed:** `XCTL CDEMO-TO-PROGRAM ← CARDDEMO-COMMAREA`, `RETURN TRANSID CAVW ← WS-COMMAREA LENGTH(LENGTH OF WS-COMMAREA)`
- **Record layouts (96 items):** `WS-MISC-STORAGE (59)`, `WS-LITERALS (30)`, `WS-THIS-PROGCOMMAREA (4)`, `DFHCOMMAREA (2)`, `WS-COMMAREA (1)`
- **CICS operations:** `MAP CACTVWA (read/write)`, `FILE CXACAIX (read)`, `FILE ACCTDAT (read)`, `FILE CUSTDAT (read)`
- **Data moves:** 144 (INITIALIZE 5, MOVE 113, STRING 26); most-fed items `WS-RETURN-MSG`, `ERROR-RESP`, `ERROR-RESP2`, `ACCTSIDC OF CACTVWAO`, `ACSTSSNO OF CACTVWAO`, `CCARD-ERROR-MSG`
- **Unit of work:** `0` commit / `0` rollback points; handlers `ABEND->ABEND-ROUTINE`, `ABEND->CANCEL`; `3/6` RESP results tested

### `tests/test_files/aws-mainframe-modernization-carddemo/positive/CORPT00C.cbl` (COBOL)
- **Calls:** `RETURN TRANSID WS-TRANID`, `CALL CSUTLDTC`, `XCTL CDEMO-TO-PROGRAM`
- **COMMAREA passed:** `RETURN TRANSID CR00 ← CARDDEMO-COMMAREA`, `XCTL CDEMO-TO-PROGRAM ← CARDDEMO-COMMAREA`
- **Record layouts (81 items):** `WS-VARIABLES (40)`, `JOB-DATA (31)`, `CSUTLDTC-PARM (8)`, `DFHCOMMAREA (2)`
- **CICS operations:** `QUEUE JOBS (write)`, `MAP CORPT0A (read/write)`
- **Job submission:** `JOB TRNRPT00`, `EXEC PROC=TRANREPT`
- **Data moves:** 162 (ADD 2, COMPUTE 7, INITIALIZE 11, MOVE 134, STRING 8); most-fed items `WS-MESSAGE`, `WS-NUM-99`, `PARM-END-DATE-1`, `PARM-END-DATE-2`, `PARM-START-DATE-1`, `PARM-START-DATE-2`
- **Unit of work:** `0` commit / `0` rollback points; handlers none; `1/2` RESP results tested

### `tests/test_files/aws-mainframe-modernization-carddemo/copybooks/COADM01.CPY` (COBOL)
- **Record layouts (244 items):** `COADM1AI (122)`, `COADM1AO (122)`

*(+236 more files with mainframe facts; full detail in `record_data`/`call_site_data`/`dataset_data`.)*

- **Mainframe skeleton completeness:** 70% (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: JCL and PROC libraries (217 gaps); BMS map sources (37 gaps); CSD extract (DFHCSDUP LIST / CICSPlex SM), or the web / API layer that LINKs it (13 gaps).

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 397 literal sites + 11 sites through wrappers = 408

- `throwInvalidParameters` (function, panics_and_aborts, primitive): 6 call sites in 1 files -- `server/common/src/main/java/org/eclipse/lsp/cobol/common/mapping/TextMapReplacer.java`
- `analyzeAllOpenedDocuments` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `server/engine/src/main/java/org/eclipse/lsp/cobol/lsp/handlers/workspace/DidChangeWatchedFilesHandler.java`
- `checkIntegerLiteral` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `server/engine/src/main/java/org/eclipse/lsp/cobol/core/preprocessor/cbl/CblParser.java`
- `exit` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `server/engine/src/main/java/org/eclipse/lsp/cobol/lsp/handlers/server/ExitHandler.java`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 38656 call pairs -- scoped 31.7%, unique 1.2%, ambiguous 20.8%, external 46.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| java | 33825 | 29.4% | 1.3% | 23.0% | 46.3% |
| typescript | 3608 | 32.5% | 0.0% | 6.8% | 60.7% |
| cobol | 1190 | 97.3% | 0.7% | 0.3% | 1.8% |
| javascript | 27 | 3.7% | 0.0% | 11.1% | 85.2% |
| shell | 6 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1923 source files by call graph, 0 headers by include count, 622 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `server/common/src/main/java/org/eclipse/lsp/cobol/common/model/tree/variable/VariableDefinitionNode.java` | 137 | 241 | 433 |
| `server/engine/src/main/java/org/eclipse/lsp/cobol/implicitDialects/cics/utility/CICSOptionsCheckBaseUtility.java` | 105 (+2 possible) | 514 | 214 |
| `server/engine/src/main/java/org/eclipse/lsp/cobol/core/engine/CobolLanguageEngine.java` | 95 (+2 possible) | 156 | 270 |
| `server/common/src/main/java/org/eclipse/lsp/cobol/common/model/tree/Node.java` | 88 (+53 possible) | 111 | 181 |
| `server/common/src/main/java/org/eclipse/lsp/cobol/common/model/Locality.java` | 67 | 120 | 154 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| com.google.common | 883 | 1515 | 0 |
| org.junit | 820 | 1310 | 0 |
| org.eclipse.lsp4j | 622 | 1642 | 0 |
| org.antlr | 203 | 393 | 0 |
| lombok.Getter | 128 | 128 | 0 |
| lombok.extern | 123 | 123 | 0 |
| com.google.inject | 99 | 191 | 0 |
| lombok.ToString | 89 | 89 | 0 |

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
