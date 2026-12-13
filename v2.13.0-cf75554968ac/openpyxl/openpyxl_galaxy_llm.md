# ARCHITECTURAL_BRIEF: openpyxl
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `N/A` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 187 analyzed artifact(s), 19189 LOC.
- **Load-bearing artifact:** `openpyxl-3.1.5/openpyxl/descriptors/base.py` -- 102 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `openpyxl-3.1.5/openpyxl/workbook/workbook.py` -- pulls in 31 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `openpyxl-3.1.5/openpyxl/pivot/table.py` at magnitude 833.56 (structural weight, not risk).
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
| Total Artifacts | 202 |
| Analyzed Artifacts (Scanned) | 187 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 15 |
| Total LOC | 19189 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 92.6% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3435 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3462 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 73.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.7675 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 10 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 182 | 19189 | 97.3% |
| PLAINTEXT | 5 | 0 | 2.7% |

## 4.1 SOURCE ENCODINGS
All 187 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Parameter Forwarders Files 32%, Large Core Modules (3) 19%, Many-Argument Workhorses Files 17%, Data / Markup / Trivial 13%, Large Core Modules (2) 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 182 | 97.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 5 | 2.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 15*

**Composition by Extension & Reason:**
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 68 LOC), 1x Excluded (Machine-Generated Source Code Signature: 130 LOC), 1x Excluded (Machine-Generated Source Code Signature: 178 LOC)
- `.rst`: 3x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 2x Unsupported Format (.undeterminable)
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 97.9 | 30.0 | 33.3 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 88.1 | 63.1 | 70.5 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 19.5 | 2.5 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 38.0 | 39.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 87.0 | 100.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 5.8 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 68.6 | 89.1 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 191 | 68 | 3 | `openpyxl-3.1.5/openpyxl/worksheet/_reader.py` |
| cleanup | 61 | 20 | 1 | `openpyxl-3.1.5/openpyxl/worksheet/_writer.py` |
| guards | 520 | 95 | 8 | `openpyxl-3.1.5/openpyxl/worksheet/worksheet.py` |
| danger | 219 | 60 | 3 | `openpyxl-3.1.5/openpyxl/workbook/workbook.py` |
| concurrency | 47 | 25 | 1 | `openpyxl-3.1.5/openpyxl/utils/dataframe.py` |
| connectivity | 1270 | 160 | 17 | `openpyxl-3.1.5/openpyxl/worksheet/worksheet.py` |
| io | 45 | 16 | 0 | `openpyxl-3.1.5/openpyxl/reader/excel.py` |
| crypto | 1 | 1 | 0 | `openpyxl-3.1.5/openpyxl/chartsheet/protection.py` |
| ipc | 0 | 0 | 0 | - |
| time | 20 | 5 | 0 | `openpyxl-3.1.5/openpyxl/utils/datetime.py` |
| serialization | 0 | 0 | 0 | - |
| regex | 75 | 18 | 0 | `openpyxl-3.1.5/openpyxl/formula/tokenizer.py` |
| events | 25 | 2 | 0 | `openpyxl-3.1.5/openpyxl/worksheet/_writer.py` |
| tests | 0 | 0 | 0 | - |
| docs | 514 | 112 | 7 | `openpyxl-3.1.5/openpyxl/worksheet/worksheet.py` |
| debt | 21 | 9 | 0 | `openpyxl-3.1.5/openpyxl/drawing/geometry.py` |
| mutation | 16505 | 164 | 162 | `openpyxl-3.1.5/openpyxl/pivot/table.py` |
| dead_code | 12 | 5 | 0 | `openpyxl-3.1.5/openpyxl/packaging/interface.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 3 | 2 | 0 | `openpyxl-3.1.5/openpyxl/utils/dataframe.py` |
| ui | 1 | 1 | 0 | `openpyxl-3.1.5/openpyxl/formula/tokenizer.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.3333**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `openpyxl-3.1.5/openpyxl/reader/excel.py` (Hits: 13)
- `openpyxl-3.1.5/openpyxl/cell/_writer.py` (Hits: 6)
- `openpyxl-3.1.5/openpyxl/worksheet/_writer.py` (Hits: 5)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **base.py** (`openpyxl-3.1.5/openpyxl/descriptors/base.py`) — 102 inbound connections
2. **serialisable.py** (`openpyxl-3.1.5/openpyxl/descriptors/serialisable.py`) — 102 inbound connections
3. **__init__.py** (`openpyxl-3.1.5/openpyxl/descriptors/__init__.py`) — 101 inbound connections
4. **excel.py** (`openpyxl-3.1.5/openpyxl/descriptors/excel.py`) — 62 inbound connections
5. **sequence.py** (`openpyxl-3.1.5/openpyxl/descriptors/sequence.py`) — 60 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **workbook.py** (`openpyxl-3.1.5/openpyxl/workbook/workbook.py`) — 31 outbound dependencies
2. **_reader.py** (`openpyxl-3.1.5/openpyxl/worksheet/_reader.py`) — 30 outbound dependencies
3. **worksheet.py** (`openpyxl-3.1.5/openpyxl/worksheet/worksheet.py`) — 26 outbound dependencies
4. **excel.py** (`openpyxl-3.1.5/openpyxl/reader/excel.py`) — 24 outbound dependencies
5. **plotarea.py** (`openpyxl-3.1.5/openpyxl/chart/plotarea.py`) — 19 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `to_tree` **(Many-Argument Workhorses)** (@ `openpyxl-3.1.5/openpyxl/descriptors/serialisable.py`) -> Impact: **49.6** | LOC: 52
- `__new__` **(Defensive Guards)** (@ `openpyxl-3.1.5/openpyxl/descriptors/__init__.py`) -> Impact: **39.8** | LOC: 36
- `from_tree` **(Defensive Guards)** (@ `openpyxl-3.1.5/openpyxl/descriptors/serialisable.py`) -> Impact: **39.2** | LOC: 57
  * *Intent:* """ Create object from XML """
