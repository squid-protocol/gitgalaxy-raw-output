# ARCHITECTURAL_BRIEF: abap-cleaner
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/SAP/abap-cleaner` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 560 analyzed artifact(s), 118235 LOC.
- **Load-bearing artifact:** `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulebase/RuleID.java` -- 168 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/eclipse/AbapCleanerHandlerBase.java` -- pulls in 47 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Token.java` at magnitude 4002.28 (structural weight, not risk).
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
| Total Artifacts | 731 |
| Analyzed Artifacts (Scanned) | 560 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 171 |
| Total LOC | 118235 |
| Volatility Index | 0.005 |
| % Scanned of codebase = | 76.6% |
| Dominant Lang | JAVA |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3925 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2003 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 19.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.2412 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 57 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVA | 535 | 117993 | 95.5% |
| PLAINTEXT | 10 | 0 | 1.8% |
| YAML | 5 | 172 | 0.9% |
| XML | 5 | 0 | 0.9% |
| MARKDOWN | 2 | 0 | 0.4% |
| HTML | 2 | 53 | 0.4% |
| JSON | 1 | 17 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 560 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 25%, Parameter Forwarders Files 18%, Large Core Modules 14%, State Mutators Files 10%, Encapsulated Accessors Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 548 | 97.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 12 | 2.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 171*

**Composition by Extension & Reason:**
- `.md`: 106x Excluded (ignored directory: docs)
- `.png`: 32x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 14x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: docs)
- `.txt`: 1x Excluded (ignored directory: LICENSES), 1x Excluded (Monolithic Amalgamation: 204015 LOC exceeds the 150000 LOC backstop), 1x Excluded (Lexical Monotony: High structural repetition detected in 145392 LOC)
- `.prefs`: 5x Excluded (ignored directory: .settings)
- `.mf`: 3x Excluded (Unsupported Extension: '.MF')
- `.xml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.product`: 1x Excluded (Unsupported Extension: '.product')
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 25.4 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 93.2 | 44.1 | 51.2 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 30.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 18.3 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 19.1 | 7.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 79.1 | 0.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 36.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 1.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 5.1 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 2.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 91.5 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 538 | 253 | 2 | `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/FrmProfiles.java` |
| cleanup | 177 | 48 | 0 | `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/FrmMain.java` |
| guards | 6789 | 455 | 29 | `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Command.java` |
| danger | 4719 | 351 | 18 | `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Command.java` |
| concurrency | 5 | 4 | 0 | `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/eclipse/AbapCleanerHandlerBase.java` |
| connectivity | 4878 | 470 | 17 | `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Command.java` |
| io | 23 | 9 | 0 | `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulehelpers/CamelCaseNames.java` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 201 | 112 | 1 | `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/alignment/AlignDeclarationsRule.java` |
| serialization | 0 | 0 | 0 | - |
| regex | 77 | 26 | 0 | `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/base/StringUtilTest.java` |
| events | 147 | 12 | 0 | `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/FrmMain.java` |
| tests | 6896 | 142 | 25 | `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/parser/TokenTest.java` |
| docs | 538 | 148 | 2 | `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Token.java` |
| debt | 84 | 35 | 0 | `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/FrmMain.java` |
| mutation | 28082 | 464 | 124 | `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/rules/alignment/AlignParametersTest.java` |
| dead_code | 4385 | 359 | 20 | `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/rules/alignment/AlignParametersTest.java` |
| credential | 0 | 0 | 0 | - |
| threat | 3 | 2 | 0 | `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/base/PersistencyBase.java` |
| ml_ai | 150 | 54 | 0 | `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/CodeDisplay.java` |
| ui | 2 | 2 | 0 | `_site/index.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulehelpers/CamelCaseNames.java` (Hits: 6)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/base/FileSystem.java` (Hits: 5)
- `_site/updatesite/index.html` (Hits: 4)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **RuleID.java** (`com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulebase/RuleID.java`) — 168 inbound connections
2. **Command.java** (`com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Command.java`) — 156 inbound connections
3. **Token.java** (`com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Token.java`) — 150 inbound connections
4. **Rule.java** (`com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulebase/Rule.java`) — 130 inbound connections
5. **Code.java** (`com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Code.java`) — 115 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **AbapCleanerHandlerBase.java** (`com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/eclipse/AbapCleanerHandlerBase.java`) — 47 outbound dependencies
2. **FrmMain.java** (`com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/FrmMain.java`) — 43 outbound dependencies
3. **FrmProfiles.java** (`com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/FrmProfiles.java`) — 41 outbound dependencies
4. **RuleTestBase.java** (`test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/rulebase/RuleTestBase.java`) — 40 outbound dependencies
5. **CodeDisplay.java** (`com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/CodeDisplay.java`) — 38 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `identifyComment` **(Many-Argument Workhorses)** (@ `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulehelpers/CommentIdentifier.java`) -> Impact: **474.1** | LOC: 328
- `determineMemoryAccessType` **(Compute Cores)** (@ `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Token.java`) -> Impact: **385.6** | LOC: 553
- `buildAlignTable` **(Many-Argument Workhorses)** (@ `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/alignment/AlignParametersRule.java`) -> Impact: **236.7** | LOC: 177
- `obfuscateIdentifier` **(Many-Argument Workhorses)** (@ `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/AbapObfuscator.java`) -> Impact: **209.6** | LOC: 151
- `alignParams` **(Many-Argument Workhorses)** (@ `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/alignment/AlignParametersRule.java`) -> Impact: **201.3** | LOC: 180
- `align` **(Many-Argument Workhorses)** (@ `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulehelpers/TreeAlign.java`) -> Impact: **200.0** | LOC: 153
- `canAddToDdl` **(Compute Cores)** (@ `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Command.java`) -> Impact: **196.9** | LOC: 163
- `refine` **(Compute Cores)** (@ `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/TokenTypeRefiner.java`) -> Impact: **182.7** | LOC: 260
- `create` **(Many-Argument Workhorses)** (@ `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/programbase/CommandLineArgs.java`) -> Impact: **181.9** | LOC: 208
- `align` **(Many-Argument Workhorses)** (@ `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulehelpers/AlignTable.java`) -> Impact: **176.0** | LOC: 188
  * *Intent:* /** * aligns all cells of the table * * (only possible if no Term contains line-end comments) */

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser` | 32 | 12027.98 | 43.5% | 17.62% |
| `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulehelpers` | 56 | 9702.96 | 39.16% | 16.64% |
| `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui` | 31 | 6617.88 | 39.21% | 60.34% |
| `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/alignment` | 45 | 6168.48 | 36.9% | 74.72% |
| `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/base` | 22 | 3544.44 | 22.32% | 18.94% |
| `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/declarations` | 26 | 3055.82 | 30.5% | 86.79% |
| `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulebase` | 28 | 2680.56 | 26.4% | 15.9% |
| `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/syntax` | 22 | 2304.86 | 42.33% | 82.61% |
| `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/commands` | 25 | 2209.34 | 26.1% | 88.58% |
| `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/comparer` | 14 | 2115.24 | 38.54% | 21.44% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/base/IFileSystem.java` -> **100.0%** Exposure
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/AbapKeywordFreqBatchJob.java` -> **99.9999%** Exposure
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/commands/AssertEqualsSubrcRule.java` -> **99.9999%** Exposure
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/commands/AssertEqualsBooleanRule.java` -> **99.9998%** Exposure
- `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/DummySearchControls.java` -> **99.999%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/CodeDisplayColors.java` -> **100.0%** Exposure
- `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/ConfigIntBox.java` -> **100.0%** Exposure
- `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/FrmImportTestCode.java` -> **100.0%** Exposure
- `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/FrmInputBox.java` -> **100.0%** Exposure
- `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/FrmProfileDirs.java` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/rules/alignment/AlignParametersTest.java` -> **160** Orphaned Functions | **0** Duplicates
- `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/parser/TokenTest.java` -> **148** Orphaned Functions | **0** Duplicates
- `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/parser/CommandTest.java` -> **117** Orphaned Functions | **0** Duplicates
- `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/rules/declarations/UnusedVariablesTest.java` -> **113** Orphaned Functions | **0** Duplicates
- `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/rules/alignment/AlignDeclarationsTest.java` -> **85** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3098` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Token.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 15.596)
- **Top Global Matches:** file_cluster_4: 15.596, file_cluster_7: 16.124, file_cluster_14: 16.288
- **Magnitude:** 4002.28 | **LOC:** 3950 | **CtrlFlow:** 62.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **150** in-repo importer(s); it depends on **8**; blast radius 26.947; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.7%), Guard Balance (formerly Safety Score) (85.3%)
- **Documentation Coverage:** 76.8053% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `determineMemoryAccessType` **(Compute Cores)** (Impact: 385.6)
  * `getStrucInfo` **(Compute Cores)** (Impact: 149.2)
    * *Intent:* /** returns a StrucInfo instance if the Token as a whole is the name of a structure or one of its co...
  * `getLastTokenOfSequence` **(Many-Argument Workhorses)** (Impact: 145.7)
  * `toTextBits` **(Compute Cores)** (Impact: 104.0)
  * `setWhitespaceInclAttachedComments` **(Many-Argument Workhorses)** (Impact: 99.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 345 instances
* *State Mutation (weighted view):* 1065
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1007`, Structural Keywords (return/def/void/export) `structural_boundaries: 662`, Calls & Signatures With Arguments `args: 240`, Function Declarations `func_start: 240`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 441`, State Mutation `state_mutation: 375`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 222`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 50`, Immutability (const/readonly/final) `immutability_locks: 172`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 26.947
  * `Betweenness (structural):` 0.030556 | `Closeness (structural):` 0.347571
  * `Imports (Out-Degree: 14):` com.sap.adt.abapcleaner.base.*, com.sap.adt.abapcleaner.comparer.*, com.sap.adt.abapcleaner.programbase.*, com.sap.adt.abapcleaner.rulebase.Rule, com.sap.adt.abapcleaner.rulebase.RuleID, com.sap.adt.abapcleaner.rulehelpers.LogicalExpression, java.security.InvalidParameterException, java.util.*
  * `Imported By (In-Degree: 150):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Command.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 12.202)
- **Top Global Matches:** file_cluster_7: 12.202, file_cluster_14: 12.483, file_cluster_5: 12.672
- **Magnitude:** 3689.22 | **LOC:** 4192 | **CtrlFlow:** 42.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **156** in-repo importer(s); it depends on **5**; blast radius 24.515; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (96.0%), Complexity Load (formerly Cognitive Load) (88.8%), Guard Balance (formerly Safety Score) (84.3%)
- **Documentation Coverage:** 81.3008% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `canAddToDdl` **(Compute Cores)** (Impact: 196.9)
  * `distinguishOperators` **(Many-Argument Workhorses)** (Impact: 157.0)
  * `finishBuild` **(Many-Argument Workhorses)** (Impact: 129.4)
  * `changesSySubrc` **(I/O & Config Routines)** (Impact: 113.8)
    * *Intent:* /** Returns true if the Command changes sy-subrc */
  * `handleChainElement` **(Many-Argument Workhorses)** (Impact: 109.8)
    * *Intent:* /** * Handles the specified chain element (or, if the Command is not a chain, the entire Command) wi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 353 instances
* *State Mutation (weighted view):* 1104
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 832`, Structural Keywords (return/def/void/export) `structural_boundaries: 650`, Calls & Signatures With Arguments `args: 267`, Function Declarations `func_start: 267`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 453`, State Mutation `state_mutation: 398`, Commented-Out Code `dead_code: 8`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 231`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 48`, Immutability (const/readonly/final) `immutability_locks: 203`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 24.515
  * `Betweenness (structural):` 0.00957 | `Closeness (structural):` 0.362003
  * `Imports (Out-Degree: 13):` com.sap.adt.abapcleaner.base.*, com.sap.adt.abapcleaner.base.ABAP.SyField, com.sap.adt.abapcleaner.programbase.*, com.sap.adt.abapcleaner.rulebase.RuleID, java.util.*
  * `Imported By (In-Degree: 156):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/FrmMain.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.566)
- **Top Global Matches:** file_cluster_12: 8.566, file_cluster_5: 9.335, file_cluster_7: 9.493
- **Magnitude:** 2116.66 | **LOC:** 2986 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **43**; blast radius 1.506; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.5%)
- **Documentation Coverage:** 97.0909% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createContents` **(I/O & Config Routines)** (Impact: 92.0)
    * *Intent:* /** * Create contents of the window. */
  * `keyPressedInCodeDisplay` **(Compute Cores)** (Impact: 70.5)
  * `open` **(Many-Argument Workhorses)** (Impact: 59.0)
    * *Intent:* /** */
  * `refreshCode` **(Many-Argument Workhorses)** (Impact: 49.0)
  * `writeCleanUpResult` **(Many-Argument Workhorses)** (Impact: 46.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 177 instances
* *State Mutation (weighted view):* 826
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 333`, Structural Keywords (return/def/void/export) `structural_boundaries: 594`, Calls & Signatures With Arguments `args: 167`, Function Declarations `func_start: 167`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 157`, State Mutation `state_mutation: 472`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 6`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* Public / Exported Surface `api: 115`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 32`, Resource Cleanup (close/free/dispose) `cleanup: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.506
  * `Betweenness (structural):` 0.003434 | `Closeness (structural):` 0.009411
  * `Imports (Out-Degree: 46):` com.sap.adt.abapcleaner.base.*, com.sap.adt.abapcleaner.comparer.*, com.sap.adt.abapcleaner.comparer.ChangeTypes, com.sap.adt.abapcleaner.parser.*, com.sap.adt.abapcleaner.programbase.*, com.sap.adt.abapcleaner.rulebase.*, com.sap.adt.abapcleaner.rulehelpers.*, java.io.IOException...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/FrmProfiles.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.291)
- **Top Global Matches:** file_cluster_4: 11.291, file_cluster_5: 12.776, file_cluster_12: 12.86
- **Magnitude:** 1623.06 | **LOC:** 1972 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **41**; blast radius 1.384; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.3%)
- **Documentation Coverage:** 92.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createContents` **(I/O & Config Routines)** (Impact: 75.0)
    * *Intent:* /** * Create contents of the window. */
  * `getRuleBackground` **(Stateful Encapsulated Methods)** (Impact: 39.5)
  * `setProfile` **(Compute Cores)** (Impact: 37.2)
  * `importProfiles` **(I/O & Config Routines)** (Impact: 36.2)
  * `generateUnitTestClass` **(Many-Argument Workhorses)** (Impact: 36.1)
    * *Intent:* /** builds the Java code for a Unit Test from the currently selected code */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 197 instances
* *State Mutation (weighted view):* 836
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 276`, Structural Keywords (return/def/void/export) `structural_boundaries: 359`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 134`, State Mutation `state_mutation: 442`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 28`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.384
  * `Betweenness (structural):` 0.002409 | `Closeness (structural):` 0.010823
  * `Imports (Out-Degree: 35):` com.sap.adt.abapcleaner.base.*, com.sap.adt.abapcleaner.comparer.*, com.sap.adt.abapcleaner.parser.Code, com.sap.adt.abapcleaner.parser.Obfuscator, com.sap.adt.abapcleaner.programbase.*, com.sap.adt.abapcleaner.rulebase.*, java.io.IOException, java.util.*...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulehelpers/CommentIdentifier.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 12.535)
- **Top Global Matches:** file_cluster_6: 12.535, file_cluster_4: 14.748, file_cluster_5: 18.186
- **Magnitude:** 1470.04 | **LOC:** 1252 | **CtrlFlow:** 46.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **8**; blast radius 1.078; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (17.4%)
- **Documentation Coverage:** 94.7368% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `identifyComment` **(Many-Argument Workhorses)** (Impact: 474.1)
  * `preprocessLine` **(Many-Argument Workhorses)** (Impact: 175.4)
  * `getWordFrequencies` **(Many-Argument Workhorses)** (Impact: 91.1)
  * `filterForMode` **(Many-Argument Workhorses)** (Impact: 62.9)
    * *Intent:* // -------------------------------------------------------------------------------------------------...
  * `addCommentSamples` **(Many-Argument Workhorses)** (Impact: 41.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 111 instances
* *State Mutation (weighted view):* 362
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 309`, Structural Keywords (return/def/void/export) `structural_boundaries: 166`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 102`, State Mutation `state_mutation: 140`, Commented-Out Code `dead_code: 7`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 21`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 36`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.078
  * `Betweenness (structural):` 0.00278 | `Closeness (structural):` 0.166194
  * `Imports (Out-Degree: 10):` com.sap.adt.abapcleaner.base.*, com.sap.adt.abapcleaner.programbase.Program, java.io.BufferedReader, java.io.IOException, java.io.InputStream, java.io.InputStreamReader, java.nio.charset.StandardCharsets, java.util.*
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/alignment/AlignParametersRule.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 11.61)
- **Top Global Matches:** file_cluster_6: 11.61, file_cluster_4: 13.939, file_cluster_5: 17.595
- **Magnitude:** 1221.44 | **LOC:** 1070 | **CtrlFlow:** 41.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 0.816; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buildAlignTable` **(Many-Argument Workhorses)** (Impact: 236.7)
  * `alignParams` **(Many-Argument Workhorses)** (Impact: 201.3)
  * `determineTableStart` **(Many-Argument Workhorses)** (Impact: 88.9)
  * `executeOn` **(Many-Argument Workhorses)** (Impact: 88.8)
  * `determineMinimumIndent` **(Stateful Encapsulated Methods)** (Impact: 29.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 112 instances
* *State Mutation (weighted view):* 341
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 208`, Structural Keywords (return/def/void/export) `structural_boundaries: 126`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 67`, State Mutation `state_mutation: 117`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 21`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.816
  * `Betweenness (structural):` 0.000188 | `Closeness (structural):` 0.007454
  * `Imports (Out-Degree: 17):` com.sap.adt.abapcleaner.base.ABAP, com.sap.adt.abapcleaner.base.StringUtil, com.sap.adt.abapcleaner.parser.*, com.sap.adt.abapcleaner.programbase.*, com.sap.adt.abapcleaner.rulebase.*, com.sap.adt.abapcleaner.rulehelpers.*, java.time.LocalDate, java.util.*
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/CodeDisplay.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.323)
- **Top Global Matches:** file_cluster_12: 9.323, file_cluster_7: 10.603, file_cluster_4: 10.614
- **Magnitude:** 1082.36 | **LOC:** 1455 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **38**; blast radius 0.725; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Debt Markers (formerly Tech Debt) (99.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.6%)
- **Documentation Coverage:** 94.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processKeyPressedEvent` **(Compute Cores)** (Impact: 148.4)
  * `paintCode` **(Many-Argument Workhorses)** (Impact: 124.4)
  * `getLineBackground` **(Stateful Encapsulated Methods)** (Impact: 60.3)
  * `generateUnitTest` **(Many-Argument Workhorses)** (Impact: 55.7)
    * *Intent:* /** builds the Java code for a Unit Test from the currently selected code */
  * `getTextForeground` **(Stateful Encapsulated Methods)** (Impact: 28.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 67 instances
* *State Mutation (weighted view):* 267
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 259`, Structural Keywords (return/def/void/export) `structural_boundaries: 275`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 97`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 69`, State Mutation `state_mutation: 133`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 9`, Unreferenced Definitions `unreferenced_by_name: 36`
* *Architecture:* Public / Exported Surface `api: 69`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 66`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.725
  * `Betweenness (structural):` 0.000459 | `Closeness (structural):` 0.009411
  * `Imports (Out-Degree: 23):` com.sap.adt.abapcleaner.base.*, com.sap.adt.abapcleaner.comparer.*, com.sap.adt.abapcleaner.parser.*, com.sap.adt.abapcleaner.programbase.CompareException, com.sap.adt.abapcleaner.programbase.IntegrityBrokenException, com.sap.adt.abapcleaner.programbase.ParseException, com.sap.adt.abapcleaner.programbase.Program, com.sap.adt.abapcleaner.programbase.Task...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/base/ABAP.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.495)
- **Top Global Matches:** file_cluster_6: 9.495, file_cluster_4: 9.64, file_cluster_12: 15.172
- **Magnitude:** 1036.86 | **LOC:** 1158 | **CtrlFlow:** 42.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **90** in-repo importer(s); it depends on **5**; blast radius 14.82; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (60.5%), Mutation Surface (formerly State Flux) (54.2%), Complexity Load (formerly Cognitive Load) (31.0%)
- **Documentation Coverage:** 85.4167% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `isCharAllowedForTypeNames` **(Compute Cores)** (Impact: 98.6)
  * `isCharAllowedForVariableNames` **(Many-Argument Workhorses)** (Impact: 95.3)
  * `isComparisonOperator` **(Compute Cores)** (Impact: 61.6)
  * `negateComparisonOperator` **(Compute Cores)** (Impact: 53.3)
  * `mayBeVariableName` **(Many-Argument Workhorses)** (Impact: 43.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 252`, Structural Keywords (return/def/void/export) `structural_boundaries: 210`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 44`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 162`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 32`, Immutability (const/readonly/final) `immutability_locks: 125`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.82
  * `Betweenness (structural):` 0.001217 | `Closeness (structural):` 0.333677
  * `Imports (Out-Degree: 3):` java.io.BufferedReader, java.io.IOException, java.io.InputStream, java.io.InputStreamReader, java.util.*
  * `Imported By (In-Degree: 90):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/base/StringUtil.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.937)
- **Top Global Matches:** file_cluster_7: 8.937, file_cluster_5: 9.556, file_cluster_12: 9.746
- **Magnitude:** 916.2 | **LOC:** 831 | **CtrlFlow:** 38.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **105** in-repo importer(s); it depends on **2**; blast radius 85.546; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (65.3%)
- **Documentation Coverage:** 80.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `split` **(Many-Argument Workhorses)** (Impact: 44.7)
    * *Intent:* /** * returns null only if text == null, otherwise a String array that may have .length == 0 if empt...
  * `containsAt` **(Many-Argument Workhorses)** (Impact: 36.1)
  * `findWholeWord` **(Many-Argument Workhorses)** (Impact: 35.2)
  * `split` **(Many-Argument Workhorses)** (Impact: 35.1)
    * *Intent:* /** * returns null only if text == null, otherwise a String array that may have .length == 0 if empt...
  * `split` **(Many-Argument Workhorses)** (Impact: 35.1)
    * *Intent:* /** * returns null only if text == null, otherwise a String array that may have .length == 0 if empt...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 67 instances
* *State Mutation (weighted view):* 201
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 203`, Structural Keywords (return/def/void/export) `structural_boundaries: 175`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 73`, State Mutation `state_mutation: 67`
* *Architecture:* Public / Exported Surface `api: 60`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 11`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 85.546
  * `Betweenness (structural):` 0.00033 | `Closeness (structural):` 0.38612
  * `Imports (Out-Degree: 1):` java.util.ArrayList, java.util.List
  * `Imported By (In-Degree: 105):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulebase/RuleForDeclarations.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 12.283)
- **Top Global Matches:** file_cluster_8: 12.283, file_cluster_6: 17.839, file_cluster_3: 25.265
- **Magnitude:** 905.44 | **LOC:** 856 | **CtrlFlow:** 43.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **5**; blast radius 1.042; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.7%), Guard Balance (formerly Safety Score) (84.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 87.0968% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `executeOn` **(Many-Argument Workhorses)** (Impact: 102.3)
  * `executeOnOtherCommand` **(Many-Argument Workhorses)** (Impact: 91.8)
  * `addMethodDefinitions` **(Many-Argument Workhorses)** (Impact: 64.3)
  * `isNeededPragmaOrPseudoCommentFound` **(Compute Cores)** (Impact: 60.2)
  * `executeOnDeclarationCommand` **(Many-Argument Workhorses)** (Impact: 51.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 101 instances
* *State Mutation (weighted view):* 316
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 181`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 66`, State Mutation `state_mutation: 114`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.042
  * `Betweenness (structural):` 0.003065 | `Closeness (structural):` 0.151952
  * `Imports (Out-Degree: 15):` com.sap.adt.abapcleaner.base.*, com.sap.adt.abapcleaner.parser.*, com.sap.adt.abapcleaner.programbase.*, com.sap.adt.abapcleaner.rulehelpers.*, java.util.HashMap
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulehelpers/LogicalExpression.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.721)
- **Top Global Matches:** file_cluster_6: 9.721, file_cluster_4: 13.958, file_cluster_8: 16.142
- **Magnitude:** 896.14 | **LOC:** 805 | **CtrlFlow:** 45.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **4**; blast radius 2.971; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.5%), Guard Balance (formerly Safety Score) (80.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (38.0%)
- **Documentation Coverage:** 83.7209% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `removeFirstNeedlessParentheses` **(Many-Argument Workhorses)** (Impact: 102.2)
  * `negate` **(Many-Argument Workhorses)** (Impact: 94.1)
  * `LogicalExpression` **(Many-Argument Workhorses)** (Impact: 91.3)
  * `calculateComplexity` **(Compute Cores)** (Impact: 63.8)
    * *Intent:* /** * Calculates the {@link #currentComplexity} of this LogicalExpression and all its inner expressi...
  * `toTreeAlign` **(Compute Cores)** (Impact: 32.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 107 instances
* *State Mutation (weighted view):* 335
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 203`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 121`, Commented-Out Code `dead_code: 9`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 23`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.971
  * `Betweenness (structural):` 0.002496 | `Closeness (structural):` 0.227433
  * `Imports (Out-Degree: 6):` com.sap.adt.abapcleaner.base.*, com.sap.adt.abapcleaner.parser.*, com.sap.adt.abapcleaner.programbase.*, java.util.*
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/alignment/AlignDeclarationsRule.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.836)
- **Top Global Matches:** file_cluster_4: 9.836, file_cluster_6: 10.811, file_cluster_5: 13.556
- **Magnitude:** 856.34 | **LOC:** 970 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.852; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.1%)
- **Documentation Coverage:** 92.4242% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readDeclarationLine` **(Many-Argument Workhorses)** (Impact: 57.6)
  * `alignGenericTypeComponents` **(Many-Argument Workhorses)** (Impact: 53.3)
    * *Intent:* /** aligns the components of TYPE ANY STRUCTURE CONTAINING ... */
  * `executeOn` **(Many-Argument Workhorses)** (Impact: 50.5)
  * `buildTable` **(Many-Argument Workhorses)** (Impact: 47.5)
  * `joinColumns` **(Many-Argument Workhorses)** (Impact: 34.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 114 instances
* *State Mutation (weighted view):* 350
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 157`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 122`, Commented-Out Code `dead_code: 2`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.852
  * `Betweenness (structural):` 0.000198 | `Closeness (structural):` 0.001789
  * `Imports (Out-Degree: 20):` com.sap.adt.abapcleaner.base.*, com.sap.adt.abapcleaner.parser.*, com.sap.adt.abapcleaner.programbase.*, com.sap.adt.abapcleaner.rulebase.*, com.sap.adt.abapcleaner.rulehelpers.*, java.time.LocalDate, java.util.*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulehelpers/CamelCaseNames.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 10.714)
- **Top Global Matches:** file_cluster_6: 10.714, file_cluster_4: 14.6, file_cluster_8: 16.714
- **Magnitude:** 845.6 | **LOC:** 875 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **18**; blast radius 1.192; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (77.0%), Connectivity (formerly Api Exposure) (24.0%)
- **Documentation Coverage:** 95.6522% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `preprocessFromGTNC` **(Many-Argument Workhorses)** (Impact: 86.9)
  * `createFromTextFiles` **(Many-Argument Workhorses)** (Impact: 84.9)
  * `createFromTextFile` **(Many-Argument Workhorses)** (Impact: 80.9)
  * `applyCamelCaseTo` **(Many-Argument Workhorses)** (Impact: 48.2)
  * `checkDiscardReasons` **(Many-Argument Workhorses)** (Impact: 47.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 90 instances
* *State Mutation (weighted view):* 297
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 148`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, State Mutation `state_mutation: 117`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 28`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 22`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.192
  * `Betweenness (structural):` 0.001047 | `Closeness (structural):` 0.168469
  * `Imports (Out-Degree: 8):` com.sap.adt.abapcleaner.base.ABAP, com.sap.adt.abapcleaner.base.Cult, com.sap.adt.abapcleaner.base.StringUtil, com.sap.adt.abapcleaner.programbase.Persistency, com.sap.adt.abapcleaner.programbase.Program, com.sap.adt.abapcleaner.rulebase.Profile, java.io.BufferedReader, java.io.BufferedWriter...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Code.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.906)
- **Top Global Matches:** file_cluster_5: 10.906, file_cluster_14: 10.952, file_cluster_7: 11.249
- **Magnitude:** 768.58 | **LOC:** 733 | **CtrlFlow:** 33.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **115** in-repo importer(s); it depends on **5**; blast radius 10.481; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.9%), Guard Balance (formerly Safety Score) (90.4%), Connectivity (formerly Api Exposure) (86.0%)
- **Documentation Coverage:** 82.4324% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expandCleanupRange` **(Compute Cores)** (Impact: 78.3)
  * `compareWithSource` **(Compute Cores)** (Impact: 35.4)
  * `replacePart` **(Many-Argument Workhorses)** (Impact: 31.1)
  * `checkSyntax` **(Compute Cores)** (Impact: 23.6)
  * `testReferentialIntegrity` **(Compute Cores)** (Impact: 22.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 111 instances
* *State Mutation (weighted view):* 348
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 135`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 102`, State Mutation `state_mutation: 126`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 30`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.481
  * `Betweenness (structural):` 0.014188 | `Closeness (structural):` 0.327959
  * `Imports (Out-Degree: 15):` com.sap.adt.abapcleaner.base.*, com.sap.adt.abapcleaner.comparer.*, com.sap.adt.abapcleaner.programbase.*, com.sap.adt.abapcleaner.rulebase.*, java.util.*
  * `Imported By (In-Degree: 115):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/comparer/DiffNavigator.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.689)
- **Top Global Matches:** file_cluster_7: 9.689, file_cluster_12: 10.543, file_cluster_5: 11.12
- **Magnitude:** 721.42 | **LOC:** 597 | **CtrlFlow:** 31.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 1.324; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 98.0392% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `reprocessSelection` **(Many-Argument Workhorses)** (Impact: 119.9)
  * `search` **(Many-Argument Workhorses)** (Impact: 96.5)
  * `reprocessAll` **(Many-Argument Workhorses)** (Impact: 17.0)
  * `refreshCode` **(Many-Argument Workhorses)** (Impact: 12.8)
    * *Intent:* /** * * */
  * `setBlockRuleInSelection` **(Compute Cores)** (Impact: 11.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 91 instances
* *State Mutation (weighted view):* 281
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 55`, State Mutation `state_mutation: 99`
* *Architecture:* Public / Exported Surface `api: 51`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 50`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.324
  * `Betweenness (structural):` 0.000439 | `Closeness (structural):` 0.096791
  * `Imports (Out-Degree: 16):` com.sap.adt.abapcleaner.base.*, com.sap.adt.abapcleaner.parser.*, com.sap.adt.abapcleaner.programbase.*, com.sap.adt.abapcleaner.rulebase.*
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/AbapObfuscator.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.08)
- **Top Global Matches:** file_cluster_8: 11.08, file_cluster_6: 14.599, file_cluster_4: 22.26
- **Magnitude:** 696.58 | **LOC:** 466 | **CtrlFlow:** 60.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 0.738; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.2%), Guard Balance (formerly Safety Score) (83.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `obfuscateIdentifier` **(Many-Argument Workhorses)** (Impact: 209.6)
  * `obfuscate` **(Compute Cores)** (Impact: 84.3)
  * `getVariableName` **(Many-Argument Workhorses)** (Impact: 67.4)
  * `getTypeName` **(Stateful Encapsulated Methods)** (Impact: 28.0)
  * `obfuscate` **(Compute Cores)** (Impact: 12.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 82 instances
* *State Mutation (weighted view):* 246
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 162`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 82`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.738
  * `Betweenness (structural):` 0.000124 | `Closeness (structural):` 0.010408
  * `Imports (Out-Degree: 11):` com.sap.adt.abapcleaner.base.ABAP, com.sap.adt.abapcleaner.base.AbapCult, com.sap.adt.abapcleaner.base.Language, com.sap.adt.abapcleaner.programbase.UnexpectedSyntaxAfterChanges, com.sap.adt.abapcleaner.programbase.UnexpectedSyntaxException, com.sap.adt.abapcleaner.rulehelpers.SelectClause, com.sap.adt.abapcleaner.rulehelpers.SelectQuery, java.util.ArrayList...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulehelpers/DdlAnnotationScope.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.022)
- **Top Global Matches:** file_cluster_6: 9.022, file_cluster_4: 12.619, file_cluster_8: 16.696
- **Magnitude:** 655.46 | **LOC:** 678 | **CtrlFlow:** 33.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **12**; blast radius 1.097; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.3%)
- **Documentation Coverage:** 97.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `writeTo` **(Many-Argument Workhorses)** (Impact: 66.8)
  * `checkNestingFor` **(Many-Argument Workhorses)** (Impact: 61.4)
  * `add` **(Compute Cores)** (Impact: 58.0)
  * `determineTablesInArrays` **(Compute Cores)** (Impact: 29.1)
  * `adjustNesting` **(Many-Argument Workhorses)** (Impact: 27.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 85 instances
* *State Mutation (weighted view):* 259
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 142`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 89`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.097
  * `Betweenness (structural):` 0.004387 | `Closeness (structural):` 0.165536
  * `Imports (Out-Degree: 17):` com.sap.adt.abapcleaner.base.DDL, com.sap.adt.abapcleaner.base.StringUtil, com.sap.adt.abapcleaner.parser.Code, com.sap.adt.abapcleaner.parser.Command, com.sap.adt.abapcleaner.parser.Token, com.sap.adt.abapcleaner.programbase.ParseException, com.sap.adt.abapcleaner.programbase.UnexpectedSyntaxAfterChanges, com.sap.adt.abapcleaner.programbase.UnexpectedSyntaxBeforeChanges...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulehelpers/DdlAnalyzer.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 14.805)
- **Top Global Matches:** file_cluster_6: 14.805, file_cluster_8: 16.179, file_cluster_4: 20.209
- **Magnitude:** 635.06 | **LOC:** 717 | **CtrlFlow:** 28.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 0.786; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.8%), Guard Balance (formerly Safety Score) (84.7%), Debt Markers (formerly Tech Debt) (23.5%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addField` **(Many-Argument Workhorses)** (Impact: 95.0)
  * `getResult` **(Many-Argument Workhorses)** (Impact: 46.3)
  * `getSourceField` **(Compute Cores)** (Impact: 44.8)
  * `addFile` **(Many-Argument Workhorses)** (Impact: 38.7)
  * `analyzeAnnotations` **(Compute Cores)** (Impact: 35.3)
    * *Intent:* /** * determines the values of (direct or inherited) annotations of select list elements * false if ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 66 instances
* *State Mutation (weighted view):* 248
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 131`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 87`, State Mutation `state_mutation: 116`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 45`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.786
  * `Betweenness (structural):` 0.000431 | `Closeness (structural):` 0.008398
  * `Imports (Out-Degree: 9):` com.sap.adt.abapcleaner.base.DDL, com.sap.adt.abapcleaner.base.StringUtil, com.sap.adt.abapcleaner.parser.Code, com.sap.adt.abapcleaner.parser.Command, com.sap.adt.abapcleaner.parser.Token, com.sap.adt.abapcleaner.parser.TokenSearch, com.sap.adt.abapcleaner.programbase.UnexpectedSyntaxBeforeChanges, java.util.ArrayList...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/alignment/AlignMethodsDeclarationRule.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.311)
- **Top Global Matches:** file_cluster_4: 10.311, file_cluster_5: 11.837, file_cluster_12: 12.17
- **Magnitude:** 623.44 | **LOC:** 677 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.664; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `executeOn` **(Many-Argument Workhorses)** (Impact: 62.7)
  * `changeLineBreaks` **(Many-Argument Workhorses)** (Impact: 54.1)
  * `executeOn` **(Many-Argument Workhorses)** (Impact: 38.6)
  * `changeLineBreaksAfterColumn` **(Stateful Encapsulated Methods)** (Impact: 30.6)
  * `isDeclarationSuitedForMultiDeclarations` **(Many-Argument Workhorses)** (Impact: 30.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 71 instances
* *State Mutation (weighted view):* 219
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 77`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` com.sap.adt.abapcleaner.base.*, com.sap.adt.abapcleaner.parser.*, com.sap.adt.abapcleaner.programbase.*, com.sap.adt.abapcleaner.rulebase.*, com.sap.adt.abapcleaner.rulehelpers.*, java.time.LocalDate
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/declarations/LocalDeclarationOrderRule.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.285)
- **Top Global Matches:** file_cluster_4: 11.285, file_cluster_5: 11.713, file_cluster_12: 12.646
- **Magnitude:** 594.0 | **LOC:** 764 | **CtrlFlow:** 29.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **26**; blast radius 0.664; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.3%), Complexity Load (formerly Cognitive Load) (69.2%)
- **Documentation Coverage:** 67.3913% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `moveSection` **(Many-Argument Workhorses)** (Impact: 93.7)
    * *Intent:* /** moves the supplied Section to the next write position under the supplied ('enclosing') parent Co...
  * `moveTermInChain` **(Many-Argument Workhorses)** (Impact: 46.0)
    * *Intent:* /** moves the supplied Term to the next write position within the chain, adjusts whitespace before a...
  * `rearrange` **(Many-Argument Workhorses)** (Impact: 36.3)
    * *Intent:* /** rearranges all declarations of the supplied type in the configured order */
  * `extendSectionStart` **(Compute Cores)** (Impact: 35.6)
    * *Intent:* /** extends the start of a to-be-moved Section with preceding attached comments */
  * `getLineBreaksBetween` **(Stateful Encapsulated Methods)** (Impact: 27.5)
    * *Intent:* /** returns the number of line breaks to put between the supplied commands (or between command 1 and...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 167
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 126`, Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 57`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 15`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 26):` com.sap.adt.abapcleaner.base.ABAP, com.sap.adt.abapcleaner.base.StringUtil, com.sap.adt.abapcleaner.parser.Code, com.sap.adt.abapcleaner.parser.Command, com.sap.adt.abapcleaner.parser.Section, com.sap.adt.abapcleaner.parser.Term, com.sap.adt.abapcleaner.parser.Token, com.sap.adt.abapcleaner.parser.TokenSearch...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/alignment/AlignSelectListsRule.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 11.031)
- **Top Global Matches:** file_cluster_6: 11.031, file_cluster_4: 14.087, file_cluster_8: 17.859
- **Magnitude:** 571.34 | **LOC:** 508 | **CtrlFlow:** 30.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **29**; blast radius 0.664; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `executeOn` **(Many-Argument Workhorses)** (Impact: 172.5)
  * `buildTableFromSpaceSepList` **(Many-Argument Workhorses)** (Impact: 47.3)
  * `buildTableFromCommaSepList` **(Many-Argument Workhorses)** (Impact: 38.0)
  * `determineLayout` **(Stateful Encapsulated Methods)** (Impact: 25.7)
  * `indentComment` **(Stateful Encapsulated Methods)** (Impact: 15.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 212
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 74`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 31):` com.sap.adt.abapcleaner.base.ABAP, com.sap.adt.abapcleaner.base.StringUtil, com.sap.adt.abapcleaner.parser.Code, com.sap.adt.abapcleaner.parser.Command, com.sap.adt.abapcleaner.parser.Term, com.sap.adt.abapcleaner.parser.Token, com.sap.adt.abapcleaner.parser.TokenSearch, com.sap.adt.abapcleaner.parser.TokenType...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulehelpers/AlignTable.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.011)
- **Top Global Matches:** file_cluster_5: 9.011, file_cluster_7: 9.777, file_cluster_12: 9.924
- **Magnitude:** 479.7 | **LOC:** 400 | **CtrlFlow:** 34.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **2**; blast radius 2.202; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.2%), Guard Balance (formerly Safety Score) (84.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 88.4615% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `align` **(Many-Argument Workhorses)** (Impact: 176.0)
    * *Intent:* /** * aligns all cells of the table * * (only possible if no Term contains line-end comments) */...
  * `overrideWidthIfColumnIsFollowedByLineBreaks` **(Compute Cores)** (Impact: 14.1)
  * `removeAllLinesOfParent` **(Compute Cores)** (Impact: 6.1)
  * `getTotalMonoLineWidth` **(I/O & Config Routines)** (Impact: 4.8)
  * `removeLineAt` **(Compute Cores)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 62 instances
