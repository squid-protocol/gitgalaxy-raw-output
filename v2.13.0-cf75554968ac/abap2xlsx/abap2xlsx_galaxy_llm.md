# ARCHITECTURAL_BRIEF: abap2xlsx
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/abap2xlsx/abap2xlsx.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 394 analyzed artifact(s), 34452 LOC.
- **Load-bearing artifact:** `CONTRIBUTING.md` -- 1 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `test/run.mjs` -- pulls in 3 dependencies, the widest assembly point in the scan.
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
| Total Artifacts | 407 |
| Analyzed Artifacts (Scanned) | 394 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 13 |
| Total LOC | 34452 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 96.8% |
| Dominant Lang | ABAP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.0 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.0 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 0 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| XML | 277 | 0 | 70.3% |
| ABAP | 105 | 34094 | 26.6% |
| JSON | 4 | 335 | 1.0% |
| MARKDOWN | 3 | 0 | 0.8% |
| YAML | 2 | 15 | 0.5% |
| PLAINTEXT | 2 | 1 | 0.5% |
| JAVASCRIPT | 1 | 7 | 0.3% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | bom | 274 |
| utf-8 | utf-8 | 119 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 74%, Parameter Forwarders Files 7%, Declarative / Non-Code 5%, Large Core Modules 4%, Large Core Modules (3) 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 389 | 98.7% |
| Unknown | 1 | 0.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 4 | 1.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 13*