- `parse_cell` **(Many-Argument Workhorses)** (@ `openpyxl-3.1.5/openpyxl/worksheet/_reader.py`) -> Impact: **37.4** | LOC: 56
- `_cells_by_row` **(Many-Argument Workhorses)** (@ `openpyxl-3.1.5/openpyxl/worksheet/_read_only.py`) -> Impact: **36.5** | LOC: 43
  * *Intent:* """ The source worksheet file may have columns or rows missing. Missing cells will be created. """
- `lxml_write_cell` **(Many-Argument Workhorses)** (@ `openpyxl-3.1.5/openpyxl/cell/_writer.py`) -> Impact: **35.6** | LOC: 42
- `etree_write_cell` **(Many-Argument Workhorses)** (@ `openpyxl-3.1.5/openpyxl/cell/_writer.py`) -> Impact: **31.2** | LOC: 42
- `__init__` **(Many-Argument Workhorses)** (@ `openpyxl-3.1.5/openpyxl/styles/fonts.py`) -> Impact: **29.6** | LOC: 30
- `read_worksheets` **(Compute Cores)** (@ `openpyxl-3.1.5/openpyxl/reader/excel.py`) -> Impact: **29.1** | LOC: 72
- `dataframe_to_rows` **(Many-Argument Workhorses)** (@ `openpyxl-3.1.5/openpyxl/utils/dataframe.py`) -> Impact: **27.9** | LOC: 38
  * *Intent:* """ Convert a Pandas dataframe into something suitable for passing into a worksheet. If index is True then the index will be included, starting one ro...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `openpyxl-3.1.5/openpyxl/worksheet` | 27 | 4786.8 | 34.4% | 6.02% |
| `openpyxl-3.1.5/openpyxl/drawing` | 16 | 2607.86 | 34.79% | 5.15% |
| `openpyxl-3.1.5/openpyxl/chart` | 31 | 2189.62 | 24.04% | 0.0% |
| `openpyxl-3.1.5/openpyxl/styles` | 16 | 1835.22 | 39.92% | 0.0% |
| `openpyxl-3.1.5/openpyxl/pivot` | 5 | 1708.76 | 31.01% | 15.24% |
| `openpyxl-3.1.5/openpyxl/workbook` | 12 | 1264.72 | 17.76% | 0.0% |
| `openpyxl-3.1.5/openpyxl/descriptors` | 9 | 1048.98 | 49.02% | 4.19% |
| `openpyxl-3.1.5/openpyxl/cell` | 6 | 872.14 | 51.14% | 0.0% |
| `openpyxl-3.1.5/openpyxl/packaging` | 8 | 787.12 | 27.47% | 12.5% |
| `openpyxl-3.1.5/openpyxl/utils` | 11 | 760.38 | 26.76% | 12.17% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `openpyxl-3.1.5/openpyxl/packaging/interface.py` -> **99.9925%** Exposure
- `openpyxl-3.1.5/openpyxl/utils/inference.py` -> **97.0688%** Exposure
- `openpyxl-3.1.5/openpyxl/worksheet/page.py` -> **80.3174%** Exposure
- `openpyxl-3.1.5/openpyxl/pivot/fields.py` -> **76.1878%** Exposure
- `openpyxl-3.1.5/openpyxl/worksheet/filters.py` -> **59.6324%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `openpyxl-3.1.5/openpyxl/cell/_writer.py` -> **100.0%** Exposure
- `openpyxl-3.1.5/openpyxl/cell/cell.py` -> **100.0%** Exposure
- `openpyxl-3.1.5/openpyxl/cell/rich_text.py` -> **100.0%** Exposure
- `openpyxl-3.1.5/openpyxl/cell/text.py` -> **100.0%** Exposure
- `openpyxl-3.1.5/openpyxl/chart/_3d.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `openpyxl-3.1.5/openpyxl/packaging/interface.py` -> **6** Orphaned Functions | **0** Duplicates
- `openpyxl-3.1.5/openpyxl/drawing/geometry.py` -> **0** Orphaned Functions | **4** Duplicates
- `openpyxl-3.1.5/openpyxl/pivot/fields.py` -> **0** Orphaned Functions | **4** Duplicates
- `openpyxl-3.1.5/openpyxl/worksheet/filters.py` -> **0** Orphaned Functions | **4** Duplicates
- `openpyxl-3.1.5/openpyxl/utils/inference.py` -> **3** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `724` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `openpyxl-3.1.5/openpyxl/pivot/table.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.239)
- **Top Global Matches:** file_cluster_15: 6.239, file_cluster_16: 7.295, file_cluster_13: 8.021
- **Magnitude:** 833.56 | **LOC:** 1262 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 2.268; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.7%), Complexity Load (formerly Cognitive Load) (75.9%)
- **Documentation Coverage:** 81.6327% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 18.1)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 12.4)
  * `by_priority` **(Compute Cores)** (Impact: 7.9)
    * *Intent:* """ Return a dictionary of format objects keyed by (field id and format property). This can be used ...
  * `_write_rels` **(Stateful Encapsulated Methods)** (Impact: 6.8)
    * *Intent:* """ Write the relevant child objects and add links """
  * `__init__` **(Many-Argument Workhorses)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 630
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 107`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 600`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.268
  * `Betweenness (structural):` 0.005561 | `Closeness (structural):` 0.186974
  * `Imports (Out-Degree: 10):` .fields, collections, openpyxl.descriptors, openpyxl.descriptors.excel, openpyxl.descriptors.sequence, openpyxl.descriptors.serialisable, openpyxl.packaging.relationship, openpyxl.worksheet.filters...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/worksheet/worksheet.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.795)