* *State Mutation (weighted view):* 189
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 65`
* *Architecture:* Public / Exported Surface `api: 29`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 22`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.202
  * `Betweenness (structural):` 0.000592 | `Closeness (structural):` 0.168198
  * `Imports (Out-Degree: 6):` com.sap.adt.abapcleaner.parser.*, java.util.*
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Term.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.886)
- **Top Global Matches:** file_cluster_12: 8.886, file_cluster_7: 9.316, file_cluster_5: 10.468
- **Magnitude:** 468.58 | **LOC:** 480 | **CtrlFlow:** 34.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **45** in-repo importer(s); it depends on **2**; blast radius 6.984; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.6%), Connectivity (formerly Api Exposure) (90.5%), Guard Balance (formerly Safety Score) (76.3%)
- **Documentation Coverage:** 95.1807% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Term` **(Compute Cores)** (Impact: 76.4)
  * `removeFromCommand` **(Compute Cores)** (Impact: 27.5)
  * `getMaxEndIndexInAnyLine` **(Compute Cores)** (Impact: 16.8)
  * `isFirstTokenAllowed` **(Compute Cores)** (Impact: 13.4)
  * `mayHaveSideEffects` **(Compute Cores)** (Impact: 11.8)
    * *Intent:* /** * returns true if evaluating the expression may have side effects, which could cause repeated ev...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 52 instances
* *State Mutation (weighted view):* 159
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 55`
* *Architecture:* Public / Exported Surface `api: 40`
* *Defense:* Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 36`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.984
  * `Betweenness (structural):` 2.9e-05 | `Closeness (structural):` 0.244723
  * `Imports (Out-Degree: 2):` com.sap.adt.abapcleaner.base.*, com.sap.adt.abapcleaner.programbase.*
  * `Imported By (In-Degree: 45):` (Excluded from Brief to save tokens)

### `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/parser/TokenTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.503)
- **Top Global Matches:** file_cluster_12: 8.503, file_cluster_5: 9.801, file_cluster_7: 9.973
- **Magnitude:** 465.28 | **LOC:** 2336 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.664; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (28.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (14.5%), Complexity Load (formerly Cognitive Load) (10.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (2.4%)
- **Documentation Coverage:** 99.4186% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assertMemoryAccessType` **(Stateful Encapsulated Methods)** (Impact: 19.0)
  * `assertAccessType` **(Stateful Encapsulated Methods)** (Impact: 18.4)
    * *Intent:* /** * Checks the memory access type that is determined by {@link Token#getMemoryAccessType()} for th...
  * `assertLastTokenOfLogExpr` **(Encapsulated Accessors)** (Impact: 6.3)
  * `findToken` **(Stateful Encapsulated Methods)** (Impact: 4.7)
  * `assertTextBits` **(Stateful Encapsulated Methods)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 221`, Calls & Signatures With Arguments `args: 174`, Function Declarations `func_start: 172`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 62`, State Mutation `state_mutation: 67`, Unreferenced Definitions `unreferenced_by_name: 148`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 122`, Documentation Blocks `doc: 1`, Test Assertions `test: 916`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` com.sap.adt.abapcleaner.base.ABAP, com.sap.adt.abapcleaner.base.Language, com.sap.adt.abapcleaner.base.StringUtil, com.sap.adt.abapcleaner.comparer.TextBit, com.sap.adt.abapcleaner.programbase.IntegrityBrokenException, com.sap.adt.abapcleaner.programbase.ParseException, com.sap.adt.abapcleaner.programbase.UnexpectedSyntaxAfterChanges, com.sap.adt.abapcleaner.programbase.UnexpectedSyntaxException...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/commands/ReadTableRule.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.547)
- **Top Global Matches:** file_cluster_4: 10.547, file_cluster_6: 12.023, file_cluster_5: 12.949
- **Magnitude:** 454.56 | **LOC:** 708 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **26**; blast radius 0.664; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Debt Markers (formerly Tech Debt) (88.3%), Complexity Load (formerly Cognitive Load) (80.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `executeOn` **(Many-Argument Workhorses)** (Impact: 121.8)
  * `skipDueToSySubrcUsage` **(Many-Argument Workhorses)** (Impact: 55.7)
  * `insertTableExpressionLeftOf` **(Many-Argument Workhorses)** (Impact: 55.0)
  * `replaceWithLineExists` **(Many-Argument Workhorses)** (Impact: 12.8)
  * `isSyFieldUsedTwiceIn` **(Stateful Encapsulated Methods)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 118`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 38`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 24):` com.sap.adt.abapcleaner.base.ABAP, com.sap.adt.abapcleaner.base.ABAP.SyField, com.sap.adt.abapcleaner.parser.Code, com.sap.adt.abapcleaner.parser.Command, com.sap.adt.abapcleaner.parser.Term, com.sap.adt.abapcleaner.parser.Token, com.sap.adt.abapcleaner.programbase.IntegrityBrokenException, com.sap.adt.abapcleaner.programbase.UnexpectedSyntaxAfterChanges...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/ddl/position/DdlPositionAssociationRule.java` (JAVA) | Magnitude: 29.98 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Variable Declarations (core_var_decl: 20), camelCase Names (design_camel_case: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulebase/RuleGroup.java` (JAVA) | Magnitude: 43.24 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Branches & Conditionals (branch: 20), Calls & Signatures With Arguments (args: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/syntax/ExportingKeywordRule.java` (JAVA) | Magnitude: 85.34 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 77), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Variable Declarations (core_var_decl: 17), Public / Exported Surface (api: 13)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/commands/CondenseRule.java` (JAVA) | Magnitude: 126.16 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 154), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Variable Declarations (core_var_decl: 36), camelCase Names (design_camel_case: 29)
- `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/programbase/ProgramTest.java` (JAVA) | Magnitude: 16.42 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 43), Test Assertions (test: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 7)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/commands/CreateObjectRule.java` (JAVA) | Magnitude: 108.72 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 140), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Branches & Conditionals (branch: 22), Variable Declarations (core_var_decl: 21)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Tokenizer.java` (JAVA) | Magnitude: 349.44 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 236), Variable Declarations (core_var_decl: 72), Branches & Conditionals (branch: 71), camelCase Names (design_camel_case: 70)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/rules/alignment/AlignMethodsDeclarationTest.java` (JAVA) | Magnitude: 189.56 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1574), State Mutation (state_mutation: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Calls & Signatures With Arguments (args: 46)
- `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/rules/emptylines/EmptyLinesInClassDefinitionTest.java` (JAVA) | Magnitude: 77.48 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 677), Structural Keywords (return/def/void/export) (structural_boundaries: 27), State Mutation (state_mutation: 24), Calls & Signatures With Arguments (args: 21)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/programbase/ICancelable.java` (JAVA) | Magnitude: 2.58 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Class / Struct Declarations (class_start: 1)
- `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/rules/ddl/alignment/DdlAlignLogicalExpressionsTest.java` (JAVA) | Magnitude: 118.4 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 995), Structural Keywords (return/def/void/export) (structural_boundaries: 41), State Mutation (state_mutation: 34), Calls & Signatures With Arguments (args: 32)
- `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/rules/ddl/spaces/DdlSpacesAroundSignsTest.java` (JAVA) | Magnitude: 100.2 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 772), Structural Keywords (return/def/void/export) (structural_boundaries: 34), State Mutation (state_mutation: 31), Calls & Signatures With Arguments (args: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/programbase/ParseException.java` (JAVA) | Magnitude: 12.72 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/CleanupRange.java` (JAVA) | Magnitude: 12.58 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 11), Public / Exported Surface (api: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Documentation Blocks (doc: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/MemoryAccessType.java` (JAVA) | Magnitude: 9.58 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 16), Documentation Blocks (doc: 8), Public / Exported Surface (api: 4), State Mutation (state_mutation: 3)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulehelpers/WordFrequency.java` (JAVA) | Magnitude: 12.26 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 10), Public / Exported Surface (api: 6), State Mutation (state_mutation: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/programbase/UnexpectedSyntaxAfterChanges.java` (JAVA) | Magnitude: 13.56 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Public / Exported Surface (api: 5), Calls & Signatures With Arguments (args: 4)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/programbase/UnexpectedSyntaxBeforeChanges.java` (JAVA) | Magnitude: 7.24 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Space Indentation (indent_spaces: 5), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/rules/emptylines/CdsTestClassLinesTest.java` (JAVA) | Magnitude: 82.74 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 764), Variable Declarations (core_var_decl: 53), snake_case Names (design_snake_case: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 31)
- `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/rules/ddl/position/DdlPositionAssociationTest.java` (JAVA) | Magnitude: 68.02 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 509), State Mutation (state_mutation: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Calls & Signatures With Arguments (args: 17)
- `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/rules/ddl/spaces/DdlCamelCaseNameTest.java` (JAVA) | Magnitude: 53.88 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 486), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Calls & Signatures With Arguments (args: 15), Function Declarations (func_start: 15)
- `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/rules/ddl/alignment/DdlAlignFunctionParametersTest.java` (JAVA) | Magnitude: 37.7 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 325), Variable Declarations (core_var_decl: 116), snake_case Names (design_snake_case: 114), Structural Keywords (return/def/void/export) (structural_boundaries: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/syntax/EndOfCommentRule.java` (JAVA) | Magnitude: 137.94 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 138), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Branches & Conditionals (branch: 26), Variable Declarations (core_var_decl: 22)
- `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/rulebase/RuleTestBase.java` (JAVA) | Magnitude: 405.28 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 540), Variable Declarations (core_var_decl: 110), Structural Keywords (return/def/void/export) (structural_boundaries: 92), Branches & Conditionals (branch: 80)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/syntax/StringTemplateRule.java` (JAVA) | Magnitude: 260.12 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 251), Variable Declarations (core_var_decl: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 72), Branches & Conditionals (branch: 50)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/alignment/AlignAliasesForRule.java` (JAVA) | Magnitude: 161.84 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 128), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Variable Declarations (core_var_decl: 28), Branches & Conditionals (branch: 24)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/commands/AssertParameterOrderRule.java` (JAVA) | Magnitude: 252.12 | Delta: **0.152** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 271), Structural Keywords (return/def/void/export) (structural_boundaries: 107), Variable Declarations (core_var_decl: 73), State Mutation (state_mutation: 48)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulehelpers/TreeAlignColumn.java` (JAVA) | Magnitude: 103.94 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 117), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Branches & Conditionals (branch: 32), Calls & Signatures With Arguments (args: 23)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Code.java` (JAVA) | Magnitude: 768.58 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 546), Variable Declarations (core_var_decl: 145), Branches & Conditionals (branch: 135), State Mutation (state_mutation: 126)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulehelpers/CustomCamelCaseNames.java` (JAVA) | Magnitude: 48.66 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Variable Declarations (core_var_decl: 13), Public / Exported Surface (api: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/base/ABAP.java` (JAVA) | Magnitude: 1036.86 | Delta: **0.145** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 691), Branches & Conditionals (branch: 252), Structural Keywords (return/def/void/export) (structural_boundaries: 210), Variable Declarations (core_var_decl: 209)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/eclipse/AbapCleanerHandlerBase.java` (JAVA) | Magnitude: 82.96 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 121), Structural Keywords (return/def/void/export) (structural_boundaries: 74), Imports & Includes (import: 47), Variable Declarations (core_var_decl: 42)
- `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/parser/SectionTest.java` (JAVA) | Magnitude: 54.74 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 168), Test Assertions (test: 42), Variable Declarations (core_var_decl: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 22)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/commands/RaiseTypeRule.java` (JAVA) | Magnitude: 52.22 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Public / Exported Surface (api: 14), Variable Declarations (core_var_decl: 14)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/alignment/AlignAssignmentsRule.java` (JAVA) | Magnitude: 142.16 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 154), Variable Declarations (core_var_decl: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 38), camelCase Names (design_camel_case: 31)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Command.java` -> Churn: **60.89%** | Cog Load: 88.8305% | Debt: 8.3615%
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Token.java` -> Churn: **55.68%** | Cog Load: 87.7279% | Debt: 8.4156%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Token.java` -> **Jörg-Michael Grassau** (100.0% isolated ownership) | Magnitude: 4002.28
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Command.java` -> **Jörg-Michael Grassau** (100.0% isolated ownership) | Magnitude: 3689.22
- `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/FrmMain.java` -> **Jörg-Michael Grassau** (100.0% isolated ownership) | Magnitude: 2116.66
- `com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/FrmProfiles.java` -> **Jörg-Michael Grassau** (100.0% isolated ownership) | Magnitude: 1623.06
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/alignment/AlignParametersRule.java` -> **Jörg-Michael Grassau** (100.0% isolated ownership) | Magnitude: 1221.44

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulebase/Rule.java` -> **Severity: 6.43** (Bridge: 0.1008 * Flux: 63.7789%)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulebase/Profile.java` -> **Severity: 3.695** (Bridge: 0.037 * Flux: 99.9877%)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Token.java` -> **Severity: 3.056** (Bridge: 0.0306 * Flux: 99.9996%)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Code.java` -> **Severity: 1.419** (Bridge: 0.0142 * Flux: 100.0%)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/programbase/Task.java` -> **Severity: 1.222** (Bridge: 0.0122 * Flux: 99.9987%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/base/StringUtil.java` -> **Severity: 30.89** (Embedded: 0.3861 * Error Risk: 80.0%)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Command.java` -> **Severity: 30.535** (Embedded: 0.362 * Error Risk: 84.3493%)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Code.java` -> **Severity: 29.659** (Embedded: 0.328 * Error Risk: 90.4365%)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Token.java` -> **Severity: 29.657** (Embedded: 0.3476 * Error Risk: 85.3255%)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/programbase/Program.java` -> **Severity: 23.554** (Embedded: 0.3104 * Error Risk: 75.8716%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/base/Cult.java` -> **Severity: 7426.544** (Blast Radius: 86.643 * Doc Risk: 85.7143%)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/base/StringUtil.java` -> **Severity: 6914.965** (Blast Radius: 85.546 * Doc Risk: 80.8333%)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulebase/RuleID.java` -> **Severity: 3520.9** (Blast Radius: 35.209 * Doc Risk: 100.0%)
- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/base/SettingsCult.java` -> **Severity: 3335.15** (Blast Radius: 38.116 * Doc Risk: 87.5%)
- `test/com.sap.adt.abapcleaner.test/src/com/sap/adt/abapcleaner/rulebase/RuleTestBase.java` -> **Severity: 2535.9** (Blast Radius: 25.359 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 316 literal sites + 4 sites through wrappers = 320

- `getLineToMove` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/syntax/ValueStatementRule.java`
- `getSection` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rules/declarations/LocalDeclarationOrderRule.java`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 28219 call pairs -- scoped 74.2%, unique 0.3%, ambiguous 8.5%, external 16.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| java | 28219 | 74.2% | 0.3% | 8.5% | 16.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 528 source files by call graph, 0 headers by include count, 32 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Token.java` | 130 (+18 possible) | 556 | 2860 |
| `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Command.java` | 124 (+26 possible) | 329 | 2493 |
| `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/rulebase/Rule.java` | 122 (+5 possible) | 198 | 2273 |
| `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/base/StringUtil.java` | 104 (+5 possible) | 312 | 444 |
| `com.sap.adt.abapcleaner/src/com/sap/adt/abapcleaner/parser/Code.java` | 78 (+15 possible) | 125 | 2337 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| org.junit | 142 | 335 | 0 |
| org.eclipse.swt | 20 | 214 | 0 |
| org.eclipse.jface | 4 | 13 | 0 |
| org.eclipse.core | 3 | 13 | 0 |
| org.osgi | 3 | 4 | 0 |
| org.eclipse.equinox | 1 | 2 | 0 |
| org.eclipse.text | 1 | 2 | 0 |
| org.eclipse.ui | 1 | 5 | 0 |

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