**Composition by Extension & Reason:**
- `.md`: 9x Excluded (ignored directory: docs)
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.xml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 92.8 | 6.9 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 85.3 | 13.1 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.7 | 1.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.5 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 5.4 | 0.2 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 53.3 | 0.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 16.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 8.7 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.7 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.3 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 23.1 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 622 | 62 | 3 | `src/zcl_excel_worksheet.clas.abap` |
| cleanup | 284 | 37 | 0 | `src/zcl_excel_reader_2007.clas.abap` |
| guards | 1890 | 94 | 9 | `src/zcl_excel_reader_2007.clas.abap` |
| danger | 167 | 25 | 0 | `src/zcl_excel_worksheet.clas.abap` |
| concurrency | 2 | 1 | 0 | `test/run.mjs` |
| connectivity | 87 | 81 | 1 | `src/not_cloud/zexcel_template_get_types.prog.abap` |
| io | 140 | 26 | 0 | `src/not_cloud/zcl_excel_converter_alv.clas.abap` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 0 | 0 | 0 | - |
| tests | 442 | 12 | 0 | `src/zcl_excel_common.clas.testclasses.abap` |
| docs | 10 | 4 | 0 | `src/zcl_excel_common.clas.abap` |
| debt | 30 | 8 | 0 | `src/not_cloud/zcl_excel_ole.clas.abap` |
| mutation | 14680 | 90 | 41 | `src/zcl_excel_writer_2007.clas.abap` |
| dead_code | 126 | 9 | 0 | `src/zcl_excel_style_changer.clas.abap` |
| credential | 2 | 1 | 0 | `src/zcl_excel_writer_2007.clas.abap` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 295 | 9 | 0 | `src/zcl_excel_worksheet.clas.testclasses.abap` |
| ui | 16 | 4 | 0 | `src/not_cloud/zexcel_template_get_types.prog.abap` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/not_cloud/zcl_excel_converter_alv.clas.abap` (Hits: 37)
- `src/zcl_excel_reader_2007.clas.abap` (Hits: 16)
- `src/not_cloud/zcl_excel_converter.clas.abap` (Hits: 12)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **CONTRIBUTING.md** (`CONTRIBUTING.md`) — 1 inbound connections
2. **unit.yml** (`.github/workflows/unit.yml`) — 0 inbound connections
3. **_config.yml** (`_config.yml`) — 0 inbound connections
4. **README.md** (`README.md`) — 0 inbound connections
5. **SECURITY.md** (`SECURITY.md`) — 0 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **run.mjs** (`test/run.mjs`) — 3 outbound dependencies
2. **unit.yml** (`.github/workflows/unit.yml`) — 2 outbound dependencies
3. **CONTRIBUTING.md** (`CONTRIBUTING.md`) — 2 outbound dependencies
4. **README.md** (`README.md`) — 1 outbound dependencies
5. **zcl_excel_reader_huge_file.clas.abap** (`src/zcl_excel_reader_huge_file.clas.abap`) — 1 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `bind_alv_ole2` **(Many-Argument Workhorses)** (@ `src/not_cloud/zcl_excel_ole.clas.abap`) -> Impact: **926.4** | LOC: 1981
- `change_cell_style` **(Many-Argument Workhorses)** (@ `src/zcl_excel_worksheet.clas.abap`) -> Impact: **638.0** | LOC: 378
- `create_ax` **(Many-Argument Workhorses)** (@ `src/zcl_excel_graph_bars.clas.abap`) -> Impact: **249.1** | LOC: 146
- `create_ax` **(Many-Argument Workhorses)** (@ `src/zcl_excel_graph_line.clas.abap`) -> Impact: **249.1** | LOC: 146
- `load_worksheet` **(Many-Argument Workhorses)** (@ `src/zcl_excel_reader_2007.clas.abap`) -> Impact: **241.9** | LOC: 857
- `set_cell` **(Many-Argument Workhorses)** (@ `src/zcl_excel_worksheet.clas.abap`) -> Impact: **227.3** | LOC: 306
- `create_xl_styles` **(Many-Argument Workhorses)** (@ `src/zcl_excel_writer_2007.clas.abap`) -> Impact: **162.9** | LOC: 912
- `bind_table` **(Many-Argument Workhorses)** (@ `src/zcl_excel_worksheet.clas.abap`) -> Impact: **150.9** | LOC: 299
- `convert_to_table` **(Many-Argument Workhorses)** (@ `src/zcl_excel_worksheet.clas.abap`) -> Impact: **150.0** | LOC: 285
- `shift_formula` **(Many-Argument Workhorses)** (@ `src/zcl_excel_common.clas.abap`) -> Impact: **143.8** | LOC: 372

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src` | 335 | 20885.26 | 6.59% | 0.83% |
| `__monolith__` | 10 | 5081.22 | 0.0% | 0.0% |
| `src/not_cloud` | 44 | 4344.88 | 10.44% | 2.23% |
| `test` | 4 | 39.12 | 0.0% | 0.0% |
| `.github/workflows` | 1 | 3.48 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/zcl_excel_style_changer.clas.abap` -> **99.7347%** Exposure
- `src/not_cloud/zcl_excel_ole.clas.locals_imp.abap` -> **98.1899%** Exposure
- `src/zcl_excel_reader_huge_file.clas.locals_imp.abap` -> **81.7574%** Exposure
- `src/zcl_excel_worksheet.clas.testclasses.abap` -> **19.7514%** Exposure
- `src/zcl_excel.clas.abap` -> **13.0245%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/not_cloud/zcl_excel_converter_alv.clas.abap` -> **100.0%** Exposure
- `src/not_cloud/zcl_excel_converter_result_wd.clas.abap` -> **100.0%** Exposure
- `src/not_cloud/zcl_excel_ole.clas.abap` -> **100.0%** Exposure
- `src/not_cloud/zexcel_template_get_types.prog.abap` -> **100.0%** Exposure
- `src/zcl_excel_autofilter.clas.abap` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/zcl_excel_style_changer.clas.abap` -> **95** Orphaned Functions | **0** Duplicates
- `src/zcl_excel_worksheet.clas.abap` -> **12** Orphaned Functions | **0** Duplicates
- `src/zcl_excel_worksheet.clas.testclasses.abap` -> **0** Orphaned Functions | **6** Duplicates
- `src/not_cloud/zcl_excel_ole.clas.locals_imp.abap` -> **5** Orphaned Functions | **0** Duplicates
- `src/zcl_excel.clas.abap` -> **3** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `4` packages imported that bypass the dependency whitelist.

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_worksheet.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.222)
- **Top Global Matches:** file_cluster_4: 6.222, file_cluster_15: 9.222, file_cluster_12: 9.712
- **Magnitude:** 3438.98 | **LOC:** 4870 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `change_cell_style` **(Many-Argument Workhorses)** (Impact: 638.0)
  * `set_cell` **(Many-Argument Workhorses)** (Impact: 227.3)
  * `bind_table` **(Many-Argument Workhorses)** (Impact: 150.9)
  * `convert_to_table` **(Many-Argument Workhorses)** (Impact: 150.0)
  * `get_table` **(Many-Argument Workhorses)** (Impact: 68.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 15 instances
* *Amplified Cascading Flux:* 368 instances
* *Manual Memory Allocation (weighted view):* 33
* *State Mutation (weighted view):* 1228
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 540`, Structural Keywords (return/def/void/export) `structural_boundaries: 279`, Calls & Signatures With Arguments `args: 121`, Function Declarations `func_start: 111`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 492`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 118`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_reader_2007.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.168)
- **Top Global Matches:** file_cluster_6: 6.168, file_cluster_4: 8.599, file_cluster_9: 15.776
- **Magnitude:** 2436.66 | **LOC:** 4488 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_worksheet` **(Many-Argument Workhorses)** (Impact: 241.9)
  * `load_workbook` **(Many-Argument Workhorses)** (Impact: 99.3)
  * `load_styles` **(Many-Argument Workhorses)** (Impact: 63.1)
  * `load_drawing_anchor` **(Many-Argument Workhorses)** (Impact: 54.6)
  * `load_style_fills` **(Many-Argument Workhorses)** (Impact: 46.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 53 instances
* *Amplified Cascading Flux:* 393 instances
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 1326
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 383`, Structural Keywords (return/def/void/export) `structural_boundaries: 177`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 540`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 198`, Immutability (const/readonly/final) `immutability_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 49`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_writer_2007.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.783)
- **Top Global Matches:** file_cluster_6: 6.783, file_cluster_4: 7.936, file_cluster_15: 15.471
- **Magnitude:** 2189.54 | **LOC:** 6552 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (52.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_xl_styles` **(Many-Argument Workhorses)** (Impact: 162.9)
  * `create_xl_charts` **(Many-Argument Workhorses)** (Impact: 114.4)
  * `create_xl_sheet_sheet_data` **(Many-Argument Workhorses)** (Impact: 106.8)
  * `create_dxf_style` **(Many-Argument Workhorses)** (Impact: 40.6)
  * `create_xl_table` **(Many-Argument Workhorses)** (Impact: 39.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 18 instances
* *Amplified Cascading Flux:* 291 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 1130
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 357`, Structural Keywords (return/def/void/export) `structural_boundaries: 163`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 548`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 88`, Immutability (const/readonly/final) `immutability_locks: 32`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/not_cloud/zcl_excel_ole.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.084)
- **Top Global Matches:** file_cluster_8: 8.084, file_cluster_6: 17.746, file_cluster_3: 20.571
- **Magnitude:** 1680.64 | **LOC:** 2092 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.4%), Complexity Load (formerly Cognitive Load) (62.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bind_alv_ole2` **(Many-Argument Workhorses)** (Impact: 926.4)
  * `close_document` **(I/O & Config Routines)** (Impact: 7.2)
  * `error_doi` **(I/O & Config Routines)** (Impact: 2.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 44 instances
* *Amplified Cascading Flux:* 209 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 714
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 189`, Structural Keywords (return/def/void/export) `structural_boundaries: 163`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 296`, Commented-Out Code `dead_code: 6`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 40`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_style_changer.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.796)
- **Top Global Matches:** file_cluster_15: 7.796, file_cluster_2: 8.271, file_cluster_16: 8.626
- **Magnitude:** 1212.64 | **LOC:** 1673 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.7%), Complexity Load (formerly Cognitive Load) (89.1%), Guard Balance (formerly Safety Score) (81.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `zif_excel_style_changer~apply` **(I/O & Config Routines)** (Impact: 109.2)
  * `move_supplied_borders` **(Many-Argument Workhorses)** (Impact: 14.4)
  * `zif_excel_style_changer~set_complete_borders` **(I/O & Config Routines)** (Impact: 12.6)
  * `zif_excel_style_changer~set_complete_font` **(I/O & Config Routines)** (Impact: 10.1)
  * `clear_initial_colorxfields` **(Compute Cores)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 19 instances
* *Amplified Cascading Flux:* 198 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 886
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 98`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 490`, Unreferenced Definitions `unreferenced_by_name: 95`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/not_cloud/zcl_excel_converter.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.045)
- **Top Global Matches:** file_cluster_4: 8.045, file_cluster_12: 8.342, file_cluster_9: 9.072
- **Magnitude:** 1202.74 | **LOC:** 1818 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.8%), Guard Balance (formerly Safety Score) (68.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loop_subtotal` **(Many-Argument Workhorses)** (Impact: 120.9)
  * `convert` **(Many-Argument Workhorses)** (Impact: 47.6)
  * `loop_normal` **(Many-Argument Workhorses)** (Impact: 29.6)
  * `execute_converter` **(Many-Argument Workhorses)** (Impact: 29.5)
  * `get_color_style` **(Many-Argument Workhorses)** (Impact: 27.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 22 instances
* *Amplified Cascading Flux:* 183 instances
* *Manual Memory Allocation (weighted view):* 8
* *State Mutation (weighted view):* 627
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 206`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 261`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_common.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.027)
- **Top Global Matches:** file_cluster_4: 7.027, file_cluster_15: 7.672, file_cluster_12: 7.719
- **Magnitude:** 1039.92 | **LOC:** 1753 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `shift_formula` **(Many-Argument Workhorses)** (Impact: 143.8)
  * `convert_range2column_a_row` **(Many-Argument Workhorses)** (Impact: 46.6)
  * `convert_column2int` **(Many-Argument Workhorses)** (Impact: 31.2)
  * `recursive_struct_to_class` **(Many-Argument Workhorses)** (Impact: 25.1)
  * `get_fieldcatalog` **(Many-Argument Workhorses)** (Impact: 19.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 18 instances
* *Amplified Cascading Flux:* 172 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 566
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 148`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 222`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_writer_2007.clas.locals_imp.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.847)
- **Top Global Matches:** file_cluster_6: 7.847, file_cluster_8: 10.879, file_cluster_4: 14.999
- **Magnitude:** 727.22 | **LOC:** 1834 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (52.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_conditional_formatting` **(I/O & Config Routines)** (Impact: 65.3)
  * `add_sheet_views` **(I/O & Config Routines)** (Impact: 35.0)
  * `add_cols` **(I/O & Config Routines)** (Impact: 28.4)
  * `add_data_validations` **(I/O & Config Routines)** (Impact: 24.6)
  * `add_page_setup` **(I/O & Config Routines)** (Impact: 24.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 10 instances
* *Amplified Cascading Flux:* 102 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 430
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 162`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 226`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_drawing.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.465)
- **Top Global Matches:** file_cluster_15: 6.465, file_cluster_4: 6.882, file_cluster_16: 8.493
- **Magnitude:** 594.0 | **LOC:** 1137 | **CtrlFlow:** 7.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_chart_attributes` **(Many-Argument Workhorses)** (Impact: 111.2)
  * `set_position2` **(Many-Argument Workhorses)** (Impact: 15.3)
  * `get_media` **(I/O & Config Routines)** (Impact: 10.1)
  * `set_media` **(Many-Argument Workhorses)** (Impact: 9.6)
  * `set_position` **(Many-Argument Workhorses)** (Impact: 8.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 81 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 369
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 207`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Immutability (const/readonly/final) `immutability_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/not_cloud/zcl_excel_converter_alv.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 13.111)
- **Top Global Matches:** file_cluster_8: 13.111, file_cluster_3: 15.173, file_cluster_6: 24.533
- **Magnitude:** 523.14 | **LOC:** 601 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update_catalog` **(Many-Argument Workhorses)** (Impact: 64.5)
  * `get_color` **(Many-Argument Workhorses)** (Impact: 33.9)
  * `get_filter` **(Many-Argument Workhorses)** (Impact: 23.9)
  * `apply_sort` **(Many-Argument Workhorses)** (Impact: 10.3)
  * `class_constructor` **(I/O & Config Routines)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 12 instances
* *Amplified Cascading Flux:* 62 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 377
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 253`
* *Architecture:* File & Network I/O `io: 37`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_worksheet.clas.testclasses.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.215)
- **Top Global Matches:** file_cluster_11: 7.215, file_cluster_15: 7.882, file_cluster_2: 7.987
- **Magnitude:** 498.02 | **LOC:** 1828 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Guard Balance (formerly Safety Score) (49.7%), Complexity Load (formerly Cognitive Load) (40.5%), Debt Markers (formerly Tech Debt) (19.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assert` **(Many-Argument Workhorses)** (Impact: 13.2)
  * `delete_merge3` **(I/O & Config Routines)** (Impact: 9.1)
  * `delete_merge4` **(I/O & Config Routines)** (Impact: 9.1)
  * `assert` **(Many-Argument Workhorses)** (Impact: 8.8)
  * `assert` **(Many-Argument Workhorses)** (Impact: 8.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 19 instances
* *Manual Memory Allocation (weighted view):* 15
* *State Mutation (weighted view):* 286
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 208`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 248`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* File & Network I/O `io: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 81`, Test Assertions `test: 142`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_writer_huge_file.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.006)
- **Top Global Matches:** file_cluster_8: 8.006, file_cluster_6: 17.613, file_cluster_3: 20.628
- **Magnitude:** 494.26 | **LOC:** 817 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.3%), Complexity Load (formerly Cognitive Load) (62.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_xl_sheet` **(I/O & Config Routines)** (Impact: 104.0)
  * `create_xl_sharedstrings` **(I/O & Config Routines)** (Impact: 7.8)
  * `get_cells` **(Parameter Forwarders)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 110 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 367
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 74`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 147`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_graph_bars.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.145)
- **Top Global Matches:** file_cluster_6: 7.145, file_cluster_4: 8.538, file_cluster_15: 15.164
- **Magnitude:** 438.78 | **LOC:** 284 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_ax` **(Many-Argument Workhorses)** (Impact: 249.1)
  * `set_show_cat_name` **(Parameter Forwarders)** (Impact: 1.6)
  * `set_show_legend_key` **(Parameter Forwarders)** (Impact: 1.6)
  * `set_show_percent` **(Parameter Forwarders)** (Impact: 1.6)
  * `set_show_ser_name` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 174
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 62`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_graph_line.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.112)
- **Top Global Matches:** file_cluster_6: 7.112, file_cluster_4: 8.517, file_cluster_15: 15.152
- **Magnitude:** 438.74 | **LOC:** 282 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_ax` **(Many-Argument Workhorses)** (Impact: 249.1)
  * `set_show_cat_name` **(Parameter Forwarders)** (Impact: 1.6)
  * `set_show_legend_key` **(Parameter Forwarders)** (Impact: 1.6)
  * `set_show_percent` **(Parameter Forwarders)** (Impact: 1.6)
  * `set_show_ser_name` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 174
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 62`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_fill_template.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.635)
- **Top Global Matches:** file_cluster_4: 7.635, file_cluster_6: 7.713, file_cluster_12: 14.594
- **Magnitude:** 356.78 | **LOC:** 650 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.7%), Complexity Load (formerly Cognitive Load) (60.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fill_range` **(Many-Argument Workhorses)** (Impact: 73.9)
  * `find_var` **(I/O & Config Routines)** (Impact: 20.3)
  * `validate_range` **(I/O & Config Routines)** (Impact: 12.1)
  * `fill_sheet` **(Many-Argument Workhorses)** (Impact: 10.7)
  * `discard_overlapped` **(I/O & Config Routines)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 8 instances
* *Amplified Cascading Flux:* 61 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 210
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 88`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_common.clas.testclasses.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 8.248)
- **Top Global Matches:** file_cluster_2: 8.248, file_cluster_15: 8.588, file_cluster_11: 8.796
- **Magnitude:** 293.5 | **LOC:** 1856 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (69.1%), Guard Balance (formerly Safety Score) (42.6%), Complexity Load (formerly Cognitive Load) (11.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `macro_calculate_cell_distance` **(Many-Argument Workhorses)** (Impact: 4.3)
  * `macro_shift_formula` **(Many-Argument Workhorses)** (Impact: 4.0)
  * `simple` **(I/O & Config Routines)** (Impact: 3.4)
  * `describe_structure` **(I/O & Config Routines)** (Impact: 2.8)
  * `excel_string_to_date` **(I/O & Config Routines)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 9 instances
* *Manual Memory Allocation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 163`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 89`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 109`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Test Assertions `test: 199`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.743)
- **Top Global Matches:** file_cluster_15: 4.743, file_cluster_11: 6.652, file_cluster_16: 7.453
- **Magnitude:** 284.18 | **LOC:** 701 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.2%), Complexity Load (formerly Cognitive Load) (55.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_style_index_in_styles` **(Compute Cores)** (Impact: 13.3)
  * `add_new_drawing` **(Many-Argument Workhorses)** (Impact: 10.8)
  * `get_drawings_iterator` **(Compute Cores)** (Impact: 9.2)
  * `fill_template` **(Many-Argument Workhorses)** (Impact: 7.0)
  * `delete_worksheet` **(Many-Argument Workhorses)** (Impact: 6.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 33 instances
* *Manual Memory Allocation (weighted view):* 14
* *State Mutation (weighted view):* 130
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 64`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_theme_font_scheme.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.585)
- **Top Global Matches:** file_cluster_6: 6.585, file_cluster_8: 12.075, file_cluster_4: 13.264
- **Magnitude:** 279.6 | **LOC:** 505 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (68.9%), Guard Balance (formerly Safety Score) (55.5%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_xml` **(Defensive Guards)** (Impact: 44.5)
  * `modify_lec_fonts` **(Many-Argument Workhorses)** (Impact: 33.1)
  * `load` **(Defensive Guards)** (Impact: 29.9)
  * `modify_font` **(Many-Argument Workhorses)** (Impact: 17.2)
  * `modify_cs_font` **(Many-Argument Workhorses)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 39 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 53`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Immutability (const/readonly/final) `immutability_locks: 13`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_theme_color_scheme.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 11.282)