- **Top Global Matches:** file_cluster_12: 6.795, file_cluster_16: 8.042, file_cluster_15: 8.571
- **Magnitude:** 799.64 | **LOC:** 908 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **26**; blast radius 4.809; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.3%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 26.1682% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `append` **(Stateful Encapsulated Methods)** (Impact: 23.1)
    * *Intent:* """Appends a group of values at the bottom of the current sheet. * If it's a list: all values are ad...
  * `move_range` **(Many-Argument Workhorses)** (Impact: 21.0)
    * *Intent:* """ Move a cell range by the number of rows and/or columns: down if rows > 0 and up if rows < 0 righ...
  * `_move_cells` **(Stateful Encapsulated Methods)** (Impact: 20.9)
    * *Intent:* """ Move either rows or columns around by the offset """
  * `iter_rows` **(Many-Argument Workhorses)** (Impact: 20.4)
    * *Intent:* """ Produces cells from the worksheet, by row. Specify the iteration range using indices of rows and...
  * `iter_cols` **(Many-Argument Workhorses)** (Impact: 20.3)
    * *Intent:* """ Produces cells from the worksheet, by column. Specify the iteration range using indices of rows ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 98 instances
* *State Mutation (weighted view):* 377
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 159`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 181`
* *Architecture:* Public / Exported Surface `api: 48`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 46`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.809
  * `Betweenness (structural):` 0.023709 | `Closeness (structural):` 0.165325
  * `Imports (Out-Degree: 24):` .cell_range, .datavalidation, .dimensions, .filters, .formula, .merge, .page, .pagebreak...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/pivot/cache.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.449)
- **Top Global Matches:** file_cluster_15: 6.449, file_cluster_16: 7.324, file_cluster_2: 7.962
- **Magnitude:** 604.6 | **LOC:** 966 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 1.983; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.1%), Guard Balance (formerly Safety Score) (75.2%)
- **Documentation Coverage:** 94.5946% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 8.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 7.8)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 6.2)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 5.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 446
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* State Mutation `state_mutation: 442`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.983
  * `Betweenness (structural):` 0.000101 | `Closeness (structural):` 0.150192
  * `Imports (Out-Degree: 11):` .fields, .table, openpyxl.descriptors, openpyxl.descriptors.excel, openpyxl.descriptors.nested, openpyxl.descriptors.sequence, openpyxl.descriptors.serialisable, openpyxl.packaging.relationship...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/worksheet/_reader.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.277)
- **Top Global Matches:** file_cluster_12: 7.277, file_cluster_4: 8.908, file_cluster_15: 9.415
- **Magnitude:** 546.4 | **LOC:** 473 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **30**; blast radius 2.448; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.6%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (62.8%)
- **Documentation Coverage:** 85.1852% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_cell` **(Many-Argument Workhorses)** (Impact: 37.4)
  * `parse_row` **(Type Conversions)** (Impact: 16.7)
  * `parse_formula` **(Compute Cores)** (Impact: 13.4)
    * *Intent:* """ possible formulae types: shared, array, datatable """
  * `bind_hyperlinks` **(Defensive Guards)** (Impact: 12.2)
  * `parse` **(I/O & Config Routines)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 88 instances
* *State Mutation (weighted view):* 338
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 162`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.448
  * `Betweenness (structural):` 0.071609 | `Closeness (structural):` 0.188902
  * `Imports (Out-Degree: 28):` .datavalidation, .dimensions, .filters, .formula, .header_footer, .hyperlink, .merge, .page...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/drawing/text.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.503)
- **Top Global Matches:** file_cluster_15: 5.503, file_cluster_2: 7.15, file_cluster_11: 7.654
- **Magnitude:** 442.22 | **LOC:** 718 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 2.876; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 10.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 8.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 7.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 6.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 339
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* State Mutation `state_mutation: 325`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 11`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.876
  * `Betweenness (structural):` 0.000693 | `Closeness (structural):` 0.127394
  * `Imports (Out-Degree: 11):` .colors, .effect, .fill, .geometry, openpyxl.descriptors, openpyxl.descriptors.excel, openpyxl.descriptors.nested, openpyxl.descriptors.serialisable...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/formula/tokenizer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.399)
