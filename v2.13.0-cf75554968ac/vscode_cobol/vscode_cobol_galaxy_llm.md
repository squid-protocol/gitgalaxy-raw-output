# ARCHITECTURAL_BRIEF: vscode_cobol
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/spgennard/vscode_cobol.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 177 analyzed artifact(s), 25889 LOC.
- **Load-bearing artifact:** `src/iconfiguration.ts` -- 52 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/extension.ts` -- pulls in 45 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/cobolsourcescanner.ts` at magnitude 3666.58 (structural weight, not risk).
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
| Total Artifacts | 217 |
| Analyzed Artifacts (Scanned) | 177 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 40 |
| Total LOC | 25889 |
| Volatility Index | 0.006 |
| % Scanned of codebase = | 81.6% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2076 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3694 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 14.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.3794 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 6 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 82 | 20486 | 46.3% |
| JSON | 50 | 4847 | 28.2% |
| PLAINTEXT | 17 | 0 | 9.6% |
| XML | 10 | 0 | 5.6% |
| SHELL | 8 | 166 | 4.5% |
| MARKDOWN | 5 | 0 | 2.8% |
| YAML | 2 | 28 | 1.1% |
| CSS | 1 | 224 | 0.6% |
| COBOL | 1 | 11 | 0.6% |
| JAVASCRIPT | 1 | 127 | 0.6% |

## 4.1 SOURCE ENCODINGS
All 177 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 50%, Large Core Modules (3) 15%, Many-Argument Workhorses Files 8%, Declarative / Non-Code 8%, Compute Cores Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 155 | 87.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 22 | 12.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 40*

