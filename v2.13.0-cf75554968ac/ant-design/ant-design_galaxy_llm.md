# ARCHITECTURAL_BRIEF: ant-design
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/ant-design/ant-design.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 4207 analyzed artifact(s), 203946 LOC.
- **Load-bearing artifact:** `components/index.ts` -- 1143 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `components/locale/__tests__/index.test.tsx` -- pulls in 146 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `.npmrc` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 4763 |
| Analyzed Artifacts (Scanned) | 4207 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 556 |
| Total LOC | 203946 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 88.3% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6018 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2372 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 12.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.1557 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 74 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 2749 | 200561 | 65.3% |
| MARKDOWN | 1396 | 0 | 33.2% |
| YAML | 35 | 1830 | 0.8% |
| JAVASCRIPT | 10 | 673 | 0.2% |
| JSON | 9 | 402 | 0.2% |
| HTML | 3 | 136 | 0.1% |
| PLAINTEXT | 2 | 1 | 0.0% |
| SHELL | 2 | 99 | 0.0% |
| CSS | 1 | 244 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 4206 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 47%, Callbacks & Closures Files 19%, Generic / Templated Code Files 11%, Declarative / Non-Code 10%, Large Core Modules 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2809 | 66.8% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1397 | 33.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 556*

**Composition by Extension & Reason:**
- `.snap`: 307x Excluded (Unsupported Extension: '.snap'), 1x Unsupported Format (.snap)
- `.tsx`: 133x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Saturation: Line 10 exceeds 500 chars), 1x Excluded (Saturation: Line 38 exceeds 500 chars)
- `.ts`: 70x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 11x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.md`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.js`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Static Asset Blob without Intent: 1836 LOC)
- `.yml`: 1x Excluded (Saturation: Line 32 exceeds 500 chars), 1x Excluded (Saturation: Line 85 exceeds 500 chars), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.less`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.7 | 7.1 | 5.1 | 5.1 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 13.9 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 1.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.4 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 15.0 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 5.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 10.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 23.1 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.7 | 0.4 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 57.8 | 3.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 49.7 | 50.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 828 | 353 | 0 | `components/upload/__tests__/uploadlist.test.tsx` |
| cleanup | 99 | 63 | 0 | `components/message/__tests__/index.test.tsx` |
| guards | 2928 | 588 | 1 | `components/table/__tests__/Table.sorter.test.tsx` |
| danger | 2514 | 450 | 1 | `components/table/__tests__/Table.filter.test.tsx` |
| concurrency | 2025 | 214 | 0 | `components/modal/__tests__/confirm.test.tsx` |
| connectivity | 4067 | 2121 | 2 | `components/index.ts` |
| io | 117 | 39 | 0 | `scripts/visual-regression/local.ts` |
| crypto | 0 | 0 | 0 | - |
| ipc | 3 | 1 | 0 | `tests/setup.ts` |
| time | 50 | 26 | 0 | `components/statistic/__tests__/index.test.tsx` |
| serialization | 29 | 20 | 0 | `components/_util/__tests__/hooks.test.tsx` |
| regex | 184 | 78 | 0 | `scripts/generate-component-changelog.ts` |
| events | 230 | 134 | 0 | `components/modal/__tests__/hook.test.tsx` |
| tests | 10869 | 385 | 0 | `components/form/__tests__/index.test.tsx` |
| docs | 1643 | 326 | 0 | `components/theme/interface/alias.ts` |
| debt | 728 | 348 | 0 | `scripts/print-changelog.ts` |
| mutation | 32944 | 2252 | 20 | `components/form/__tests__/index.test.tsx` |
| dead_code | 221 | 134 | 0 | `components/modal/__tests__/confirm.test.tsx` |
| credential | 83 | 37 | 0 | `components/upload/__tests__/uploadlist.test.tsx` |
| threat | 19 | 3 | 0 | `components/locale/fa_IR.ts` |
| ml_ai | 166 | 66 | 0 | `components/watermark/useClips.ts` |
| ui | 21264 | 1706 | 13 | `components/form/__tests__/index.test.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `scripts/visual-regression/local.ts` (Hits: 16)
- `scripts/test-all.sh` (Hits: 12)
- `scripts/visual-regression/build.ts` (Hits: 11)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.ts** (`components/index.ts`) — 1143 inbound connections
2. **utils.tsx** (`tests/utils.tsx`) — 258 inbound connections
3. **demoTest.tsx** (`tests/shared/demoTest.tsx`) — 197 inbound connections
4. **index.tsx** (`components/config-provider/index.tsx`) — 184 inbound connections
5. **internal.ts** (`components/theme/internal.ts`) — 178 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.test.tsx** (`components/locale/__tests__/index.test.tsx`) — 146 outbound dependencies
2. **index.ts** (`components/index.ts`) — 83 outbound dependencies
3. **context.ts** (`components/config-provider/context.ts`) — 68 outbound dependencies
4. **components.ts** (`components/theme/interface/components.ts`) — 67 outbound dependencies
5. **style.test.tsx** (`components/config-provider/__tests__/style.test.tsx`) — 63 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `useSelection` **(Many-Argument Workhorses)** (@ `components/table/hooks/useSelection.tsx`) -> Impact: **238.4** | LOC: 680
- `InternalTable` **(Many-Argument Workhorses)** (@ `components/table/InternalTable.tsx`) -> Impact: **198.3** | LOC: 572
- `FilterDropdown` **(Compute Cores)** (@ `components/table/hooks/useFilter/FilterDropdown.tsx`) -> Impact: **129.6** | LOC: 442
- `copyTest` **(Many-Argument Workhorses)** (@ `components/typography/__tests__/index.test.tsx`) -> Impact: **126.7** | LOC: 99
  * *Intent:* /** * @param name Test case name * @param text Origin text context * @param target Copy to clipboard text * @param icon Icon * @param tooltips Tooltip...
- `injectSorter` **(Many-Argument Workhorses)** (@ `components/table/hooks/useSorter.tsx`) -> Impact: **125.6** | LOC: 171
- `InternalFormItem` **(Compute Cores)** (@ `components/form/FormItem/index.tsx`) -> Impact: **124.0** | LOC: 331
- `InternalUpload` **(Many-Argument Workhorses)** (@ `components/upload/Upload.tsx`) -> Impact: **111.4** | LOC: 495
- `InternalList` **(Many-Argument Workhorses)** (@ `components/list/index.tsx`) -> Impact: **102.5** | LOC: 248
- `Transfer` **(Defensive Guards)** (@ `components/transfer/index.tsx`) -> Impact: **101.2** | LOC: 441
- `useResize` **(Many-Argument Workhorses)** (@ `components/splitter/hooks/useResize.ts`) -> Impact: **98.2** | LOC: 164
  * *Intent:* /** * Handle user drag resize logic. */

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `__monolith__` | 24 | 5303.28 | 3.42% | 2.55% |
| `scripts` | 18 | 1008.53 | 39.75% | 13.16% |
| `components/table/demo` | 101 | 993.2 | 3.19% | 8.58% |
| `components/table/hooks` | 6 | 973.8 | 24.58% | 1.36% |
| `components/input/__tests__` | 13 | 948.5 | 2.53% | 0.0% |
| `components/table/__tests__` | 18 | 918.75 | 2.2% | 0.0% |
| `components/message/__tests__` | 13 | 878.75 | 20.43% | 0.0% |
| `components/_util` | 32 | 870.32 | 15.71% | 0.0% |
| `components/float-button/__tests__` | 9 | 760.6 | 1.15% | 0.0% |
| `components/modal/__tests__` | 11 | 673.12 | 10.65% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `components/modal/demo/confirm.tsx` -> **100.0%** Exposure
- `components/auto-complete/demo/variant.tsx` -> **99.9996%** Exposure
- `components/input/demo/advance-count.tsx` -> **99.9925%** Exposure
- `components/table/demo/ellipsis-custom-tooltip.tsx` -> **99.9549%** Exposure
- `components/auto-complete/demo/allowClear.tsx` -> **99.9447%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `.dumi/theme/utils/index.ts` -> **100.0%** Exposure
- `components/_util/ActionButton.tsx` -> **100.0%** Exposure
- `components/_util/ContextIsolator.tsx` -> **100.0%** Exposure
- `components/_util/__tests__/easings.test.ts` -> **100.0%** Exposure
- `components/_util/__tests__/getScroll.test.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `components/table/__tests__/Table.rowSelection.test.tsx` -> **4** Orphaned Functions | **17** Duplicates
- `components/table/__tests__/Table.sorter.test.tsx` -> **1** Orphaned Functions | **18** Duplicates
- `components/table/__tests__/Table.filter.test.tsx` -> **2** Orphaned Functions | **11** Duplicates
- `components/tour/__tests__/index.test.tsx` -> **0** Orphaned Functions | **13** Duplicates
- `components/color-picker/__tests__/index.test.tsx` -> **0** Orphaned Functions | **9** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `46` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `5544` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.084
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `components/input/__tests__/Password.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.09)
- **Top Global Matches:** file_cluster_5: 9.09, file_cluster_7: 9.668, file_cluster_14: 10.74
- **Magnitude:** 722.8 | **LOC:** 170 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.084; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (46.4%), Complexity Load (formerly Cognitive Load) (7.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`
* *Architecture:* Async & Concurrency `concurrency: 11`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Test Assertions `test: 47`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.084
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` .., focusTest, mountTest, rtlTest, utils, Password, icons, react
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `components/float-button/__tests__/index.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.155)
- **Top Global Matches:** file_cluster_5: 8.155, file_cluster_12: 9.725, file_cluster_0: 9.747
- **Magnitude:** 599.28 | **LOC:** 122 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.084; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (66.1%), Guard Balance (formerly Safety Score) (31.8%), Complexity Load (formerly Cognitive Load) (5.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* Async & Concurrency `concurrency: 4`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 36`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.084
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` .., mountTest, rtlTest, utils, util, react
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `components/table/hooks/useSelection.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.353)
- **Top Global Matches:** file_cluster_6: 9.353, file_cluster_4: 12.904, file_cluster_8: 16.654
- **Magnitude:** 461.5 | **LOC:** 757 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **17**; blast radius 0.647; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.2%), Complexity Load (formerly Cognitive Load) (42.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `useSelection` **(Many-Argument Workhorses)** (Impact: 238.4)
  * `renderCell` **(Many-Argument Workhorses)** (Impact: 46.6)
  * `renderCell` **(Defensive Guards)** (Impact: 13.2)
  * `flattenData` **(Generic / Templated Code)** (Impact: 12.7)
  * `onSelect` **(I/O & Config Routines)** (Impact: 7.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 97
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 35`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.647
  * `Betweenness (structural):` 9.3e-05 | `Closeness (structural):` 0.134345
  * `Imports (Out-Degree: 10):` hooks, type, warning, checkbox, dropdown, radio, interface, DownOutlined...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `components/form/__tests__/index.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.444)
- **Top Global Matches:** file_cluster_5: 8.444, file_cluster_12: 10.458, file_cluster_0: 10.47
- **Magnitude:** 419.14 | **LOC:** 2634 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 42.9%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **32**; blast radius 0.084; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (45.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (32.2%), Mutation Surface (formerly State Flux) (17.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `App` **(Generic / Templated Code)** (Impact: 8.2)
  * `App` **(Generic / Templated Code)** (Impact: 8.2)
  * `changeValue` **(Many-Argument Workhorses)** (Impact: 7.2)
  * `MockInput` **(Callbacks & Closures)** (Impact: 4.6)
  * `renderComps` **(Generic / Templated Code)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 203
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 392`, Calls & Signatures With Arguments `args: 215`, Function Declarations `func_start: 103`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 65`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 27`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Async & Concurrency `concurrency: 138`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Test Assertions `test: 337`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.084
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 31):` .., mountTest, rtlTest, utils, responsiveObserver, warning, button, cascader...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `components/table/hooks/useSorter.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 9.025)
- **Top Global Matches:** file_cluster_0: 9.025, file_cluster_4: 9.706, file_cluster_10: 11.316
- **Magnitude:** 350.26 | **LOC:** 524 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 0.107; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.9%), Complexity Load (formerly Cognitive Load) (29.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `injectSorter` **(Many-Argument Workhorses)** (Impact: 125.6)
  * `collectSortStates` **(Generic / Templated Code)** (Impact: 24.4)
  * `getSortData` **(Many-Argument Workhorses)** (Impact: 20.6)
  * `onHeaderCell` **(Defensive Guards)** (Impact: 20.5)
  * `title` **(Generic / Templated Code)** (Impact: 8.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 79
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.107
  * `Betweenness (structural):` 4.8e-05 | `Closeness (structural):` 0.127307
  * `Imports (Out-Degree: 5):` type, locale, tooltip, interface, util, CaretDownOutlined, CaretUpOutlined, KeyCode...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `components/table/hooks/useFilter/FilterDropdown.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.91)
- **Top Global Matches:** file_cluster_4: 8.91, file_cluster_0: 9.15, file_cluster_15: 9.528
- **Magnitude:** 325.66 | **LOC:** 592 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **23**; blast radius 0.126; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (54.2%), Guard Balance (formerly Safety Score) (50.0%), Connectivity (formerly Api Exposure) (37.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `FilterDropdown` **(Compute Cores)** (Impact: 129.6)
  * `getFilterComponent` **(I/O & Config Routines)** (Impact: 20.6)
  * `renderFilterItems` **(Compute Cores)** (Impact: 15.4)
  * `internalTriggerFilter` **(Defensive Guards)** (Impact: 13.5)
    * *Intent:* // ======================= Submit ========================
  * `onVisibleChange` **(Compute Cores)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.126
  * `Betweenness (structural):` 0.000342 | `Closeness (structural):` 0.127329
  * `Imports (Out-Degree: 21):` , extendsObject, hooks, warning, Button, checkbox, context, dropdown...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `components/table/InternalTable.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.662)
- **Top Global Matches:** file_cluster_4: 10.662, file_cluster_6: 11.938, file_cluster_5: 13.607
- **Magnitude:** 321.94 | **LOC:** 772 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 36.4%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **36**; blast radius 0.957; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (76.7%), Connectivity (formerly Api Exposure) (53.9%), Guard Balance (formerly Safety Score) (53.2%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `InternalTable` **(Many-Argument Workhorses)** (Impact: 198.3)
  * `triggerOnChange` **(Defensive Guards)** (Impact: 25.9)
  * `normalizePlacement` **(Callbacks & Closures)** (Impact: 6.0)
  * `internalRowClassName` **(Callbacks & Closures)** (Impact: 4.5)
  * `onSorterChange` **(Generic / Templated Code)** (Impact: 2.4)
    * *Intent:* /** * Controlled state in `columns` is not a good idea that makes too many code (1000+ line?) to rea...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 123`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.957
  * `Betweenness (structural):` 0.004182 | `Closeness (structural):` 0.161988
  * `Imports (Out-Degree: 35):` hooks, responsiveObserver, scrollTo, type, warning, config-provider, SizeContext, context...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `components/modal/__tests__/confirm.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.792)
- **Top Global Matches:** file_cluster_12: 8.792, file_cluster_5: 9.104, file_cluster_7: 10.549
- **Magnitude:** 314.14 | **LOC:** 1112 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.084; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (46.6%), Complexity Load (formerly Cognitive Load) (42.7%), Mutation Surface (formerly State Flux) (26.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mockActionFn` **(Defensive Guards)** (Impact: 8.3)
  * `error` **(Callbacks & Closures)** (Impact: 4.8)
  * `open` **(Parameter Forwarders)** (Impact: 3.3)
  * `onOk` **(Callbacks & Closures)** (Impact: 3.1)
  * `configWarp` **(Callbacks & Closures)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 8 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 6
* *Async & Concurrency (weighted view):* 212
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 300`, Calls & Signatures With Arguments `args: 132`, Function Declarations `func_start: 76`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 17`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Async & Concurrency `concurrency: 147`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Test Assertions `test: 192`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.084
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` .., utils, ActionButton, app, config-provider, confirm, destroyFns, icons...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `components/upload/Upload.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.087)
- **Top Global Matches:** file_cluster_4: 9.087, file_cluster_6: 11.167, file_cluster_12: 12.615
- **Magnitude:** 282.7 | **LOC:** 548 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **15**; blast radius 0.528; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (59.8%), Connectivity (formerly Api Exposure) (32.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (26.7%)
- **Documentation Coverage:** 41.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `InternalUpload` **(Many-Argument Workhorses)** (Impact: 111.4)
  * `onInternalChange` **(Many-Argument Workhorses)** (Impact: 22.2)
  * `handleRemove` **(Defensive Guards)** (Impact: 13.9)
  * `mergedBeforeUpload` **(Type Conversions)** (Impact: 11.8)
  * `renderUploadList` **(Compute Cores)** (Impact: 8.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 28`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.528
  * `Betweenness (structural):` 0.001143 | `Closeness (structural):` 0.156524
  * `Imports (Out-Degree: 12):` hooks, warning, DisabledContext, context, locale, en_US, UploadList, interface...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tests/shared/imageTest.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 11.746)
- **Top Global Matches:** file_cluster_6: 11.746, file_cluster_4: 12.862, file_cluster_12: 16.461
- **Magnitude:** 262.1 | **LOC:** 357 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **66** in-repo importer(s); it depends on **16**; blast radius 4.772; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (88.9%), Connectivity (formerly Api Exposure) (75.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `imageTest` **(Many-Argument Workhorses)** (Impact: 59.5)
    * *Intent:* // eslint-disable-next-line jest/no-export
  * `test` **(Many-Argument Workhorses)** (Impact: 47.4)
  * `imageDemoTest` **(Callbacks & Closures)** (Impact: 25.2)
    * *Intent:* // eslint-disable-next-line jest/no-export
  * `onRequestHandle` **(Defensive Guards)** (Impact: 7.6)
  * `getTestOption` **(Callbacks & Closures)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 12 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 48
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 19`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 2`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.772
  * `Betweenness (structural):` 0.002444 | `Closeness (structural):` 0.015692
  * `Imports (Out-Degree: 5):` components, setup, utils, demoTestContext, cssinjs, util, antd-style, dayjs...
  * `Imported By (In-Degree: 66):` (Excluded from Brief to save tokens)

### `components/transfer/index.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.892)
- **Top Global Matches:** file_cluster_5: 8.892, file_cluster_12: 9.337, file_cluster_0: 10.294
- **Magnitude:** 260.8 | **LOC:** 617 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **35** in-repo importer(s); it depends on **19**; blast radius 2.141; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (91.9%), Guard Balance (formerly Safety Score) (52.2%), Mutation Surface (formerly State Flux) (46.2%), Complexity Load (formerly Cognitive Load) (23.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Transfer` **(Defensive Guards)** (Impact: 101.2)
  * `onItemSelect` **(Many-Argument Workhorses)** (Impact: 19.1)
  * `onItemSelectAll` **(Callbacks & Closures)** (Impact: 11.1)
  * `handleSingleSelect` **(Many-Argument Workhorses)** (Impact: 8.2)
  * `moveTo` **(Callbacks & Closures)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 116`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.141
  * `Betweenness (structural):` 0.002771 | `Closeness (structural):` 0.219383
  * `Imports (Out-Degree: 20):` hooks, statusUtils, transKeys, warning, DisabledContext, context, defaultRenderEmpty, context...
  * `Imported By (In-Degree: 35):` (Excluded from Brief to save tokens)

### `components/message/__tests__/index.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.471)
- **Top Global Matches:** file_cluster_10: 6.471, file_cluster_2: 9.016, file_cluster_13: 9.111
- **Magnitude:** 258.49 | **LOC:** 251 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.084; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (39.7%), Complexity Load (formerly Cognitive Load) (28.6%), Mutation Surface (formerly State Flux) (16.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 47`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 48`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.084
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .., utils, util, icons, react, react-dom, client
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scripts/visual-regression/build.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.166)
- **Top Global Matches:** file_cluster_15: 7.166, file_cluster_10: 7.81, file_cluster_16: 8.802
- **Magnitude:** 247.4 | **LOC:** 566 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 0.243; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (91.1%), Guard Balance (formerly Safety Score) (55.5%), Complexity Load (formerly Cognitive Load) (47.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generateReport` **(Many-Argument Workhorses)** (Impact: 42.8)
  * `boot` **(I/O & Config Routines)** (Impact: 24.4)
  * `generateLineReport` **(Many-Argument Workhorses)** (Impact: 23.5)
  * `compareScreenshots` **(Many-Argument Workhorses)** (Impact: 10.7)
  * `getMdImageTag` **(Compute Cores)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 59
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 20`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 44`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.243
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000238
  * `Imports (Out-Degree: 2):` convert, reportAdapter, core, chalk, fs-extra, difference, filter, minimist...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `components/table/__tests__/Table.filter.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.561)
- **Top Global Matches:** file_cluster_5: 8.561, file_cluster_7: 8.582, file_cluster_12: 8.913
- **Magnitude:** 243.56 | **LOC:** 3162 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.084; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (69.8%), Concurrency Surface (formerly Concurrency) (22.1%), Mutation Surface (formerly State Flux) (12.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (6.3%)
- **Documentation Coverage:** 98.3051% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `App` **(I/O & Config Routines)** (Impact: 9.1)
  * `renderedNames` **(Defensive Guards)** (Impact: 7.6)
  * `filter` **(Callbacks & Closures)** (Impact: 5.8)
  * `onFilter` **(Defensive Guards)** (Impact: 5.5)
  * `App` **(I/O & Config Routines)** (Impact: 5.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 289`, Calls & Signatures With Arguments `args: 239`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 223`, State Mutation `state_mutation: 14`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 11`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Async & Concurrency `concurrency: 20`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 78`, Documentation Blocks `doc: 1`, Test Assertions `test: 315`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.084
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` .., utils, warning, button, config-provider, input, menu, select...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `components/form/FormItem/index.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 10.583)
- **Top Global Matches:** file_cluster_6: 10.583, file_cluster_4: 12.037, file_cluster_5: 16.379
- **Magnitude:** 243.36 | **LOC:** 459 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **24**; blast radius 3.603; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.0%), Guard Balance (formerly Safety Score) (61.9%), Connectivity (formerly Api Exposure) (56.7%), Complexity Load (formerly Cognitive Load) (54.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `InternalFormItem` **(Compute Cores)** (Impact: 124.0)
  * `onMetaChange` **(Compute Cores)** (Impact: 16.9)
  * `renderLayout` **(Many-Argument Workhorses)** (Impact: 12.1)
    * *Intent:* // ======================== Render ========================
  * `isSimilarControl` **(Callbacks & Closures)** (Impact: 7.8)
    * *Intent:* // https://github.com/ant-design/ant-design/issues/46417 // `getValueProps` may modify the value pro...
  * `onSubItemMetaChange` **(Callbacks & Closures)** (Impact: 6.3)
    * *Intent:* // >>>>> Collect noStyle Field error to the top FormItem
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 22`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.603
  * `Betweenness (structural):` 0.00167 | `Closeness (structural):` 0.166699
  * `Imports (Out-Degree: 17):` isNonNullable, reactNode, warning, config-provider, useCSSVarCls, Form, FormItemInput, FormItemLabel...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `components/typography/__tests__/index.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 12.394)
- **Top Global Matches:** file_cluster_8: 12.394, file_cluster_6: 20.001, file_cluster_3: 22.693
- **Magnitude:** 230.18 | **LOC:** 552 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 0.084; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (52.3%), Guard Balance (formerly Safety Score) (48.0%), Mutation Surface (formerly State Flux) (22.6%), Complexity Load (formerly Cognitive Load) (13.2%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `copyTest` **(Many-Argument Workhorses)** (Impact: 126.7)
    * *Intent:* /** * @param name Test case name * @param text Origin text context * @param target Copy to clipboard...
  * `testStep` **(Many-Argument Workhorses)** (Impact: 65.3)
  * `getComputedStyle` **(Callbacks & Closures)** (Impact: 1.7)
  * `DynamicPropsTestCase` **(Callbacks & Closures)** (Impact: 1.6)
  * `fn` **(Type Conversions)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 8`
* *Architecture:* Async & Concurrency `concurrency: 11`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 1`, Test Assertions `test: 80`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.084
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` mountTest, rtlTest, utils, copy, Base, Link, Paragraph, Text...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scripts/print-changelog.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.725)
- **Top Global Matches:** file_cluster_6: 8.725, file_cluster_4: 10.21, file_cluster_12: 16.491
- **Magnitude:** 227.3 | **LOC:** 392 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 25.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.084; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Complexity Load (formerly Cognitive Load) (96.8%), Guard Balance (formerly Safety Score) (59.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `printLog` **(I/O & Config Routines)** (Impact: 64.8)
  * `printPR` **(Compute Cores)** (Impact: 13.5)
  * `getDescription` **(Callbacks & Closures)** (Impact: 4.7)
  * `fetchPullRequest` **(Callbacks & Closures)** (Impact: 3.2)
  * `validate` **(Compute Cores)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 21 instances
* *Async & Concurrency (weighted view):* 57
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 28`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 5`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.084
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` prompts, chalk, fs-extra, isomorphic-fetch, jquery, jsdom, node:child_process, node:path...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `components/splitter/hooks/useResize.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.412)
- **Top Global Matches:** file_cluster_8: 8.412, file_cluster_6: 10.136, file_cluster_4: 18.141
- **Magnitude:** 218.02 | **LOC:** 174 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 0.135; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.0%), Complexity Load (formerly Cognitive Load) (61.5%)
- **Documentation Coverage:** 77.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `useResize` **(Many-Argument Workhorses)** (Impact: 98.2)
    * *Intent:* /** * Handle user drag resize logic. */
  * `onOffsetUpdate` **(Many-Argument Workhorses)** (Impact: 30.8)
  * `onCollapse` **(Compute Cores)** (Impact: 28.5)
    * *Intent:* // ======================= Collapse =======================
  * `getLimitSize` **(Defensive Guards)** (Impact: 5.5)
    * *Intent:* // ======================== Resize ========================
  * `onOffsetStart` **(Callbacks & Closures)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.135
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.124198
  * `Imports (Out-Degree: 3):` useItems, useResizable, useSizes, react
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `.dumi/theme/utils/index.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.605)
- **Top Global Matches:** file_cluster_6: 9.605, file_cluster_8: 11.76, file_cluster_4: 16.381
- **Magnitude:** 217.96 | **LOC:** 217 | **CtrlFlow:** 31.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.084; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.4%), Connectivity (formerly Api Exposure) (74.9%), Guard Balance (formerly Safety Score) (67.8%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getMenuItems` **(Many-Argument Workhorses)** (Impact: 60.5)
  * `getLocalizedPathname` **(Many-Argument Workhorses)** (Impact: 37.3)
  * `getMetaDescription` **(Callbacks & Closures)** (Impact: 11.1)
  * `sortFn` **(Callbacks & Closures)** (Impact: 5.2)
  * `matchDeprecated` **(Defensive Guards)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 74
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 28`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.084
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` BUG_VERSIONS.json, flatten, flattenDeep, semver
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `components/transfer/Section.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.095)
- **Top Global Matches:** file_cluster_4: 9.095, file_cluster_0: 9.154, file_cluster_10: 9.98
- **Magnitude:** 207.12 | **LOC:** 449 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 0.213; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (69.6%), Guard Balance (formerly Safety Score) (51.5%), Connectivity (formerly Api Exposure) (33.6%), Complexity Load (formerly Cognitive Load) (25.5%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TransferSection` **(Compute Cores)** (Impact: 87.0)
  * `getSelectAllLabel` **(Compute Cores)** (Impact: 9.3)
  * `renderListBody` **(I/O & Config Routines)** (Impact: 8.4)
  * `getTextFromRenderResult` **(Generic / Templated Code)** (Impact: 7.5)
  * `onClick` **(Defensive Guards)** (Impact: 6.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.000323 | `Closeness (structural):` 0.160275
  * `Imports (Out-Degree: 9):` transKeys, checkbox, dropdown, menu, , ListBody, interface, search...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `components/config-provider/index.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.542)
- **Top Global Matches:** file_cluster_4: 7.542, file_cluster_6: 9.606, file_cluster_12: 13.425
- **Magnitude:** 202.8 | **LOC:** 777 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **184** in-repo importer(s); it depends on **22**; blast radius 14.832; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (82.5%), Connectivity (formerly Api Exposure) (74.8%), Guard Balance (formerly Safety Score) (53.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (23.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ProviderChildren` **(Many-Argument Workhorses)** (Impact: 91.1)
  * `getPrefixCls` **(Compute Cores)** (Impact: 9.0)
  * `setGlobalConfig` **(Compute Cores)** (Impact: 7.9)
  * `getRootPrefixCls` **(I/O & Config Routines)** (Impact: 2.5)
  * `getGlobalPrefixCls` **(Interface Declarations)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 59
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 145`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.832
  * `Betweenness (structural):` 0.006236 | `Closeness (structural):` 0.245744
  * `Imports (Out-Degree: 17):` warning, validateMessagesContext, locale, context, en_US, context, seed, UniqueProvider...
  * `Imported By (In-Degree: 184):` (Excluded from Brief to save tokens)

### `components/table/__tests__/Table.rowSelection.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.153)
- **Top Global Matches:** file_cluster_12: 7.153, file_cluster_5: 8.261, file_cluster_7: 9.342
- **Magnitude:** 192.62 | **LOC:** 2148 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.084; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (47.9%), Mutation Surface (formerly State Flux) (30.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (20.1%), Concurrency Surface (formerly Concurrency) (17.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `renderedNames` **(Defensive Guards)** (Impact: 10.4)
  * `getSelections` **(Defensive Guards)** (Impact: 9.2)
  * `getIndeterminateSelection` **(Callbacks & Closures)** (Impact: 7.8)
  * `getCheckboxProps` **(Compute Cores)** (Impact: 3.3)
  * `clickFilter` **(Callbacks & Closures)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 198`, Calls & Signatures With Arguments `args: 154`, Function Declarations `func_start: 43`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 59`, State Mutation `state_mutation: 37`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 17`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Async & Concurrency `concurrency: 6`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Test Assertions `test: 265`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.084
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` .., utils, warning, config-provider, interface, react
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `components/upload/__tests__/upload.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.492)
- **Top Global Matches:** file_cluster_5: 8.492, file_cluster_12: 8.801, file_cluster_7: 10.248
- **Magnitude:** 191.42 | **LOC:** 1205 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.084; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (47.3%), Mutation Surface (formerly State Flux) (18.2%), Complexity Load (formerly Cognitive Load) (12.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onChange` **(Compute Cores)** (Impact: 14.2)
  * `Demo` **(Callbacks & Closures)** (Impact: 10.9)
  * `onChange` **(Compute Cores)** (Impact: 3.2)
  * `onChange` **(State Mutators)** (Impact: 3.1)
  * `onChange` **(Compute Cores)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 89
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 197`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 10`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Async & Concurrency `concurrency: 69`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Test Assertions `test: 138`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.084
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` .., mountTest, rtlTest, utils, warning, config-provider, form, utils...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `components/typography/__tests__/ellipsis.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.244)
- **Top Global Matches:** file_cluster_5: 8.244, file_cluster_12: 9.629, file_cluster_7: 9.767
- **Magnitude:** 188.96 | **LOC:** 736 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.084; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (64.5%), Mutation Surface (formerly State Flux) (52.3%), Complexity Load (formerly Cognitive Load) (22.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getContentHeight` **(Compute Cores)** (Impact: 7.3)
  * `getWrapper` **(Generic / Templated Code)** (Impact: 3.4)
  * `getTooltipContent` **(Defensive Guards)** (Impact: 3.1)
  * `getBoundingClientRect` **(I/O & Config Routines)** (Impact: 3.0)
  * `getBoundingClientRect` **(I/O & Config Routines)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 104
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 129`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 42`, State Mutation `state_mutation: 23`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Async & Concurrency `concurrency: 59`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Test Assertions `test: 80`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.084
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` utils, config-provider, zh_CN, Base, domHook, react
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `components/tooltip/__tests__/unique.test.tsx` (TYPESCRIPT) | Magnitude: 3.8 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Calls & Signatures With Arguments (args: 7), Test Assertions (test: 6)
- `components/message/demo/other.tsx` (TYPESCRIPT) | Magnitude: 8.38 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 11), UI Components (ui_framework: 7), Variable Declarations (core_var_decl: 6)
- `components/breadcrumb/demo/separator.tsx` (TYPESCRIPT) | Magnitude: 3.48 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 2), Variable Declarations (core_var_decl: 2)
- `components/back-top/demo/basic.tsx` (TYPESCRIPT) | Magnitude: 2.48 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 4), Imports & Includes (import: 2), Variable Declarations (core_var_decl: 2)
- `components/notification/demo/component-token.tsx` (TYPESCRIPT) | Magnitude: 8.74 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 16), UI Components (ui_framework: 13), Variable Declarations (core_var_decl: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `components/mentions/demo/placement.tsx` (TYPESCRIPT) | Magnitude: 3.46 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 3), snake_case Names (design_snake_case: 3)
- `components/upload/demo/defaultFileList.tsx` (TYPESCRIPT) | Magnitude: 6.1 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 7), UI Components (ui_framework: 4), Imports & Includes (import: 4)
- `components/timeline/demo/end.tsx` (TYPESCRIPT) | Magnitude: 3.5 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 3), UI Components (ui_framework: 2)
- `components/mentions/demo/autoSize.tsx` (TYPESCRIPT) | Magnitude: 3.46 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 2), Variable Declarations (core_var_decl: 2)
- `components/auto-complete/__tests__/index.test.tsx` (TYPESCRIPT) | Magnitude: 136.11 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 146), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Test Assertions (test: 34), Variable Declarations (core_var_decl: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `components/table/demo/fixed-columns.tsx` (TYPESCRIPT) | Magnitude: 5.44 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 6), Imports & Includes (import: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `components/divider/__tests__/semantic.test.tsx` (TYPESCRIPT) | Magnitude: 8.44 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Test Assertions (test: 13), Variable Declarations (core_var_decl: 10)
- `scripts/visual-regression/local.ts` (TYPESCRIPT) | Magnitude: 105.56 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 142), Variable Declarations (core_var_decl: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Branches & Conditionals (branch: 22)
- `components/upload/demo/drag-sorting.tsx` (TYPESCRIPT) | Magnitude: 25.08 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 16), UI Components (ui_framework: 14)
- `components/dropdown/__tests__/index.test.tsx` (TYPESCRIPT) | Magnitude: 35.62 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 476), Variable Declarations (core_var_decl: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 70), Test Assertions (test: 62)
- `components/upload/__tests__/uploadlist.test.tsx` (TYPESCRIPT) | Magnitude: 169.28 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1533), Variable Declarations (core_var_decl: 352), camelCase Names (design_camel_case: 223), Structural Keywords (return/def/void/export) (structural_boundaries: 220)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `components/tree/style/index.ts` (TYPESCRIPT) | Magnitude: 34.44 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 351), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Variable Declarations (core_var_decl: 14), camelCase Names (design_camel_case: 12)
- `.github/workflows/visual-regression-diff-finish.yml` (YAML) | Magnitude: 32.32 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 176), Calls & Signatures With Arguments (args: 19), Global State (globals: 16), Branches & Conditionals (branch: 12)
- `components/index.ts` (TYPESCRIPT) | Magnitude: 156.26 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 230), Imports & Includes (import: 152), Public / Exported Surface (api: 151), Branches & Conditionals (branch: 75)
- `components/input/style/variants.ts` (TYPESCRIPT) | Magnitude: 81.94 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 347), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Variable Declarations (core_var_decl: 19), Calls & Signatures With Arguments (args: 16)
- `.dumi/hooks/useLocation.ts` (TYPESCRIPT) | Magnitude: 27.26 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 8), Branches & Conditionals (branch: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `.github/workflows/issue-close-require.yml` (YAML) | Magnitude: 15.56 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Calls & Signatures With Arguments (args: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Imports & Includes (import: 2)
- `.github/workflows/size-limit.yml` (YAML) | Magnitude: 18.6 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 3), Imports & Includes (import: 3)
- `.github/workflows/release-x.yml` (YAML) | Magnitude: 15.38 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Calls & Signatures With Arguments (args: 5), Global State (globals: 4), Dependency Injection (dependency_injection: 4)
- `components/theme/interface/components.ts` (TYPESCRIPT) | Magnitude: 18.72 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 136), Branches & Conditionals (branch: 67), Imports & Includes (import: 67), Space Indentation (indent_spaces: 67)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `components/table/style/ellipsis.ts` (TYPESCRIPT) | Magnitude: 4.4 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 4), Branches & Conditionals (branch: 1)
- `components/carousel/style/index.ts` (TYPESCRIPT) | Magnitude: 29.96 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 370), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Documentation Blocks (doc: 8), Calls & Signatures With Arguments (args: 7)
- `components/theme/interface/maps/index.ts` (TYPESCRIPT) | Magnitude: 21.5 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 22), Space Indentation (indent_spaces: 12), Imports & Includes (import: 10), Public / Exported Surface (api: 6)
- `components/tabs/demo/disabled.tsx` (TYPESCRIPT) | Magnitude: 3.52 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 2), Variable Declarations (core_var_decl: 2)
- `components/badge/style/index.ts` (TYPESCRIPT) | Magnitude: 19.92 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 282), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Documentation Blocks (doc: 20), Variable Declarations (core_var_decl: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `components/transfer/Section.tsx` (TYPESCRIPT) | Magnitude: 207.12 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 364), Structural Keywords (return/def/void/export) (structural_boundaries: 95), Variable Declarations (core_var_decl: 70), Branches & Conditionals (branch: 58)
- `components/upload/UploadList/index.tsx` (TYPESCRIPT) | Magnitude: 138.4 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 188), Structural Keywords (return/def/void/export) (structural_boundaries: 57), Variable Declarations (core_var_decl: 53), camelCase Names (design_camel_case: 38)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `components/transfer/__tests__/dropdown.test.tsx` (TYPESCRIPT) | Magnitude: 4.46 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 106), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 17), Test Assertions (test: 17)
- `components/table/__tests__/Table.filter.test.tsx` (TYPESCRIPT) | Magnitude: 243.56 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2781), Test Assertions (test: 315), Structural Keywords (return/def/void/export) (structural_boundaries: 289), Calls & Signatures With Arguments (args: 239)
- `components/modal/locale.ts` (TYPESCRIPT) | Magnitude: 18.86 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 7), Calls & Signatures With Arguments (args: 6)
- `components/masonry/hooks/useRefs.ts` (TYPESCRIPT) | Magnitude: 11.44 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `components/table/__tests__/Table.pagination.test.tsx` (TYPESCRIPT) | Magnitude: 43.52 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 612), Test Assertions (test: 133), Structural Keywords (return/def/void/export) (structural_boundaries: 70), Calls & Signatures With Arguments (args: 56)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `components/notification/__tests__/util.ts` (TYPESCRIPT) | Magnitude: 49.8 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Async & Concurrency (concurrency: 6), Branches & Conditionals (branch: 5)
- `components/anchor/__tests__/demo.test.tsx` (TYPESCRIPT) | Magnitude: 1.56 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 2), Imports & Includes (import: 2)
- `components/calendar/__tests__/select.test.tsx` (TYPESCRIPT) | Magnitude: 80.65 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Test Assertions (test: 15), Variable Declarations (core_var_decl: 11)
- `components/theme/util/useResetIconStyle.ts` (TYPESCRIPT) | Magnitude: 10.52 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 4), Branches & Conditionals (branch: 3)
- `components/message/util.ts` (TYPESCRIPT) | Magnitude: 31.52 | Delta: **0.148** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 6), Function Declarations (func_start: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `components/tabs/hooks/useLegacyItems.ts` (TYPESCRIPT) | Magnitude: 18.7 | Delta: **0.155** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Branches & Conditionals (branch: 7), Calls & Signatures With Arguments (args: 5)
- `components/typography/hooks/useCopyClick.ts` (TYPESCRIPT) | Magnitude: 43.74 | Delta: **0.161** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Branches & Conditionals (branch: 9), Calls & Signatures With Arguments (args: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `eslint.config.mjs` -> Churn: **56.76%** | Cog Load: 4.8507% | Debt: 61.2677%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `scripts/visual-regression/build.ts` -> **thinkasany** (100.0% isolated ownership) | Magnitude: 247.4
- `components/table/__tests__/Table.filter.test.tsx` -> **thinkasany** (100.0% isolated ownership) | Magnitude: 243.56
- `components/form/FormItem/index.tsx` -> **Guo Yunhe** (100.0% isolated ownership) | Magnitude: 243.36
- `components/splitter/hooks/useResize.ts` -> **thinkasany** (100.0% isolated ownership) | Magnitude: 218.02
- `components/upload/__tests__/uploadlist.test.tsx` -> **lijianan** (100.0% isolated ownership) | Magnitude: 169.28

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `tests/shared/demoTest.tsx` -> **Severity: 0.727** (Bridge: 0.0073 * Flux: 100.0%)
- `components/config-provider/index.tsx` -> **Severity: 0.514** (Bridge: 0.0062 * Flux: 82.4522%)
- `components/date-picker/generatePicker/index.tsx` -> **Severity: 0.492** (Bridge: 0.0049 * Flux: 100.0%)
- `components/table/InternalTable.tsx` -> **Severity: 0.321** (Bridge: 0.0042 * Flux: 76.6899%)
- `components/locale/index.tsx` -> **Severity: 0.256** (Bridge: 0.0042 * Flux: 61.497%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `components/_util/type.ts` -> **Severity: 19.952** (Embedded: 0.2494 * Error Risk: 80.0%)
- `components/_util/warning.ts` -> **Severity: 15.636** (Embedded: 0.2616 * Error Risk: 59.7654%)
- `components/locale/index.tsx` -> **Severity: 15.544** (Embedded: 0.1956 * Error Risk: 79.4505%)
- `components/index.ts` -> **Severity: 14.265** (Embedded: 0.2816 * Error Risk: 50.6572%)
- `components/tooltip/UniqueProvider/index.tsx` -> **Severity: 14.186** (Embedded: 0.1773 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `components/index.ts` -> **Severity: 6313.4** (Blast Radius: 63.134 * Doc Risk: 100.0%)
- `components/config-provider/index.tsx` -> **Severity: 741.6** (Blast Radius: 14.832 * Doc Risk: 50.0%)
- `components/_util/warning.ts` -> **Severity: 730.7** (Blast Radius: 14.614 * Doc Risk: 50.0%)
- `components/date-picker/generatePicker/index.tsx` -> **Severity: 720.1** (Blast Radius: 7.201 * Doc Risk: 100.0%)
- `tests/utils.tsx` -> **Severity: 694.406** (Blast Radius: 10.149 * Doc Risk: 68.4211%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 478 literal sites + 19 sites through wrappers = 497
- **`panics_and_aborts`:** 49 literal sites + 5 sites through wrappers = 54

- `exitProcess` (function, debug_prints, primitive): 5 call sites in 1 files -- `scripts/check-repo.ts`
- `exitProcess` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `scripts/check-repo.ts`
- `onChangeComplete` (function, debug_prints, primitive): 5 call sites in 4 files -- `components/slider/demo/event.tsx`
- `handleClose` (function, debug_prints, primitive): 3 call sites in 1 files -- `components/tag/demo/disabled.tsx`
- `handleScroll` (function, debug_prints, primitive): 2 call sites in 2 files -- `components/transfer/demo/oneWay.tsx`
- `handleAreaClick` (function, debug_prints, primitive): 1 call sites in 1 files -- `components/cascader/demo/custom-render.tsx`
- `handleClose` (function, debug_prints, primitive): 1 call sites in 1 files -- `components/tag/demo/animation.tsx`
- `handleClose` (function, debug_prints, primitive): 1 call sites in 1 files -- `components/tag/demo/control.tsx`
- `onCreate` (function, debug_prints, primitive): 1 call sites in 1 files -- `components/form/demo/form-in-modal.tsx`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 23388 call pairs -- scoped 19.3%, unique 0.0%, ambiguous 4.1%, external 76.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 23246 | 19.3% | 0.0% | 4.2% | 76.5% |
| javascript | 116 | 15.5% | 0.0% | 0.9% | 83.6% |
| shell | 24 | 41.7% | 0.0% | 0.0% | 58.3% |
| html | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1910 source files by call graph, 0 headers by include count, 2297 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `scripts/generate-cssinjs.ts` | 115 | 69 | 324 |
| `components/_util/warning.ts` | 111 | 41 | 291 |
| `components/locale/useLocale.ts` | 102 | 95 | 89 |
| `components/divider/index.tsx` | 84 | 77 | 2 |
| `components/config-provider/context.ts` | 80 | 42 | 325 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| antd | 1134 | 1152 | 0 |
| @ant-design/icons | 345 | 418 | 0 |
| clsx | 182 | 182 | 0 |
| @ant-design/cssinjs | 177 | 177 | 0 |
| @rc-component/util | 158 | 196 | 0 |
| @rc-component/picker | 80 | 89 | 0 |
| antd-style | 75 | 75 | 0 |
| @rc-component/pagination | 71 | 72 | 0 |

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