- **Top Global Matches:** file_cluster_12: 6.399, file_cluster_16: 7.886, file_cluster_15: 8.061
- **Magnitude:** 391.1 | **LOC:** 447 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 4.475; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.1%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 13.7931% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse_operator` **(Stateful Encapsulated Methods)** (Impact: 20.2)
    * *Intent:* """ Consume the characters constituting an operator. Returns the number of characters consumed. (Doe...
  * `_parse` **(Stateful Encapsulated Methods)** (Impact: 17.5)
    * *Intent:* """Populate self.items with the tokens from the formula."""
  * `make_subexp` **(Defensive Guards)** (Impact: 13.0)
    * *Intent:* """ Create a subexpression token. `value`: The value of the token `func`: If True, force the token t...
  * `_parse_separator` **(Stateful Encapsulated Methods)** (Impact: 9.7)
    * *Intent:* """ Consumes a ; or , character. Returns the number of characters consumed. (Does not update self.of...
  * `make_operand` **(Defensive Guards)** (Impact: 9.4)
    * *Intent:* """Create an operand token."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 68 instances
* *State Mutation (weighted view):* 236
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 100`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 21`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.475
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.140962
  * `Imports (Out-Degree: 0):` re
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/drawing/spreadsheet_drawing.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.313)
- **Top Global Matches:** file_cluster_12: 6.313, file_cluster_16: 8.116, file_cluster_15: 8.951
- **Magnitude:** 374.74 | **LOC:** 383 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **17**; blast radius 4.472; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (50.6%)
- **Documentation Coverage:** 62.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_write` **(Stateful Encapsulated Methods)** (Impact: 18.6)
    * *Intent:* """ create required structure and the serialise """
  * `_blip_rels` **(Stateful Encapsulated Methods)** (Impact: 12.2)
    * *Intent:* """ Get relationship information for each blip and bind anchor to it Images that are not part of the...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 8.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 7.3)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 57 instances
* *State Mutation (weighted view):* 261
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 147`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.472
  * `Betweenness (structural):` 0.10872 | `Closeness (structural):` 0.195973
  * `Imports (Out-Degree: 20):` .connector, .fill, .geometry, .graphic, .picture, .relation, .xdr, openpyxl.chart._chart...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/worksheet/filters.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.654)
- **Top Global Matches:** file_cluster_15: 5.654, file_cluster_16: 6.24, file_cluster_13: 7.431
- **Magnitude:** 342.52 | **LOC:** 487 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 2.43; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.8%), Complexity Load (formerly Cognitive Load) (66.8%)
- **Documentation Coverage:** 77.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 20.1)
  * `to_tree` **(Parameter Forwarders)** (Impact: 7.0)
  * `_guess_operator` **(Stateful Encapsulated Methods)** (Impact: 4.9)
  * `convert` **(Type Conversions)** (Impact: 4.8)
    * *Intent:* """Convert to more specific filter"""
  * `_get_subtype` **(Stateful Encapsulated Methods)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 214
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* State Mutation `state_mutation: 164`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.43
  * `Betweenness (structural):` 0.00051 | `Closeness (structural):` 0.164829
  * `Imports (Out-Degree: 7):` openpyxl.descriptors, openpyxl.descriptors.excel, openpyxl.descriptors.sequence, openpyxl.descriptors.serialisable, openpyxl.utils, re
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/descriptors/serialisable.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.62)
- **Top Global Matches:** file_cluster_6: 7.62, file_cluster_8: 12.743, file_cluster_4: 13.981
- **Magnitude:** 340.26 | **LOC:** 241 | **CtrlFlow:** 36.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **102** in-repo importer(s); it depends on **8**; blast radius 40.068; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (87.1%), Complexity Load (formerly Cognitive Load) (86.4%), Guard Balance (formerly Safety Score) (84.1%)
- **Documentation Coverage:** 92.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `to_tree` **(Many-Argument Workhorses)** (Impact: 49.6)
  * `from_tree` **(Defensive Guards)** (Impact: 39.2)
    * *Intent:* """ Create object from XML """
  * `__add__` **(Compute Cores)** (Impact: 16.3)
  * `__iter__` **(Compute Cores)** (Impact: 11.9)
  * `__eq__` **(Type Conversions)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 58 instances
* *State Mutation (weighted view):* 182
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 66`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 40.068
  * `Betweenness (structural):` 0.014719 | `Closeness (structural):` 0.526033
  * `Imports (Out-Degree: 6):` .Descriptor, .MetaSerialisable, .namespace, .sequence, copy, keyword, openpyxl.compat, openpyxl.xml.functions
  * `Imported By (In-Degree: 102):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/worksheet/cell_range.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.168)
- **Top Global Matches:** file_cluster_15: 6.168, file_cluster_13: 7.551, file_cluster_16: 7.78
- **Magnitude:** 335.06 | **LOC:** 513 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **7**; blast radius 3.563; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (70.4%), Guard Balance (formerly Safety Score) (69.2%)
- **Documentation Coverage:** 32.3944% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 18.0)
  * `__ne__` **(Defensive Guards)** (Impact: 7.9)
    * *Intent:* """ Test whether the ranges are not equal. :type other: openpyxl.worksheet.cell_range.CellRange :par...
  * `isdisjoint` **(Compute Cores)** (Impact: 7.8)
    * *Intent:* """ Return ``True`` if this range has no cell in common with *other*. Ranges are disjoint if and onl...
  * `_check_title` **(Stateful Encapsulated Methods)** (Impact: 7.5)
    * *Intent:* """ Check whether comparisons between ranges are possible. Cannot compare ranges from different work...
  * `add` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* """ Add a cell coordinate or CellRange """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 128
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 62`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 27`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.563
  * `Betweenness (structural):` 0.00064 | `Closeness (structural):` 0.167338
  * `Imports (Out-Degree: 6):` copy, itertools, openpyxl.descriptors, openpyxl.descriptors.sequence, openpyxl.descriptors.serialisable, openpyxl.utils, operator
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/worksheet/_writer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.888)
- **Top Global Matches:** file_cluster_12: 5.888, file_cluster_15: 7.923, file_cluster_16: 9.113
- **Magnitude:** 332.58 | **LOC:** 391 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **17**; blast radius 2.256; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.3%), Connectivity (formerly Api Exposure) (69.2%)
- **Documentation Coverage:** 69.5652% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write_row` **(Many-Argument Workhorses)** (Impact: 14.3)
  * `write_tables` **(Defensive Guards)** (Impact: 11.0)
  * `get_stream` **(Defensive Guards)** (Impact: 7.8)
  * `write_formatting` **(Compute Cores)** (Impact: 7.5)
  * `write_hyperlinks` **(Compute Cores)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 160
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 62`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 35`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.256
  * `Betweenness (structural):` 0.007747 | `Closeness (structural):` 0.128586
  * `Imports (Out-Degree: 12):` .dimensions, .hyperlink, .merge, .related, .table, atexit, collections, io...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/reader/excel.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.703)
- **Top Global Matches:** file_cluster_4: 6.703, file_cluster_12: 10.215, file_cluster_15: 10.699
- **Magnitude:** 325.52 | **LOC:** 350 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **24**; blast radius 7.647; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (54.4%)
- **Documentation Coverage:** 95.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_worksheets` **(Compute Cores)** (Impact: 29.1)
  * `_validate_archive` **(Stateful Encapsulated Methods)** (Impact: 10.0)
    * *Intent:* """ Does a first check whether filename is a string or a file-like object. If it is a string represe...
  * `read_chartsheet` **(Many-Argument Workhorses)** (Impact: 9.0)
  * `_find_workbook_part` **(Stateful Encapsulated Methods)** (Impact: 7.8)
  * `read_workbook` **(Compute Cores)** (Impact: 6.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 62 instances
* *State Mutation (weighted view):* 219
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 95`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 12`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.647
  * `Betweenness (structural):` 0.470214 | `Closeness (structural):` 0.242695
  * `Imports (Out-Degree: 22):` ..tests, .drawings, .strings, .workbook, io, openpyxl.cell, openpyxl.chartsheet, openpyxl.comments.comment_sheet...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/workbook/workbook.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.019)
- **Top Global Matches:** file_cluster_12: 8.019, file_cluster_5: 10.005, file_cluster_15: 10.472
- **Magnitude:** 307.04 | **LOC:** 439 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **31**; blast radius 8.918; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 34.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_add_sheet` **(Stateful Encapsulated Methods)** (Impact: 10.7)
    * *Intent:* """Add an worksheet (at an optional index)."""
  * `active` **(Stateful Encapsulated Methods)** (Impact: 9.6)
    * *Intent:* """Set the active sheet"""
  * `_duplicate_name` **(Stateful Encapsulated Methods)** (Impact: 9.3)
    * *Intent:* """ Check for duplicate name in defined name list and table list of each worksheet. Names are not ca...
  * `mime_type` **(Compute Cores)** (Impact: 9.0)
    * *Intent:* """ The mime type is determined by whether a workbook is a template or not and whether it contains m...
  * `create_sheet` **(Compute Cores)** (Impact: 8.9)
    * *Intent:* """Create a worksheet (at an optional index). :param title: optional title of the sheet :type title:...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 122
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 129`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 68`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 26`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.918
  * `Betweenness (structural):` 0.090306 | `Closeness (structural):` 0.188255
  * `Imports (Out-Degree: 32):` .child, .defined_name, .properties, .protection, .views, copy, openpyxl.chartsheet, openpyxl.compat...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/styles/stylesheet.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.61)
- **Top Global Matches:** file_cluster_16: 7.61, file_cluster_12: 7.733, file_cluster_15: 8.647
- **Magnitude:** 296.92 | **LOC:** 275 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **18**; blast radius 2.26; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.5%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 62.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 20.0)
  * `_normalise_numbers` **(Stateful Encapsulated Methods)** (Impact: 12.6)
    * *Intent:* """ Rebase custom numFmtIds with a floor of 164 when reading stylesheet And index datetime formats "...
  * `apply_stylesheet` **(Many-Argument Workhorses)** (Impact: 12.5)
    * *Intent:* """ Add styles to workbook if present """
  * `_expand_named_style` **(Stateful Encapsulated Methods)** (Impact: 11.8)
    * *Intent:* """ Expand a named style reference element to a named style object by binding the relevant objects f...
  * `write_stylesheet` **(Compute Cores)** (Impact: 8.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 204
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 92`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 7`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.26
  * `Betweenness (structural):` 0.016478 | `Closeness (structural):` 0.188578
  * `Imports (Out-Degree: 18):` .borders, .builtins, .cell_style, .colors, .differential, .fills, .fonts, .named_styles...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/drawing/geometry.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.048)
- **Top Global Matches:** file_cluster_15: 5.048, file_cluster_2: 6.336, file_cluster_11: 6.973
- **Magnitude:** 296.5 | **LOC:** 585 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **6**; blast radius 5.373; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (74.0%), Guard Balance (formerly Safety Score) (69.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 4.3)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.8)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.8)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* State Mutation `state_mutation: 191`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.373
  * `Betweenness (structural):` 0.008676 | `Closeness (structural):` 0.181122
  * `Imports (Out-Degree: 7):` .line, openpyxl.descriptors, openpyxl.descriptors.excel, openpyxl.descriptors.serialisable, openpyxl.styles.colors, openpyxl.xml.constants
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/worksheet/table.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.008)
- **Top Global Matches:** file_cluster_15: 6.008, file_cluster_16: 7.142, file_cluster_13: 7.637
- **Magnitude:** 288.08 | **LOC:** 386 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **10**; blast radius 2.514; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.9%), Connectivity (formerly Api Exposure) (67.0%)
- **Documentation Coverage:** 82.3529% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 13.6)
  * `get` **(Compute Cores)** (Impact: 8.3)
  * `_initialise_columns` **(Stateful Encapsulated Methods)** (Impact: 6.3)
    * *Intent:* """ Create a list of table columns from a cell range Always set a ref if we have headers (the defaul...
  * `__set__` **(Compute Cores)** (Impact: 6.2)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 5.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 183
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 141`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.514
  * `Betweenness (structural):` 0.008991 | `Closeness (structural):` 0.19738
  * `Imports (Out-Degree: 12):` .filters, .related, openpyxl.descriptors, openpyxl.descriptors.excel, openpyxl.descriptors.sequence, openpyxl.descriptors.serialisable, openpyxl.utils, openpyxl.utils.escape...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/worksheet/dimensions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.834)