**Composition by Extension & Reason:**
- `.png`: 15x Excluded (Explicitly Denied Extension: '.png')
- `.json`: 5x Excluded (ignored directory: .vscode), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Massive Static Asset Blob: 3297 LOC)
- `no_extension`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Unsupported Extension: '.code-workspace')
- `.gif`: 6x Excluded (Explicitly Denied Extension: '.gif')
- `.ts`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Embedded Array/Matrix Payload: 3426 commas in 573 LOC)
- `.md`: 1x Excluded (Lexical Monotony: High structural repetition detected in 2040 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 93.3 | 21.1 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 85.1 | 30.4 | 48.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 21.8 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 20.9 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 13.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 41.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 97.7 | 4.9 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 5.0 | 0.8 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 7.7 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 40.3 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 37 | 17 | 0 | `src/cobolsourcescanner.ts` |
| cleanup | 23 | 12 | 0 | `src/vsminimap.ts` |
| guards | 624 | 67 | 10 | `src/cobolsourcescanner.ts` |
| danger | 67 | 28 | 1 | `src/bmspreviewpanel.ts` |
| concurrency | 278 | 37 | 4 | `src/extension.ts` |
| connectivity | 934 | 79 | 11 | `src/cobolsourcescanner.ts` |
| io | 49 | 23 | 1 | `publishit2gitonly.sh` |
| crypto | 2 | 1 | 0 | `src/cobscanner.ts` |
| ipc | 9 | 5 | 0 | `src/cobscanner_worker.ts` |
| time | 9 | 5 | 0 | `publish.sh` |
| serialization | 9 | 5 | 0 | `src/bmspreviewpanel.ts` |
| regex | 183 | 38 | 3 | `src/cobolsourcescanner.ts` |
| events | 27 | 10 | 0 | `src/cobscanner.ts` |
| tests | 3 | 2 | 0 | `src/test/suite/extension.test.ts` |
| docs | 200 | 51 | 2 | `src/vsformatconverter.ts` |
| debt | 57 | 23 | 1 | `src/isourcehandler.ts` |
| mutation | 5866 | 89 | 87 | `src/cobolsourcescanner.ts` |
| dead_code | 202 | 27 | 1 | `src/vscobolutils.ts` |
| credential | 5 | 5 | 0 | `images/cobol.svg` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 7 | 5 | 0 | `src/vsformatconverter.ts` |
| ui | 38 | 4 | 0 | `src/bmspreviewpanel.ts` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `publishit2gitonly.sh` (Hits: 4)
- `src/filesourcehandler.ts` (Hits: 4)
- `gen_changelog.sh` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **iconfiguration.ts** (`src/iconfiguration.ts`) — 52 inbound connections
2. **vsexternalfeatures.ts** (`src/vsexternalfeatures.ts`) — 29 inbound connections
3. **vsconfiguration.ts** (`src/vsconfiguration.ts`) — 28 inbound connections
4. **externalfeatures.ts** (`src/externalfeatures.ts`) — 26 inbound connections
5. **cobolsourcescanner.ts** (`src/cobolsourcescanner.ts`) — 23 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **extension.ts** (`src/extension.ts`) — 45 outbound dependencies
2. **extension.ts** (`src/web/extension.ts`) — 25 outbound dependencies
3. **vscobolutils.ts** (`src/vscobolutils.ts`) — 21 outbound dependencies
4. **vscommon_commands.ts** (`src/vscommon_commands.ts`) — 21 outbound dependencies
5. **vscobscanner.ts** (`src/vscobscanner.ts`) — 17 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `processToken` **(Many-Argument Workhorses)** (@ `src/cobolsourcescanner.ts`) -> Impact: **831.9** | LOC: 1164
- `constructor` **(Many-Argument Workhorses)** (@ `src/cobolsourcescanner.ts`) -> Impact: **274.2** | LOC: 385
- `provideCompletionItems` **(Many-Argument Workhorses)** (@ `src/vscobolprovider.ts`) -> Impact: **184.9** | LOC: 210
  * *Intent:* // eslint-disable-next-line @typescript-eslint/no-unused-vars
- `forkScanner` **(Many-Argument Workhorses)** (@ `src/vscobscanner.ts`) -> Impact: **136.7** | LOC: 188
  * *Intent:* // eslint-disable-next-line @typescript-eslint/no-unused-vars
- `provideRenameEdits` **(Many-Argument Workhorses)** (@ `src/vsrenameprovider.ts`) -> Impact: **121.0** | LOC: 183
- `activateCommonCommands` **(Compute Cores)** (@ `src/vscommon_commands.ts`) -> Impact: **119.2** | LOC: 460
- `provideHover` **(Many-Argument Workhorses)** (@ `src/vshoverprovider.ts`) -> Impact: **109.2** | LOC: 144
- `get` **(Many-Argument Workhorses)** (@ `src/sourceformat.ts`) -> Impact: **104.0** | LOC: 174
- `activate` **(Compute Cores)** (@ `src/extension.ts`) -> Impact: **94.7** | LOC: 424
- `provideDocumentSymbols` **(Many-Argument Workhorses)** (@ `src/vssymbolprovider.ts`) -> Impact: **94.3** | LOC: 154
  * *Intent:* // eslint-disable-next-line @typescript-eslint/no-unused-vars

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src` | 70 | 16276.2 | 43.41% | 7.15% |
| `syntaxes` | 21 | 370.2 | 0.0% | 0.0% |
| `src/keywords` | 7 | 363.56 | 3.71% | 0.0% |
| `__monolith__` | 28 | 358.54 | 4.96% | 0.0% |
| `src/web` | 1 | 149.0 | 36.42% | 0.0% |
| `snippets` | 6 | 107.14 | 0.0% | 0.0% |
| `src/test/suite` | 20 | 97.66 | 1.51% | 0.0% |
| `syntaxes/markdown` | 6 | 95.4 | 0.0% | 0.0% |
| `images` | 3 | 31.56 | 0.0% | 0.0% |
| `images/dark` | 3 | 31.56 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/isourcehandler.ts` -> **100.0%** Exposure
- `src/cobscanner_worker.ts` -> **99.9905%** Exposure
- `src/vscodesourcehandler.ts` -> **99.0462%** Exposure
- `src/cobolglobalcache.ts` -> **98.3356%** Exposure
- `src/vslogger.ts` -> **18.2426%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/cobolsourcescanner.ts` -> **100.0%** Exposure
- `src/makedeps.ts` -> **100.0%** Exposure
- `src/splittoken.ts` -> **100.0%** Exposure
- `src/vscobolprovider.ts` -> **100.0%** Exposure
- `src/vsconfiguration.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/cobscanner_worker.ts` -> **16** Orphaned Functions | **0** Duplicates
- `src/isourcehandler.ts` -> **0** Orphaned Functions | **12** Duplicates
- `src/vscodesourcehandler.ts` -> **0** Orphaned Functions | **6** Duplicates
- `src/cobolglobalcache.ts` -> **0** Orphaned Functions | **2** Duplicates
- `src/vscommon_commands.ts` -> **0** Orphaned Functions | **2** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `8` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `116` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/cobolsourcescanner.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.688)
- **Top Global Matches:** file_cluster_4: 5.688, file_cluster_16: 10.559, file_cluster_15: 10.954
- **Magnitude:** 3666.58 | **LOC:** 3429 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **13**; blast radius 9.826; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.5%), Connectivity (formerly Api Exposure) (84.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 97.8261% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processToken` **(Many-Argument Workhorses)** (Impact: 831.9)
  * `constructor` **(Many-Argument Workhorses)** (Impact: 274.2)
  * `newCOBOLToken` **(Many-Argument Workhorses)** (Impact: 87.9)
  * `relaxedParseLineByLine` **(Many-Argument Workhorses)** (Impact: 67.3)
  * `addTargetReference` **(Many-Argument Workhorses)** (Impact: 39.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 413 instances
* *State Mutation (weighted view):* 1607
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 546`, Structural Keywords (return/def/void/export) `structural_boundaries: 296`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 781`, Commented-Out Code `dead_code: 14`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 190`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 86`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.826
  * `Betweenness (structural):` 0.007463 | `Closeness (structural):` 0.146667
  * `Imports (Out-Degree: 12):` cobolglobalcache, cobscannerdata, extensionDefaults, externalfeatures, filesourcehandler, icobolsourcescanner, iconfiguration, isourcehandler...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `src/vscobolutils.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.691)
- **Top Global Matches:** file_cluster_6: 6.691, file_cluster_4: 7.799, file_cluster_16: 15.354
- **Magnitude:** 1041.0 | **LOC:** 1439 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **21**; blast radius 6.061; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Dead Code Surface (formerly Dead Code) (85.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `foldTokenLine` **(Many-Argument Workhorses)** (Impact: 87.2)
  * `setupFilePaths` **(Compute Cores)** (Impact: 58.7)
  * `enforceFileExtensions` **(Many-Argument Workhorses)** (Impact: 49.8)
  * `saveGlobalCacheToWorkspace` **(Many-Argument Workhorses)** (Impact: 44.5)
  * `runOrDebug` **(Compute Cores)** (Impact: 33.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 112 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 354
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 233`, Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 130`, Commented-Out Code `dead_code: 70`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 36`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.061
  * `Betweenness (structural):` 0.019234 | `Closeness (structural):` 0.122456
  * `Imports (Out-Degree: 19):` cobolglobalcache, cobolsourcescanner, extensionDefaults, externalfeatures, fileutils, globalcachehelper, icobolsourcescanner, iconfiguration...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `src/vsformatconverter.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.254)
- **Top Global Matches:** file_cluster_4: 6.254, file_cluster_6: 9.699, file_cluster_9: 11.302
- **Magnitude:** 784.08 | **LOC:** 1366 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 2.08; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.7%)
- **Documentation Coverage:** 3.0303% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mergeFreeContinuations` **(Compute Cores)** (Impact: 41.0)
    * *Intent:* /** * Merge free-format continuation lines (joined with &) starting from the given index. * In free-...
  * `convertSource` **(Compute Cores)** (Impact: 31.4)
    * *Intent:* /** * Perform the format conversion from one source format to another. * Returns the new file conten...
  * `analyzeStringLiteralState` **(Compute Cores)** (Impact: 28.6)
    * *Intent:* /** * Analyze the given text for unclosed string literals, tracking double and * single quotes indep...
  * `convertFreeToFixed` **(Compute Cores)** (Impact: 25.7)
    * *Intent:* /** * Convert from free format to fixed format. */
  * `convertFreeToVariable` **(Compute Cores)** (Impact: 25.0)
    * *Intent:* /** * Convert from free format to variable format. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 116 instances
* *State Mutation (weighted view):* 359
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 186`, Structural Keywords (return/def/void/export) `structural_boundaries: 138`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 127`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 61`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.08
  * `Betweenness (structural):` 0.000103 | `Closeness (structural):` 0.059887
  * `Imports (Out-Degree: 7):` externalfeatures, sourceformat, vscodesourcehandler, vsconfiguration, vsexternalfeatures, vsextutis, vslogger, vscode
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/vscommon_commands.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.082)
- **Top Global Matches:** file_cluster_6: 7.082, file_cluster_8: 12.268, file_cluster_4: 13.65
- **Magnitude:** 772.66 | **LOC:** 1013 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **21**; blast radius 2.353; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 95.4545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `activateCommonCommands` **(Compute Cores)** (Impact: 119.2)
  * `checkExtensions` **(I/O & Config Routines)** (Impact: 66.7)
  * `getExtensionInformation` **(Compute Cores)** (Impact: 37.4)
    * *Intent:* // eslint-disable-next-line @typescript-eslint/no-explicit-any
  * `newFile` **(Many-Argument Workhorses)** (Impact: 22.6)
  * `checkForExtensionConflicts` **(Many-Argument Workhorses)** (Impact: 22.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 20 instances
* *Amplified Cascading Flux:* 75 instances
* *Async & Concurrency (weighted view):* 144
* *State Mutation (weighted view):* 262
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 155`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 112`, Commented-Out Code `dead_code: 8`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 44`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.353
  * `Betweenness (structural):` 0.011865 | `Closeness (structural):` 0.080437
  * `Imports (Out-Degree: 18):` cobolprogram, cobolsourcescanner, extensionDefaults, iconfiguration, tabstopper, vscallhierarchyprovider, vscobolfolders, vscobolutils...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/extension.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.08)
- **Top Global Matches:** file_cluster_6: 8.08, file_cluster_8: 13.028, file_cluster_4: 13.98
- **Magnitude:** 585.58 | **LOC:** 882 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **45**; blast radius 2.091; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.6%), Complexity Load (formerly Cognitive Load) (86.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (73.0%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `activate` **(Compute Cores)** (Impact: 94.7)
  * `handleScopedChange` **(Many-Argument Workhorses)** (Impact: 70.9)
  * `activateDesktop` **(Compute Cores)** (Impact: 33.0)
  * `setupLogChannel` **(Many-Argument Workhorses)** (Impact: 32.2)
  * `openChangeLog` **(Compute Cores)** (Impact: 11.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 24 instances
* *Amplified Cascading Flux:* 34 instances
* *Async & Concurrency (weighted view):* 168
* *State Mutation (weighted view):* 129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 18`
* *Risk/State:* State Mutation `state_mutation: 61`, Commented-Out Code `dead_code: 18`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 48`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.091
  * `Betweenness (structural):` 0.001312 | `Closeness (structural):` 0.005682
  * `Imports (Out-Degree: 41):` bldTaskProvider, bmspreviewpanel, cobollinter, cobolworkspacecache, commenter, extensionDefaults, feedbacktree, globalcachehelper...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/vsconfiguration.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.597)
- **Top Global Matches:** file_cluster_15: 6.597, file_cluster_11: 7.603, file_cluster_4: 7.647
- **Magnitude:** 558.34 | **LOC:** 695 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **28** in-repo importer(s); it depends on **6**; blast radius 10.291; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (89.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (76.6%)
- **Documentation Coverage:** 94.3662% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getCopybookdirs_defaults` **(Many-Argument Workhorses)** (Impact: 53.5)
  * `initSettings` **(Many-Argument Workhorses)** (Impact: 19.5)
  * `getConfigValue` **(Stateful Encapsulated Methods)** (Impact: 17.7)
  * `get_resource_settings_via_uri` **(Many-Argument Workhorses)** (Impact: 9.4)
  * `isOutlineEnabled` **(Compute Cores)** (Impact: 8.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 257
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 167`, Commented-Out Code `dead_code: 5`
* *Architecture:* Public / Exported Surface `api: 41`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.291
  * `Betweenness (structural):` 0.010211 | `Closeness (structural):` 0.160873
  * `Imports (Out-Degree: 5):` extensionDefaults, externalfeatures, fileutils, iconfiguration, vscobolutils, vscode
  * `Imported By (In-Degree: 28):` (Excluded from Brief to save tokens)

### `src/vscobolprovider.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.415)
- **Top Global Matches:** file_cluster_6: 6.415, file_cluster_4: 12.385, file_cluster_8: 13.564
- **Magnitude:** 550.54 | **LOC:** 510 | **CtrlFlow:** 33.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 2.082; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.2%), Guard Balance (formerly Safety Score) (71.6%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `provideCompletionItems` **(Many-Argument Workhorses)** (Impact: 184.9)
    * *Intent:* // eslint-disable-next-line @typescript-eslint/no-unused-vars
  * `getItemsFromList` **(Many-Argument Workhorses)** (Impact: 29.8)
  * `getAllTypes` **(Compute Cores)** (Impact: 25.1)
  * `getConstantsOrVariables` **(Stateful Encapsulated Methods)** (Impact: 21.6)
  * `getAllConstantsOrVariables` **(Stateful Encapsulated Methods)** (Impact: 21.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 66 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 205
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 133`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 73`, Commented-Out Code `dead_code: 10`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.082
  * `Betweenness (structural):` 5.1e-05 | `Closeness (structural):` 0.012784
  * `Imports (Out-Degree: 10):` cobolsourcescanner, externalfeatures, globalcachehelper, icobolsourcescanner, iconfiguration, vscobolscanner, vsconfiguration, vscustomrules...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/vssnippetprovider.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.054)
- **Top Global Matches:** file_cluster_4: 7.054, file_cluster_9: 9.958, file_cluster_6: 11.382
- **Magnitude:** 494.9 | **LOC:** 1825 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 2.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.0%), Connectivity (formerly Api Exposure) (14.6%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `provideCompletionItems` **(Many-Argument Workhorses)** (Impact: 48.5)
    * *Intent:* // eslint-disable-next-line @typescript-eslint/no-unused-vars
  * `getExactCallSnipetOrPartialSnippet` **(Many-Argument Workhorses)** (Impact: 41.4)
  * `addSnippet` **(Many-Argument Workhorses)** (Impact: 29.3)
  * `getExactFunctionSnipetOrPartialSnippet` **(Stateful Encapsulated Methods)** (Impact: 27.8)
  * `getExactDollorOrPartial` **(Stateful Encapsulated Methods)** (Impact: 27.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 177
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 69`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.233
  * `Betweenness (structural):` 0.000658 | `Closeness (structural):` 0.015152
  * `Imports (Out-Degree: 10):` cobolsourcescanner, extensionDefaults, icobolsourcescanner, iconfiguration, cobolCallTargets, vscobolscanner, vscobolutils, vsconfiguration...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/vssourceviewtree.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.729)
- **Top Global Matches:** file_cluster_4: 6.729, file_cluster_16: 7.918, file_cluster_15: 8.847
- **Magnitude:** 488.16 | **LOC:** 500 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 2.082; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (93.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addExtension` **(Compute Cores)** (Impact: 74.8)
  * `constructor` **(I/O & Config Routines)** (Impact: 25.3)
  * `getItemsFromMap` **(Compute Cores)** (Impact: 23.7)
  * `setupSourceViewTree` **(Defensive Guards)** (Impact: 17.3)
  * `addExtensionIfInList` **(Stateful Encapsulated Methods)** (Impact: 13.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 53 instances
* *Async & Concurrency (weighted view):* 54
* *State Mutation (weighted view):* 179
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 73`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.082
  * `Betweenness (structural):` 8.1e-05 | `Closeness (structural):` 0.012784
  * `Imports (Out-Degree: 6):` iconfiguration, sourceItem, vscobolfolders, vscobolutils, vslogger, vssourcescannerutils, vscode
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/cobollinter.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.693)
- **Top Global Matches:** file_cluster_8: 6.693, file_cluster_6: 11.683, file_cluster_4: 20.173
- **Magnitude:** 426.02 | **LOC:** 477 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 2.012; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (94.7%), Complexity Load (formerly Cognitive Load) (80.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 76.4706% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processScannedDocumentForUnusedSymbols` **(Many-Argument Workhorses)** (Impact: 59.7)
  * `updateLinter` **(Compute Cores)** (Impact: 50.6)
  * `findCopyBookDirectory` **(Many-Argument Workhorses)** (Impact: 40.9)
    * *Intent:* // eslint-disable-next-line @typescript-eslint/no-unused-vars
  * `processParsedDocumentForStandards` **(Many-Argument Workhorses)** (Impact: 33.0)
  * `provideCodeActions` **(Many-Argument Workhorses)** (Impact: 23.5)
    * *Intent:* // eslint-disable-next-line @typescript-eslint/no-unused-vars
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 46 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 147
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 55`
* *Architecture:* Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.012
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.007576
  * `Imports (Out-Degree: 10):` cobolsourcescanner, externalfeatures, icobolsourcescanner, iconfiguration, vscobolscanner, vscobolutils, vsconfiguration, vsexternalfeatures...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/filesourcehandler.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.452)
- **Top Global Matches:** file_cluster_4: 6.452, file_cluster_15: 6.977, file_cluster_11: 8.053
- **Magnitude:** 314.26 | **LOC:** 378 | **CtrlFlow:** 22.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 3.271; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.2%)
- **Documentation Coverage:** 93.0233% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getLine` **(Many-Argument Workhorses)** (Impact: 39.8)
  * `sendCommentCallback` **(Many-Argument Workhorses)** (Impact: 35.1)
  * `getText` **(Many-Argument Workhorses)** (Impact: 17.2)
  * `findShortWorkspaceFilename` **(Stateful Encapsulated Methods)** (Impact: 17.1)
  * `constructor` **(Many-Argument Workhorses)** (Impact: 15.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 54`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 20`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.271
  * `Betweenness (structural):` 0.000714 | `Closeness (structural):` 0.098339
  * `Imports (Out-Degree: 6):` extensionDefaults, externalfeatures, iconfiguration, isourcehandler, cobolKeywords, stringutils, fs, path...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/bmspreviewpanel.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.181)
- **Top Global Matches:** file_cluster_4: 6.181, file_cluster_16: 10.238, file_cluster_15: 11.058
- **Magnitude:** 313.56 | **LOC:** 651 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 2.012; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.1%), Complexity Load (formerly Cognitive Load) (45.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseBms` **(Compute Cores)** (Impact: 38.2)
  * `parseField` **(Compute Cores)** (Impact: 16.1)
  * `constructor` **(Stateful Encapsulated Methods)** (Impact: 14.1)
  * `createFieldListItem` **(Compute Cores)** (Impact: 13.7)
  * `createFieldHtml` **(Compute Cores)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 43 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 33`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 56`
* *Architecture:* Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.012
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.007576
  * `Imports (Out-Degree: 0):` vscode
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/vscodesourcehandler.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.22)
- **Top Global Matches:** file_cluster_15: 6.22, file_cluster_11: 7.149, file_cluster_16: 7.262
- **Magnitude:** 311.82 | **LOC:** 431 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 3.105; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.0%), Complexity Load (formerly Cognitive Load) (80.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 91.4894% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getLine` **(Compute Cores)** (Impact: 41.3)
  * `sendCommentCallback` **(Many-Argument Workhorses)** (Impact: 35.2)
  * `getCommentAtLine` **(Compute Cores)** (Impact: 13.2)
  * `getLineTabExpanded` **(Compute Cores)** (Impact: 12.6)
  * `getLineTabExpanded` **(Compute Cores)** (Impact: 12.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 55`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.105
  * `Betweenness (structural):` 0.002158 | `Closeness (structural):` 0.091162
  * `Imports (Out-Degree: 9):` externalfeatures, iconfiguration, isourcehandler, cobolKeywords, stringutils, vscolourcomments, vsconfiguration, vsexternalfeatures...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/vssymbolprovider.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.567)
- **Top Global Matches:** file_cluster_8: 7.567, file_cluster_6: 18.086, file_cluster_3: 19.719
- **Magnitude:** 289.6 | **LOC:** 319 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 2.082; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (79.7%), Complexity Load (formerly Cognitive Load) (74.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `provideDocumentSymbols` **(Many-Argument Workhorses)** (Impact: 94.3)
    * *Intent:* // eslint-disable-next-line @typescript-eslint/no-unused-vars
  * `provideDocumentSymbols` **(Compute Cores)** (Impact: 28.1)
    * *Intent:* // eslint-disable-next-line @typescript-eslint/no-unused-vars
  * `provideDocumentSymbols` **(Many-Argument Workhorses)** (Impact: 24.0)
    * *Intent:* // eslint-disable-next-line @typescript-eslint/no-unused-vars
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 38 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 44`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.082
  * `Betweenness (structural):` 4.7e-05 | `Closeness (structural):` 0.012784
  * `Imports (Out-Degree: 7):` cobolsourcescanner, iconfiguration, splittoken, vscobolscanner, vsconfiguration, vsexternalfeatures, vslogger, vscode
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/cobolworkspacecache.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.96)
- **Top Global Matches:** file_cluster_15: 5.96, file_cluster_16: 7.089, file_cluster_9: 8.224
- **Magnitude:** 271.3 | **LOC:** 295 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **6**; blast radius 3.29; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.9%), Complexity Load (formerly Cognitive Load) (66.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addSymbolToCache` **(Many-Argument Workhorses)** (Impact: 24.8)
  * `addCalableSymbol` **(Many-Argument Workhorses)** (Impact: 19.8)
  * `loadGlobalTypesCacheFromArray` **(Compute Cores)** (Impact: 17.1)
  * `removeAllProgramSymbols` **(Stateful Encapsulated Methods)** (Impact: 14.9)
  * `loadFileCacheFromArray` **(Many-Argument Workhorses)** (Impact: 14.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 34`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.29
  * `Betweenness (structural):` 0.000106 | `Closeness (structural):` 0.10124
  * `Imports (Out-Degree: 5):` cobolglobalcache, externalfeatures, fileutils, globalcachehelper, iconfiguration, path
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/vscobscanner.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.398)
- **Top Global Matches:** file_cluster_8: 8.398, file_cluster_6: 10.17, file_cluster_4: 18.255
- **Magnitude:** 251.14 | **LOC:** 295 | **CtrlFlow:** 21.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 2.012; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Concurrency Surface (formerly Concurrency) (92.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.7%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `forkScanner` **(Many-Argument Workhorses)** (Impact: 136.7)
    * *Intent:* // eslint-disable-next-line @typescript-eslint/no-unused-vars
  * `processAllFilesInWorkspaceOutOfProcess` **(Many-Argument Workhorses)** (Impact: 16.3)
  * `getScanData` **(Stateful Encapsulated Methods)** (Impact: 12.6)
  * `getCobScannerDirectory` **(Encapsulated Accessors)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 16
* *State Mutation (weighted view):* 59
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 33`, Commented-Out Code `dead_code: 4`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.012
  * `Betweenness (structural):` 7.3e-05 | `Closeness (structural):` 0.005682
  * `Imports (Out-Degree: 14):` cobolglobalcache, cobolworkspacecache, cobscannerdata, extension, extensionDefaults, externalfeatures, globalcachehelper, iconfiguration...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/opencopybook.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.654)
- **Top Global Matches:** file_cluster_6: 7.654, file_cluster_4: 7.756, file_cluster_9: 14.477
- **Magnitude:** 218.6 | **LOC:** 295 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **10**; blast radius 3.441; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Concurrency Surface (formerly Concurrency) (84.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.4%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolveDefinitionsFallback` **(Many-Argument Workhorses)** (Impact: 56.4)
    * *Intent:* // eslint-disable-next-line @typescript-eslint/no-unused-vars
  * `resolveDefinitions` **(Many-Argument Workhorses)** (Impact: 30.6)
  * `expandLogicalCopyBookOrEmpty` **(Many-Argument Workhorses)** (Impact: 29.1)
  * `extractCopyBookFilename` **(Many-Argument Workhorses)** (Impact: 23.5)
  * `getURIForCopybookInDirectory` **(Stateful Encapsulated Methods)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.441
  * `Betweenness (structural):` 0.001556 | `Closeness (structural):` 0.101291
  * `Imports (Out-Degree: 8):` externalfeatures, icobolsourcescanner, iconfiguration, vscobolscanner, vsconfiguration, vsexternalfeatures, vsfileutils, vslogger...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/vsfileutils.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 5.668)
- **Top Global Matches:** file_cluster_9: 5.668, file_cluster_16: 10.442, file_cluster_15: 10.858
- **Magnitude:** 213.0 | **LOC:** 292 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **6**; blast radius 4.257; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (96.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (52.4%), Guard Balance (formerly Safety Score) (51.8%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getShortWorkspaceFilename` **(Compute Cores)** (Impact: 23.5)
  * `_findCopyBookInDirectory` **(Stateful Encapsulated Methods)** (Impact: 17.3)
  * `_findCopyBookInDirectoryViaURL` **(Stateful Encapsulated Methods)** (Impact: 17.2)
  * `getFullWorkspaceFilename` **(Many-Argument Workhorses)** (Impact: 16.8)
    * *Intent:* // eslint-disable-next-line @typescript-eslint/ban-types
  * `findCopyBook` **(Many-Argument Workhorses)** (Impact: 15.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.257
  * `Betweenness (structural):` 4.5e-05 | `Closeness (structural):` 0.113711
  * `Imports (Out-Degree: 3):` externalfeatures, iconfiguration, vscobolfolders, fs, path, vscode
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/vsrenameprovider.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.179)
- **Top Global Matches:** file_cluster_1: 5.179, file_cluster_3: 48.184, file_cluster_8: 70.031
- **Magnitude:** 200.68 | **LOC:** 201 | **CtrlFlow:** 28.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 2.082; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.7%), Guard Balance (formerly Safety Score) (65.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `provideRenameEdits` **(Many-Argument Workhorses)** (Impact: 121.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.082
  * `Betweenness (structural):` 2.3e-05 | `Closeness (structural):` 0.012784
  * `Imports (Out-Degree: 5):` cobolsourcescanner, icobolsourcescanner, vscobolscanner, vsconfiguration, vsexternalfeatures, vscode
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/vsfoldingprovider.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.493)
- **Top Global Matches:** file_cluster_8: 6.493, file_cluster_6: 17.304, file_cluster_3: 19.769
- **Magnitude:** 199.76 | **LOC:** 258 | **CtrlFlow:** 35.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 2.082; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.7%), Complexity Load (formerly Cognitive Load) (49.3%)
- **Documentation Coverage:** 28.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `provideFoldingRanges` **(Many-Argument Workhorses)** (Impact: 55.4)
  * `addCommentAndBlockFolds` **(Many-Argument Workhorses)** (Impact: 51.3)
    * *Intent:* /** * Lightweight line-based scan to detect: * - Consecutive comment-line blocks * - IF ... END-IF *...
  * `getSignificantText` **(Stateful Encapsulated Methods)** (Impact: 16.5)
    * *Intent:* /** * Get the significant text from a line, skipping the sequence/indicator area in fixed format. */
  * `isCommentLine` **(Stateful Encapsulated Methods)** (Impact: 11.1)
    * *Intent:* /** * Determine whether a line is a comment line. * Fixed format: column 7 is '*' or '/' * Free form...
  * `findLastBlock` **(Stateful Encapsulated Methods)** (Impact: 5.6)
    * *Intent:* /** * Find the last matching block entry on the stack (searching from the top). */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.082
  * `Betweenness (structural):` 2e-05 | `Closeness (structural):` 0.012784
  * `Imports (Out-Degree: 5):` cobolsourcescanner, externalfeatures, vscobolscanner, vsconfiguration, vsexternalfeatures, vscode
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/sourceformat.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.852)
- **Top Global Matches:** file_cluster_8: 7.852, file_cluster_6: 9.728, file_cluster_4: 18.038
- **Magnitude:** 189.68 | **LOC:** 230 | **CtrlFlow:** 36.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 3.094; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.1%), Guard Balance (formerly Safety Score) (63.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get` **(Many-Argument Workhorses)** (Impact: 104.0)
  * `isValidFixedLine` **(Stateful Encapsulated Methods)** (Impact: 12.0)
  * `getFileFormat` **(Stateful Encapsulated Methods)** (Impact: 8.0)
  * `isNumber` **(Encapsulated Accessors)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.094
  * `Betweenness (structural):` 5.2e-05 | `Closeness (structural):` 0.10182
  * `Imports (Out-Degree: 4):` externalfeatures, iconfiguration, isourcehandler, cobolKeywords, glob-to-regexp
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/vskeywordprovider.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.343)
- **Top Global Matches:** file_cluster_8: 8.343, file_cluster_6: 10.261, file_cluster_4: 18.327
- **Magnitude:** 183.3 | **LOC:** 177 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 2.082; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.9%), Complexity Load (formerly Cognitive Load) (69.4%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getKeywordsGivenPartialWord` **(Many-Argument Workhorses)** (Impact: 69.7)
  * `provideCompletionItems` **(Many-Argument Workhorses)** (Impact: 26.6)
    * *Intent:* // eslint-disable-next-line @typescript-eslint/no-unused-vars
  * `constructor` **(State Mutators)** (Impact: 3.9)
  * `reFreshConfiguration` **(State Mutators)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.082
  * `Betweenness (structural):` 0.000176 | `Closeness (structural):` 0.012784
  * `Imports (Out-Degree: 8):` cobolsourcescanner, iconfiguration, cobolKeywords, jclstatements, vsconfiguration, vscustomrules, vsexternalfeatures, vssnippetprovider...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/vsmargindecorations.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.518)