- **Top Global Matches:** file_cluster_3: 11.282, file_cluster_8: 13.82, file_cluster_6: 26.36
- **Magnitude:** 260.66 | **LOC:** 448 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (52.3%), Complexity Load (formerly Cognitive Load) (41.9%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_xml` **(Defensive Guards)** (Impact: 66.1)
  * `set_color` **(Many-Argument Workhorses)** (Impact: 49.1)
  * `load` **(Compute Cores)** (Impact: 24.6)
  * `get_color` **(Defensive Guards)** (Impact: 11.3)
  * `set_name` **(Compute Cores)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 12 instances
* *Amplified Cascading Flux:* 26 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 41`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_sheet_setup.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.782)
- **Top Global Matches:** file_cluster_6: 6.782, file_cluster_4: 11.169, file_cluster_8: 15.186
- **Magnitude:** 254.24 | **LOC:** 479 | **CtrlFlow:** 13.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Guard Balance (formerly Safety Score) (56.2%), Complexity Load (formerly Cognitive Load) (48.8%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_header_footer_string` **(Many-Argument Workhorses)** (Impact: 71.7)
  * `set_page_margins` **(Many-Argument Workhorses)** (Impact: 32.2)
  * `process_header_footer` **(Many-Argument Workhorses)** (Impact: 20.6)
  * `set_header_footer` **(Many-Argument Workhorses)** (Impact: 6.0)
  * `get_header_footer` **(Many-Argument Workhorses)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 33 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 110
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 44`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Immutability (const/readonly/final) `immutability_locks: 81`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_autofilter.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.978)
- **Top Global Matches:** file_cluster_15: 4.978, file_cluster_16: 7.328, file_cluster_2: 7.918
- **Magnitude:** 210.56 | **LOC:** 431 | **CtrlFlow:** 9.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.0%), Complexity Load (formerly Cognitive Load) (59.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `is_row_hidden` **(Compute Cores)** (Impact: 14.2)
  * `is_row_hidden_single_values` **(Many-Argument Workhorses)** (Impact: 13.1)
  * `is_row_hidden_text_pattern` **(Many-Argument Workhorses)** (Impact: 10.5)
  * `validate_area` **(I/O & Config Routines)** (Impact: 9.9)
  * `set_text_filter` **(Many-Argument Workhorses)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 35 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 123
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 53`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_writer_csv.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.194)
- **Top Global Matches:** file_cluster_4: 6.194, file_cluster_6: 10.706, file_cluster_15: 10.723
- **Magnitude:** 209.86 | **LOC:** 378 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_csv` **(Many-Argument Workhorses)** (Impact: 77.2)
  * `create` **(I/O & Config Routines)** (Impact: 2.0)
  * `set_active_sheet_index` **(Parameter Forwarders)** (Impact: 1.6)
  * `set_active_sheet_index_by_name` **(Parameter Forwarders)** (Impact: 1.6)
  * `set_delimiter` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 32 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 110
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 46`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/not_cloud/zexcel_template_get_types.prog.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.426)
- **Top Global Matches:** file_cluster_8: 8.426, file_cluster_6: 10.236, file_cluster_4: 18.273
- **Magnitude:** 209.78 | **LOC:** 385 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.2%), Complexity Load (formerly Cognitive Load) (64.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_type_r` **(Compute Cores)** (Impact: 45.5)
  * `get_types` **(I/O & Config Routines)** (Impact: 11.8)
  * `get_file_path` **(Compute Cores)** (Impact: 8.7)
    * *Intent:* *&---------------------------------------------------------------------* *& Form Get_file_path *&---...
  * `load_smw0` **(I/O & Config Routines)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 39 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 51`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/zcl_excel_style_fill.clas.abap` (ABAP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.708)
- **Top Global Matches:** file_cluster_8: 9.708, file_cluster_6: 10.999, file_cluster_4: 18.448
- **Magnitude:** 195.26 | **LOC:** 187 | **CtrlFlow:** 10.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.3%), Complexity Load (formerly Cognitive Load) (60.3%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_gradient` **(I/O & Config Routines)** (Impact: 19.6)
  * `check_filltype_is_gradient` **(I/O & Config Routines)** (Impact: 5.1)
  * `get_structure` **(I/O & Config Routines)** (Impact: 1.9)
  * `constructor` **(I/O & Config Routines)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 49 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 163
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 65`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 34`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `test/cl_excel_test.clas.abap` (ABAP) | Magnitude: 10.58 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/zif_excel_sheet_protection.intf.abap` (ABAP) | Magnitude: 15.56 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Immutability (const/readonly/final) (immutability_locks: 4), Class / Struct Declarations (class_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/zcl_excel_fill_template.clas.abap` (ABAP) | Magnitude: 356.78 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 465), Pointers & Addressing (pointers: 136), Variable Declarations (core_var_decl: 92), snake_case Names (design_snake_case: 92)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `src/not_cloud/zcl_excel_ole.clas.locals_def.abap` (ABAP) | Magnitude: 17.5 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Global State (globals: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 3)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/zcl_excel_reader_2007.clas.abap` -> Churn: **100.0%** | Cog Load: 62.5603% | Debt: 9.0997%
- `src/not_cloud/zcl_excel_converter.clas.abap` -> Churn: **52.17%** | Cog Load: 69.7618% | Debt: 0.0%
- `src/not_cloud/zcl_excel_ole.clas.abap` -> Churn: **52.17%** | Cog Load: 62.4954% | Debt: 0.0%
- `src/zcl_excel_common.clas.abap` -> Churn: **52.17%** | Cog Load: 83.8185% | Debt: 9.598%
- `src/zcl_excel_worksheet.clas.abap` -> Churn: **52.17%** | Cog Load: 83.6771% | Debt: 10.1452%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/zcl_excel_worksheet.clas.abap` -> **Lars Hvam** (100.0% isolated ownership) | Magnitude: 3438.98
- `src/zcl_excel_reader_2007.clas.abap` -> **Bernd** (100.0% isolated ownership) | Magnitude: 2436.66
- `src/zcl_excel_writer_2007.clas.abap` -> **Lars Hvam** (100.0% isolated ownership) | Magnitude: 2189.54
- `src/not_cloud/zcl_excel_ole.clas.abap` -> **Lars Hvam** (100.0% isolated ownership) | Magnitude: 1680.64
- `src/not_cloud/zcl_excel_converter.clas.abap` -> **Lars Hvam** (100.0% isolated ownership) | Magnitude: 1202.74

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/not_cloud/zcl_excel_converter.clas.abap` -> **Severity: 253.3** (Blast Radius: 2.533 * Doc Risk: 100.0%)
- `src/not_cloud/zcl_excel_converter_alv.clas.abap` -> **Severity: 253.3** (Blast Radius: 2.533 * Doc Risk: 100.0%)
- `src/not_cloud/zcl_excel_converter_alv_grid.clas.abap` -> **Severity: 253.3** (Blast Radius: 2.533 * Doc Risk: 100.0%)
- `src/not_cloud/zcl_excel_converter_result.clas.abap` -> **Severity: 253.3** (Blast Radius: 2.533 * Doc Risk: 100.0%)
- `src/not_cloud/zcl_excel_converter_result_ex.clas.abap` -> **Severity: 253.3** (Blast Radius: 2.533 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 40 call pairs -- scoped 2.5%, unique 0.0%, ambiguous 0.0%, external 97.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| abap | 33 | 3.0% | 0.0% | 0.0% | 97.0% |
| javascript | 7 | 0.0% | 0.0% | 0.0% | 100.0% |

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