- **Top Global Matches:** file_cluster_15: 5.834, file_cluster_13: 7.443, file_cluster_16: 8.085
- **Magnitude:** 284.38 | **LOC:** 307 | **CtrlFlow:** 9.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 2.288; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.2%), Connectivity (formerly Api Exposure) (69.1%)
- **Documentation Coverage:** 65.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 23.4)
  * `group` **(Many-Argument Workhorses)** (Impact: 18.4)
    * *Intent:* """allow grouping a range of consecutive rows or columns together :param start: first row or column ...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 17.4)
  * `to_tree` **(Compute Cores)** (Impact: 8.1)
  * `__iter__` **(Compute Cores)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 158
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 88`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.288
  * `Betweenness (structural):` 0.008475 | `Closeness (structural):` 0.162634
  * `Imports (Out-Degree: 11):` copy, openpyxl.compat, openpyxl.descriptors, openpyxl.descriptors.serialisable, openpyxl.styles.styleable, openpyxl.utils, openpyxl.utils.bound_dictionary, openpyxl.utils.units...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/chart/axis.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.365)
- **Top Global Matches:** file_cluster_15: 5.365, file_cluster_2: 6.866, file_cluster_11: 7.426
- **Magnitude:** 268.74 | **LOC:** 402 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **10**; blast radius 3.142; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (77.0%), Complexity Load (formerly Cognitive Load) (75.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 10.3)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 4.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 4.1)
  * `from_tree` **(Parameter Forwarders)** (Impact: 3.9)
    * *Intent:* """ Special case value axes with no gridlines """
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 213
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* State Mutation `state_mutation: 191`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.142
  * `Betweenness (structural):` 0.002308 | `Closeness (structural):` 0.117836
  * `Imports (Out-Degree: 11):` .descriptors, .layout, .shapes, .text, .title, openpyxl.descriptors, openpyxl.descriptors.excel, openpyxl.descriptors.nested...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/cell/cell.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.865)
- **Top Global Matches:** file_cluster_15: 6.865, file_cluster_13: 7.286, file_cluster_16: 7.691
- **Magnitude:** 263.3 | **LOC:** 333 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **11**; blast radius 3.962; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 37.2093% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_bind_value` **(Stateful Encapsulated Methods)** (Impact: 20.5)
    * *Intent:* """Given a value, infer the correct data type"""
  * `hyperlink` **(Stateful Encapsulated Methods)** (Impact: 11.1)
    * *Intent:* """Set value and display for hyperlinks in a cell. Automatically sets the `value` of the cell with l...
  * `get_type` **(Defensive Guards)** (Impact: 11.0)
  * `comment` **(Stateful Encapsulated Methods)** (Impact: 9.3)
    * *Intent:* """ Assign a comment to a cell """
  * `check_string` **(Type Conversions)** (Impact: 7.6)
    * *Intent:* """Check string coding, length, and line break character"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 66`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.962
  * `Betweenness (structural):` 0.013921 | `Closeness (structural):` 0.166074
  * `Imports (Out-Degree: 11):` copy, datetime, openpyxl.cell.rich_text, openpyxl.compat, openpyxl.styles, openpyxl.styles.styleable, openpyxl.utils, openpyxl.utils.exceptions...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/utils/cell.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.185)
- **Top Global Matches:** file_cluster_15: 7.185, file_cluster_12: 7.575, file_cluster_16: 8.841
- **Magnitude:** 258.12 | **LOC:** 241 | **CtrlFlow:** 31.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **5**; blast radius 14.129; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.5%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `range_boundaries` **(Compute Cores)** (Impact: 21.8)
    * *Intent:* """ Convert a range string into a tuple of boundaries: (min_col, min_row, max_col, max_row) Cell coo...
  * `absolute_coordinate` **(Compute Cores)** (Impact: 10.7)
    * *Intent:* """Convert a coordinate to an absolute coordinate string (B12 -> $B$12)"""
  * `get_column_letter` **(Compute Cores)** (Impact: 8.6)
    * *Intent:* """ Convert decimal column position to its ASCII (base 26) form. Because column indices are 1-based,...
  * `get_column_interval` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* """ Given the start and end columns, return all the columns in the series. The start and end columns...
  * `column_index_from_string` **(Defensive Guards)** (Impact: 6.8)
    * *Intent:* """ Convert ASCII column name (base 26) to decimal with 1-based index Characters represent descendin...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 159
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 57`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.129
  * `Betweenness (structural):` 0.00109 | `Closeness (structural):` 0.202477
  * `Imports (Out-Degree: 1):` .exceptions, functools, itertools, re, string
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/drawing/fill.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.52)
- **Top Global Matches:** file_cluster_15: 5.52, file_cluster_2: 7.0, file_cluster_11: 7.571
- **Magnitude:** 255.88 | **LOC:** 426 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **8**; blast radius 3.474; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (77.6%), Guard Balance (formerly Safety Score) (74.3%), Connectivity (formerly Api Exposure) (57.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 8.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 7.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 196
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* State Mutation `state_mutation: 186`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.474
  * `Betweenness (structural):` 0.004032 | `Closeness (structural):` 0.182323
  * `Imports (Out-Degree: 9):` .colors, .effect, openpyxl.descriptors, openpyxl.descriptors.excel, openpyxl.descriptors.nested, openpyxl.descriptors.sequence, openpyxl.descriptors.serialisable, openpyxl.xml.constants
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/drawing/colors.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.821)
- **Top Global Matches:** file_cluster_15: 5.821, file_cluster_2: 7.329, file_cluster_16: 7.849
- **Magnitude:** 254.24 | **LOC:** 436 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **6**; blast radius 3.908; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (77.2%), Guard Balance (formerly Safety Score) (72.4%), Connectivity (formerly Api Exposure) (51.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__set__` **(Defensive Guards)** (Impact: 10.3)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 8.8)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 8.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 5.3)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 196
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 188`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.908
  * `Betweenness (structural):` 0.000596 | `Closeness (structural):` 0.156166
  * `Imports (Out-Degree: 7):` openpyxl.descriptors, openpyxl.descriptors.excel, openpyxl.descriptors.nested, openpyxl.descriptors.serialisable, openpyxl.styles.colors, openpyxl.xml.constants
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/writer/excel.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.362)
- **Top Global Matches:** file_cluster_12: 6.362, file_cluster_7: 8.73, file_cluster_16: 8.742
- **Magnitude:** 250.86 | **LOC:** 296 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **15**; blast radius 2.056; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.4%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_write_worksheets` **(Stateful Encapsulated Methods)** (Impact: 17.9)
  * `_write_comment` **(Stateful Encapsulated Methods)** (Impact: 8.0)
  * `write_data` **(Compute Cores)** (Impact: 7.8)
  * `write_worksheet` **(Compute Cores)** (Impact: 7.7)
  * `_merge_vba` **(Stateful Encapsulated Methods)** (Impact: 6.4)
    * *Intent:* """ If workbook contains macros then extract associated files from cache of old file and add to arch...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 163
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 79`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 7`, Imports & Includes `import: 15`
* *Defense:* Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.056
  * `Betweenness (structural):` 0.019432 | `Closeness (structural):` 0.152062
  * `Imports (Out-Degree: 12):` .theme, datetime, openpyxl.comments.comment_sheet, openpyxl.drawing.spreadsheet_drawing, openpyxl.packaging.extended, openpyxl.packaging.manifest, openpyxl.packaging.relationship, openpyxl.styles.stylesheet...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/worksheet/header_footer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.239)