- **Top Global Matches:** file_cluster_6: 7.518, file_cluster_8: 12.878, file_cluster_4: 13.54
- **Magnitude:** 171.44 | **LOC:** 280 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 2.082; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.3%), Guard Balance (formerly Safety Score) (60.7%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateDecorations` **(Compute Cores)** (Impact: 92.1)
    * *Intent:* // eslint-disable-next-line @typescript-eslint/explicit-module-boundary-types
  * `updateJCLDecorations` **(Stateful Encapsulated Methods)** (Impact: 6.8)
  * `isEnabledViaWorkspace4jcl` **(Stateful Encapsulated Methods)** (Impact: 4.8)
  * `constructor` **(State Mutators)** (Impact: 1.2)
  * `setupTags` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 21`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.082
  * `Betweenness (structural):` 0.000199 | `Closeness (structural):` 0.012784
  * `Imports (Out-Degree: 10):` externalfeatures, iconfiguration, sourceformat, vscobolfolders, vscobolscanner, vscodesourcehandler, vscolourcomments, vsconfiguration...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/cobscanner.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.609)
- **Top Global Matches:** file_cluster_15: 5.609, file_cluster_16: 7.239, file_cluster_11: 8.432
- **Magnitude:** 166.92 | **LOC:** 363 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 2.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.5%), Connectivity (formerly Api Exposure) (47.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processFiles` **(Many-Argument Workhorses)** (Impact: 25.7)
  * `processFileShowFooter` **(Compute Cores)** (Impact: 15.1)
  * `cacheUpdateRequired` **(Defensive Guards)** (Impact: 9.7)
  * `processFileShowHeader` **(Compute Cores)** (Impact: 7.5)
  * `sendMessage` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 41`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.208
  * `Betweenness (structural):` 0.000287 | `Closeness (structural):` 0.005682
  * `Imports (Out-Degree: 10):` cobolsourcescanner, cobolsymboltableeventhelper, cobolworkspacecache, cobscannerdata, consoleexternalfeatures, externalfeatures, filesourcehandler, globalcachehelper...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/tabstopper.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.573)
- **Top Global Matches:** file_cluster_16: 5.573, file_cluster_15: 6.869, file_cluster_11: 8.022
- **Magnitude:** 166.04 | **LOC:** 201 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 2.123; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Concurrency Surface (formerly Concurrency) (98.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `executeTab` **(Many-Argument Workhorses)** (Impact: 26.3)
  * `singleSelectionUnTab` **(Stateful Encapsulated Methods)** (Impact: 25.2)
  * `cobolUnTabSize` **(Compute Cores)** (Impact: 11.6)
  * `getTabsForLine` **(Stateful Encapsulated Methods)** (Impact: 8.6)
  * `escapeString` **(Stateful Encapsulated Methods)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 15
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 13`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.060774
  * `Imports (Out-Degree: 3):` iconfiguration, vsconfiguration, vsexternalfeatures, vscode
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/vsexternalfeatures.ts` (TYPESCRIPT) | Magnitude: 65.58 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 85), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Public / Exported Surface (api: 17), Calls & Signatures With Arguments (args: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/isourcehandler.ts` (TYPESCRIPT) | Magnitude: 69.14 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Calls & Signatures With Arguments (args: 28), Function Declarations (func_start: 28), Public / Exported Surface (api: 24)
- `src/iconfiguration.ts` (TYPESCRIPT) | Magnitude: 134.22 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 359), State Mutation (state_mutation: 108), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Variable Declarations (core_var_decl: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/doccomment.ts` (TYPESCRIPT) | Magnitude: 15.72 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 4), Public / Exported Surface (api: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/opencopybook.ts` (TYPESCRIPT) | Magnitude: 218.6 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 221), Variable Declarations (core_var_decl: 58), Branches & Conditionals (branch: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 47)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/vsconfiguration.ts` -> Churn: **76.61%** | Cog Load: 66.2473% | Debt: 0.0%
- `src/extension.ts` -> Churn: **73.01%** | Cog Load: 86.6677% | Debt: 8.1483%
- `src/cobolsourcescanner.ts` -> Churn: **59.42%** | Cog Load: 90.5052% | Debt: 8.1031%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/cobolsourcescanner.ts` -> **spgennard** (100.0% isolated ownership) | Magnitude: 3666.58
- `src/vscobolutils.ts` -> **spgennard** (100.0% isolated ownership) | Magnitude: 1041.0
- `src/vsformatconverter.ts` -> **spgennard** (100.0% isolated ownership) | Magnitude: 784.08
- `src/vscommon_commands.ts` -> **spgennard** (100.0% isolated ownership) | Magnitude: 772.66
- `src/extension.ts` -> **spgennard** (100.0% isolated ownership) | Magnitude: 585.58

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/vscobolutils.ts` -> **Severity: 1.923** (Bridge: 0.0192 * Flux: 99.9971%)
- `src/vscommon_commands.ts` -> **Severity: 1.186** (Bridge: 0.0119 * Flux: 99.997%)
- `src/vscobolscanner.ts` -> **Severity: 1.137** (Bridge: 0.0114 * Flux: 99.9739%)
- `src/vsconfiguration.ts` -> **Severity: 1.021** (Bridge: 0.0102 * Flux: 100.0%)
- `src/cobolsourcescanner.ts` -> **Severity: 0.746** (Bridge: 0.0075 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/iconfiguration.ts` -> **Severity: 18.941** (Embedded: 0.2992 * Error Risk: 63.308%)
- `src/vsconfiguration.ts` -> **Severity: 11.603** (Embedded: 0.1609 * Error Risk: 72.1261%)
- `src/externalfeatures.ts` -> **Severity: 11.503** (Embedded: 0.2206 * Error Risk: 52.1415%)
- `src/cobolsourcescanner.ts` -> **Severity: 11.065** (Embedded: 0.1467 * Error Risk: 75.4431%)
- `src/splittoken.ts` -> **Severity: 9.507** (Embedded: 0.1117 * Error Risk: 85.1083%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/iconfiguration.ts` -> **Severity: 18150.0** (Blast Radius: 181.5 * Doc Risk: 100.0%)
- `src/externalfeatures.ts` -> **Severity: 13577.5** (Blast Radius: 217.24 * Doc Risk: 62.5%)
- `src/isourcehandler.ts` -> **Severity: 9508.605** (Blast Radius: 99.614 * Doc Risk: 95.4545%)
- `src/keywords/cobolCallTargets.ts` -> **Severity: 2689.1** (Blast Radius: 26.891 * Doc Risk: 100.0%)
- `src/fileutils.ts` -> **Severity: 1617.8** (Blast Radius: 16.178 * Doc Risk: 100.0%)

## 13. MAINFRAME SYSTEM FACTS (Named Relations & Record Layouts)
> **AI CONTEXT:** Named mainframe relations the structural signal counts flatten -- the call graph (`CALL`/CICS `LINK`·`XCTL`/JCL `EXEC PGM=`), the dataset boundary (`SELECT…ASSIGN` + `OPEN` modes, JCL `DD`→dataset), and record layouts (COBOL DATA DIVISION items, PL/I `DECLARE`d structures). BMS screen maps (every field's position, length and attributes, `screen_field_data`) are the 3270 UI surface. These are the schema of the system: use them to trace which program runs which, which dataset a job binds, and the shape of the records that flow between them. Extracted by the engine (`core/mainframe_boundary.py`) and carried in the master DB (`call_site_data`/`dataset_data`/`record_data`); resolution to files is redone per scan.

- **Coverage:** `1` files carry mainframe facts -- `0` call sites, `0` dataset bindings, `1` record items.

### `src/test/suite/test.cbl` (COBOL)
- **Record layouts (1 items):** `WS-ITEM (1)`

- **Mainframe skeleton completeness:** 0% (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: JCL and PROC libraries (1 gaps).

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2891 call pairs -- scoped 33.2%, unique 0.0%, ambiguous 8.5%, external 58.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 2843 | 33.7% | 0.0% | 8.6% | 57.7% |
| shell | 43 | 0.0% | 0.0% | 0.0% | 100.0% |
| javascript | 5 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 75 source files by call graph, 0 headers by include count, 102 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/vsconfiguration.ts` | 27 | 39 | 50 |
| `src/vscobolscanner.ts` | 23 | 27 | 31 |
| `src/vscodesourcehandler.ts` | 13 | 23 | 39 |
| `src/vscobolutils.ts` | 11 | 16 | 26 |
| `src/cobolsourcescanner.ts` | 10 (+1 possible) | 15 | 48 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| vscode | 52 | 52 | 0 |
| @vscode/test-electron | 1 | 1 | 0 |
| glob | 1 | 1 | 0 |
| glob-to-regexp | 1 | 1 | 0 |
| mocha | 1 | 1 | 0 |
| performance-now | 1 | 1 | 0 |
| properties-reader | 1 | 1 | 0 |
| trie-search | 1 | 1 | 0 |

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