- **Top Global Matches:** file_cluster_12: 6.239, file_cluster_15: 6.746, file_cluster_16: 8.14
- **Magnitude:** 243.76 | **LOC:** 271 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **6**; blast radius 5.034; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.3%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 25.9)
  * `__init__` **(Compute Cores)** (Impact: 9.4)
  * `from_str` **(Type Conversions)** (Impact: 7.5)
    * *Intent:* """ Convert from miniformat to object """
  * `from_tree` **(Compute Cores)** (Impact: 7.4)
  * `__str__` **(Compute Cores)** (Impact: 7.1)
    * *Intent:* """ Pack parts into a single string """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 156
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 76`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.034
  * `Betweenness (structural):` 0.005077 | `Closeness (structural):` 0.165823
  * `Imports (Out-Degree: 5):` openpyxl.descriptors, openpyxl.descriptors.serialisable, openpyxl.utils.escape, openpyxl.xml.functions, re, warnings
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `openpyxl-3.1.5/openpyxl/descriptors/base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.318)
- **Top Global Matches:** file_cluster_12: 6.318, file_cluster_15: 6.804, file_cluster_16: 8.521
- **Magnitude:** 240.36 | **LOC:** 273 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **102** in-repo importer(s); it depends on **5**; blast radius 69.844; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.3%), Guard Balance (formerly Safety Score) (67.1%)
- **Documentation Coverage:** 97.0588% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__set__` **(Compute Cores)** (Impact: 14.6)
  * `__set__` **(Defensive Guards)** (Impact: 12.4)
  * `__set__` **(Compute Cores)** (Impact: 10.3)
  * `__set__` **(Compute Cores)** (Impact: 10.3)
  * `__set__` **(Compute Cores)** (Impact: 8.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 69.844
  * `Betweenness (structural):` 0.420022 | `Closeness (structural):` 0.555257
  * `Imports (Out-Degree: 3):` .namespace, datetime, openpyxl, openpyxl.utils.datetime, re
  * `Imported By (In-Degree: 102):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `openpyxl-3.1.5/setup.py` (PYTHON) | Magnitude: 25.0 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Variable Declarations (core_var_decl: 32), snake_case Names (design_snake_case: 30), State Mutation (state_mutation: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `openpyxl-3.1.5/openpyxl/pivot/record.py` (PYTHON) | Magnitude: 48.02 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Variable Declarations (core_var_decl: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 29), snake_case Names (design_snake_case: 29)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `openpyxl-3.1.5/openpyxl/chart/trendline.py` (PYTHON) | Magnitude: 53.16 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Variable Declarations (core_var_decl: 43), State Mutation (state_mutation: 41), camelCase Names (design_camel_case: 23)
- `openpyxl-3.1.5/openpyxl/cell/rich_text.py` (PYTHON) | Magnitude: 174.56 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 115), Structural Keywords (return/def/void/export) (structural_boundaries: 50), State Mutation (state_mutation: 34), Branches & Conditionals (branch: 28)
- `openpyxl-3.1.5/openpyxl/chart/bar_chart.py` (PYTHON) | Magnitude: 73.82 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), State Mutation (state_mutation: 59), Variable Declarations (core_var_decl: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 31)
- `openpyxl-3.1.5/openpyxl/chart/error_bar.py` (PYTHON) | Magnitude: 30.32 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Variable Declarations (core_var_decl: 24), State Mutation (state_mutation: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 14)
- `openpyxl-3.1.5/openpyxl/chart/plotarea.py` (PYTHON) | Magnitude: 128.88 | Delta: **0.152** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 108), State Mutation (state_mutation: 61), Variable Declarations (core_var_decl: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 48)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `openpyxl-3.1.5/openpyxl/drawing/drawing.py` (PYTHON) | Magnitude: 111.94 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), State Mutation (state_mutation: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Private Scope (private/static/_name) (encapsulation: 10)
- `openpyxl-3.1.5/openpyxl/styles/stylesheet.py` (PYTHON) | Magnitude: 296.92 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 177), State Mutation (state_mutation: 92), Structural Keywords (return/def/void/export) (structural_boundaries: 57), Variable Declarations (core_var_decl: 55)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `openpyxl-3.1.5/openpyxl/chart/__init__.py` (PYTHON) | Magnitude: 15.32 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 23), Imports & Includes (import: 11), Space Indentation (indent_spaces: 4)
- `openpyxl-3.1.5/openpyxl/styles/__init__.py` (PYTHON) | Magnitude: 14.16 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `openpyxl-3.1.5/openpyxl/chart/reader.py` (PYTHON) | Magnitude: 29.48 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), State Mutation (state_mutation: 16), Variable Declarations (core_var_decl: 3), snake_case Names (design_snake_case: 3)
- `openpyxl-3.1.5/openpyxl/packaging/extended.py` (PYTHON) | Magnitude: 77.92 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 95), State Mutation (state_mutation: 60), Variable Declarations (core_var_decl: 60), PascalCase Names (design_pascal_case: 54)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `openpyxl-3.1.5/openpyxl/__init__.py` -> **Severity: 50.533** (Bridge: 0.5259 * Flux: 96.0834%)
- `openpyxl-3.1.5/openpyxl/reader/excel.py` -> **Severity: 47.021** (Bridge: 0.4702 * Flux: 100.0%)
- `openpyxl-3.1.5/openpyxl/descriptors/base.py` -> **Severity: 42.002** (Bridge: 0.42 * Flux: 100.0%)
- `openpyxl-3.1.5/openpyxl/drawing/spreadsheet_drawing.py` -> **Severity: 10.872** (Bridge: 0.1087 * Flux: 100.0%)
- `openpyxl-3.1.5/openpyxl/xml/functions.py` -> **Severity: 9.493** (Bridge: 0.095 * Flux: 99.9763%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `openpyxl-3.1.5/openpyxl/descriptors/serialisable.py` -> **Severity: 44.218** (Embedded: 0.526 * Error Risk: 84.059%)
- `openpyxl-3.1.5/openpyxl/descriptors/__init__.py` -> **Severity: 42.489** (Embedded: 0.5311 * Error Risk: 80.0%)
- `openpyxl-3.1.5/openpyxl/descriptors/base.py` -> **Severity: 37.281** (Embedded: 0.5553 * Error Risk: 67.1418%)
- `openpyxl-3.1.5/openpyxl/descriptors/sequence.py` -> **Severity: 33.575** (Embedded: 0.4415 * Error Risk: 76.0433%)
- `openpyxl-3.1.5/openpyxl/xml/constants.py` -> **Severity: 30.188** (Embedded: 0.3831 * Error Risk: 78.7985%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `openpyxl-3.1.5/openpyxl/descriptors/base.py` -> **Severity: 6778.975** (Blast Radius: 69.844 * Doc Risk: 97.0588%)
- `openpyxl-3.1.5/openpyxl/descriptors/__init__.py` -> **Severity: 5370.9** (Blast Radius: 53.709 * Doc Risk: 100.0%)
- `openpyxl-3.1.5/openpyxl/descriptors/sequence.py` -> **Severity: 3906.32** (Blast Radius: 48.829 * Doc Risk: 80.0%)
- `openpyxl-3.1.5/openpyxl/descriptors/serialisable.py` -> **Severity: 3698.585** (Blast Radius: 40.068 * Doc Risk: 92.3077%)
- `openpyxl-3.1.5/openpyxl/xml/functions.py` -> **Severity: 2787.3** (Blast Radius: 27.873 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3227 call pairs -- scoped 49.6%, unique 0.0%, ambiguous 12.8%, external 37.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 3227 | 49.6% | 0.0% | 12.8% | 37.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 158 source files by call graph, 0 headers by include count, 29 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `openpyxl-3.1.5/openpyxl/descriptors/base.py` | 86 (+5 possible) | 2 | 0 |
| `openpyxl-3.1.5/openpyxl/worksheet/merge.py` | 45 | 83 | 74 |
| `openpyxl-3.1.5/openpyxl/worksheet/table.py` | 18 (+1 possible) | 22 | 18 |
| `openpyxl-3.1.5/openpyxl/utils/cell.py` | 17 | 35 | 49 |
| `openpyxl-3.1.5/openpyxl/compat/strings.py` | 14 | 19 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| defusedxml | 2 | 2 | 0 |
| lxml | 2 | 2 | 0 |
| numpy | 2 | 2 | 0 |
| Cython | 1 | 1 | 0 |
| PIL | 1 | 1 | 0 |
| et_xmlfile | 1 | 1 | 0 |
| pandas | 1 | 1 | 0 |
| setuptools | 1 | 1 | 0 |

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
