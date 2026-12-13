# ARCHITECTURAL_BRIEF: rich
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/Textualize/rich.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 442 analyzed artifact(s), 37563 LOC.
- **Load-bearing artifact:** `rich/console.py` -- 110 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `rich/console.py` -- pulls in 52 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `rich/console.py` at magnitude 2164.22 (structural weight, not risk).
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
| Total Artifacts | 553 |
| Analyzed Artifacts (Scanned) | 442 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 111 |
| Total LOC | 37563 |
| Volatility Index | 0.005 |
| % Scanned of codebase = | 79.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2993 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2285 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 12.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.5583 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 19 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 201 | 36400 | 45.5% |
| JSON | 179 | 834 | 40.5% |
| MARKDOWN | 42 | 0 | 9.5% |
| YAML | 9 | 178 | 2.0% |
| XML | 4 | 75 | 0.9% |
| PLAINTEXT | 3 | 0 | 0.7% |
| MAKEFILE | 2 | 24 | 0.5% |
| BATCH | 2 | 52 | 0.5% |

## 4.1 SOURCE ENCODINGS
All 442 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 57%, Declarative / Non-Code 12%, Large Core Modules (2) 10%, Large Core Modules (3) 6%, Parameter Forwarders Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 219 | 49.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Minified & Vendor Opaque Mass | 178 | 40.3% |
| Static: Literature & Documentation | 45 | 10.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 111*

**Composition by Extension & Reason:**
- `.rst`: 63x Excluded (Unsupported Extension: '.rst')
- `.png`: 16x Excluded (Explicitly Denied Extension: '.png')
- `.py`: 1x Excluded (Saturation: Line 94 exceeds 500 chars), 1x Excluded (Lexical Monotony: High structural repetition detected in 3611 LOC), 1x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.gif`: 5x Excluded (Explicitly Denied Extension: '.gif')
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.md`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 2386 LOC)
- `.ini`: 2x Excluded (Unsupported Extension: '.ini')
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ai`: 1x Excluded (Explicitly Denied Extension: '.ai')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.json`: 1x Excluded (Massive Static Asset Blob: 3288 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 77.5 | 8.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 89.0 | 26.6 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.9 | 1.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.1 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 94.4 | 10.2 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.7 | 0.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 18.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 33.4 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.1 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 3.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 26.5 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 310 | 62 | 1 | `tests/test_text.py` |
| cleanup | 265 | 59 | 1 | `examples/table_movie.py` |
| guards | 1912 | 143 | 9 | `tests/test_text.py` |
| danger | 482 | 80 | 2 | `rich/console.py` |
| concurrency | 399 | 62 | 2 | `rich/segment.py` |
| connectivity | 1746 | 155 | 8 | `tests/test_console.py` |
| io | 155 | 34 | 0 | `tests/test_win32_console.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 9 | 2 | 0 | `tests/test_console.py` |
| time | 28 | 15 | 0 | `examples/print_calendar.py` |
| serialization | 6 | 5 | 0 | `tests/test_highlighter.py` |
| regex | 48 | 14 | 0 | `tests/test_markup.py` |
| events | 29 | 5 | 0 | `rich/logging.py` |
| tests | 855 | 60 | 2 | `tests/test_console.py` |
| docs | 889 | 118 | 4 | `rich/console.py` |
| debt | 562 | 115 | 3 | `tests/test_console.py` |
| mutation | 11190 | 196 | 58 | `rich/console.py` |
| dead_code | 663 | 62 | 2 | `tests/test_console.py` |
| credential | 5 | 4 | 0 | `tests/test_text.py` |
| threat | 1 | 1 | 0 | `tests/test_cells.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 165 | 32 | 0 | `tests/test_markup.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/test_win32_console.py` (Hits: 27)
- `rich/console.py` (Hits: 16)
- `tests/test_progress.py` (Hits: 16)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **console.py** (`rich/console.py`) — 110 inbound connections
2. **text.py** (`rich/text.py`) — 55 inbound connections
3. **style.py** (`rich/style.py`) — 45 inbound connections
4. **cells.py** (`rich/cells.py`) — 34 inbound connections
5. **segment.py** (`rich/segment.py`) — 30 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **console.py** (`rich/console.py`) — 52 outbound dependencies
2. **progress.py** (`rich/progress.py`) — 32 outbound dependencies
3. **syntax.py** (`rich/syntax.py`) — 27 outbound dependencies
4. **live.py** (`rich/live.py`) — 26 outbound dependencies
5. **pretty.py** (`rich/pretty.py`) — 25 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Stateful Encapsulated Methods)** (@ `rich/style.py`) -> Impact: **221.7** | LOC: 75
- `__init__` **(Stateful Encapsulated Methods)** (@ `rich/console.py`) -> Impact: **198.4** | LOC: 133
- `traverse` **(Many-Argument Workhorses)** (@ `rich/pretty.py`) -> Impact: **180.3** | LOC: 296
- `_traverse` **(Many-Argument Workhorses)** (@ `rich/pretty.py`) -> Impact: **152.6** | LOC: 252
  * *Intent:* """Walk the object depth first."""
- `extract` **(Many-Argument Workhorses)** (@ `rich/traceback.py`) -> Impact: **151.6** | LOC: 192
- `_render` **(Many-Argument Workhorses)** (@ `rich/table.py`) -> Impact: **136.5** | LOC: 181
- `export_svg` **(Many-Argument Workhorses)** (@ `rich/console.py`) -> Impact: **108.7** | LOC: 250
- `print` **(Many-Argument Workhorses)** (@ `rich/console.py`) -> Impact: **87.6** | LOC: 102
- `__rich_console__` **(Many-Argument Workhorses)** (@ `rich/markdown.py`) -> Impact: **77.9** | LOC: 118
- `__rich_console__` **(Many-Argument Workhorses)** (@ `rich/columns.py`) -> Impact: **73.5** | LOC: 110

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `rich` | 76 | 16609.44 | 32.82% | 2.45% |
| `tests` | 57 | 3814.36 | 4.57% | 0.0% |
| `examples` | 37 | 826.58 | 14.73% | 0.0% |
| `rich/_unicode_data` | 23 | 650.56 | 1.93% | 0.0% |
| `__monolith__` | 30 | 241.62 | 0.12% | 3.24% |
| `benchmarks/results/darrenburns-2022-mbp` | 177 | 190.68 | 0.0% | 0.0% |
| `benchmarks` | 3 | 154.7 | 6.02% | 33.29% |
| `.github/workflows` | 6 | 52.06 | 1.26% | 3.04% |
| `docs/source` | 1 | 28.5 | 0.0% | 0.0% |
| `.github` | 3 | 26.72 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `benchmarks/benchmarks.py` -> **99.8703%** Exposure
- `Makefile` -> **97.0688%** Exposure
- `rich/highlighter.py` -> **84.1131%** Exposure
- `rich/align.py` -> **39.1172%** Exposure
- `docs/Makefile` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `rich/_inspect.py` -> **100.0%** Exposure
- `rich/_log_render.py` -> **100.0%** Exposure
- `rich/_loop.py` -> **100.0%** Exposure
- `rich/_ratio.py` -> **100.0%** Exposure
- `rich/_unicode_data/__init__.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/test_console.py` -> **92** Orphaned Functions | **4** Duplicates
- `tests/test_text.py` -> **91** Orphaned Functions | **0** Duplicates
- `tests/test_pretty.py` -> **52** Orphaned Functions | **5** Duplicates
- `tests/test_progress.py` -> **37** Orphaned Functions | **0** Duplicates
- `tests/test_segment.py` -> **31** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `4` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `844` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `rich/console.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.126)
- **Top Global Matches:** file_cluster_5: 8.126, file_cluster_12: 8.723, file_cluster_4: 9.268
- **Magnitude:** 2164.22 | **LOC:** 2685 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **110** in-repo importer(s); it depends on **52**; blast radius 96.98; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.5%), Connectivity (formerly Api Exposure) (71.1%)
- **Documentation Coverage:** 46.0784% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 198.4)
  * `export_svg` **(Many-Argument Workhorses)** (Impact: 108.7)
  * `print` **(Many-Argument Workhorses)** (Impact: 87.6)
  * `_collect_renderables` **(Many-Argument Workhorses)** (Impact: 45.9)
  * `render_str` **(Many-Argument Workhorses)** (Impact: 44.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 251 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 866
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 239`, Structural Keywords (return/def/void/export) `structural_boundaries: 370`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 116`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, State Mutation `state_mutation: 364`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 96`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 54`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 116`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 96.98
  * `Betweenness (structural):` 0.034408 | `Closeness (structural):` 0.264129
  * `Imports (Out-Degree: 36):` ._emoji_replace, ._export_format, ._fileno, ._log_render, ._windows, .align, .color, .control...
  * `Imported By (In-Degree: 110):` (Excluded from Brief to save tokens)

### `rich/text.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.791)
- **Top Global Matches:** file_cluster_12: 7.791, file_cluster_5: 8.44, file_cluster_0: 8.838
- **Magnitude:** 1353.54 | **LOC:** 1364 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **55** in-repo importer(s); it depends on **21**; blast radius 30.766; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (85.6%), Guard Balance (formerly Safety Score) (81.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 46.4% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wrap` **(Many-Argument Workhorses)** (Impact: 42.1)
  * `divide` **(Many-Argument Workhorses)** (Impact: 35.1)
    * *Intent:* """Divide text into a number of lines at given offsets. Args: offsets (Iterable[int]): Offsets used ...
  * `render` **(Many-Argument Workhorses)** (Impact: 28.9)
    * *Intent:* """Render the text as Segments. Args: console (Console): Console instance. end (Optional[str], optio...
  * `split` **(Many-Argument Workhorses)** (Impact: 24.5)
  * `highlight_regex` **(Many-Argument Workhorses)** (Impact: 24.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 216 instances
* *State Mutation (weighted view):* 691
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 175`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 259`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 62`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 56`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 30.766
  * `Betweenness (structural):` 0.005478 | `Closeness (structural):` 0.197288
  * `Imports (Out-Degree: 15):` ._loop, ._pick, ._wrap, .align, .ansi, .cells, .console, .containers...
  * `Imported By (In-Degree: 55):` (Excluded from Brief to save tokens)

### `rich/progress.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.867)
- **Top Global Matches:** file_cluster_0: 7.867, file_cluster_5: 7.991, file_cluster_12: 8.419
- **Magnitude:** 1111.1 | **LOC:** 1717 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **32**; blast radius 4.372; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.4%), Guard Balance (formerly Safety Score) (69.2%)
- **Documentation Coverage:** 57.8947% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Many-Argument Workhorses)** (Impact: 47.3)
  * `open` **(Many-Argument Workhorses)** (Impact: 40.3)
  * `track` **(Many-Argument Workhorses)** (Impact: 27.7)
  * `reset` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `render` **(Compute Cores)** (Impact: 18.6)
    * *Intent:* """Show time remaining."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 123 instances
* *State Mutation (weighted view):* 450
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 108`, Structural Keywords (return/def/void/export) `structural_boundaries: 279`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 204`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 90`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 79`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.372
  * `Betweenness (structural):` 0.001564 | `Closeness (structural):` 0.018141
  * `Imports (Out-Degree: 14):` .console, .filesize, .get_console, .highlighter, .jupyter, .live, .panel, .progress_bar...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `rich/pretty.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.44)
- **Top Global Matches:** file_cluster_5: 9.44, file_cluster_12: 10.031, file_cluster_4: 10.363
- **Magnitude:** 962.82 | **LOC:** 1017 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **25**; blast radius 8.289; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.9%), Complexity Load (formerly Cognitive Load) (63.0%)
- **Documentation Coverage:** 56.9231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `traverse` **(Many-Argument Workhorses)** (Impact: 180.3)
  * `_traverse` **(Many-Argument Workhorses)** (Impact: 152.6)
    * *Intent:* """Walk the object depth first."""
  * `install` **(Many-Argument Workhorses)** (Impact: 25.0)
  * `_ipy_display_hook` **(Many-Argument Workhorses)** (Impact: 21.3)
  * `iter_tokens` **(Compute Cores)** (Impact: 18.0)
    * *Intent:* """Generate tokens for this node."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 105 instances
* *State Mutation (weighted view):* 352
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, State Mutation `state_mutation: 142`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 24`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.289
  * `Betweenness (structural):` 0.001552 | `Closeness (structural):` 0.153935
  * `Imports (Out-Degree: 11):` ._loop, ._pick, .abc, .cells, .console, .get_console, .highlighter, .jupyter...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `rich/table.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.482)
- **Top Global Matches:** file_cluster_4: 7.482, file_cluster_6: 9.582, file_cluster_12: 13.517
- **Magnitude:** 961.36 | **LOC:** 1016 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **28** in-repo importer(s); it depends on **19**; blast radius 11.904; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.7%), Connectivity (formerly Api Exposure) (51.9%)
- **Documentation Coverage:** 56.8627% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_render` **(Many-Argument Workhorses)** (Impact: 136.5)
  * `_calculate_column_widths` **(Many-Argument Workhorses)** (Impact: 61.2)
  * `_get_cells` **(Many-Argument Workhorses)** (Impact: 52.8)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 40.2)
  * `_collapse_widths` **(Stateful Encapsulated Methods)** (Impact: 33.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 119 instances
* *State Mutation (weighted view):* 421
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 123`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 183`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 43`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.904
  * `Betweenness (structural):` 0.003452 | `Closeness (structural):` 0.14092
  * `Imports (Out-Degree: 16):` ._loop, ._pick, ._ratio, ._timer, .align, .box, .console, .errors...
  * `Imported By (In-Degree: 28):` (Excluded from Brief to save tokens)

### `rich/style.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.268)
- **Top Global Matches:** file_cluster_5: 8.268, file_cluster_12: 9.466, file_cluster_4: 9.8
- **Magnitude:** 840.86 | **LOC:** 793 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **45** in-repo importer(s); it depends on **10**; blast radius 27.942; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.3%), Connectivity (formerly Api Exposure) (61.4%)
- **Documentation Coverage:** 29.2683% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 221.7)
  * `__str__` **(Compute Cores)** (Impact: 51.7)
    * *Intent:* """Re-generate style definition from attributes."""
  * `_make_ansi_codes` **(Stateful Encapsulated Methods)** (Impact: 28.1)
    * *Intent:* """Generate ANSI codes for this style. Args: color_system (ColorSystem): Color system. Returns: str:...
  * `parse` **(Defensive Guards)** (Impact: 24.0)
    * *Intent:* """Parse a style definition. Args: style_definition (str): A string containing a style. Raises: erro...
  * `get_html_style` **(Compute Cores)** (Impact: 22.5)
    * *Intent:* """Get a CSS style rule."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 77 instances
* *State Mutation (weighted view):* 304
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 150`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 36`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 27.942
  * `Betweenness (structural):` 0.001287 | `Closeness (structural):` 0.191808
  * `Imports (Out-Degree: 4):` .color, .errors, .repr, .terminal_theme, functools, operator, pickle, random...
  * `Imported By (In-Degree: 45):` (Excluded from Brief to save tokens)

### `rich/traceback.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.961)
- **Top Global Matches:** file_cluster_4: 8.961, file_cluster_6: 11.005, file_cluster_5: 13.059
- **Magnitude:** 694.7 | **LOC:** 925 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **25**; blast radius 6.55; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.2%), Connectivity (formerly Api Exposure) (50.8%)
- **Documentation Coverage:** 90.2439% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `extract` **(Many-Argument Workhorses)** (Impact: 151.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 45.2)
  * `install` **(Many-Argument Workhorses)** (Impact: 43.9)
  * `_render_stack` **(Many-Argument Workhorses)** (Impact: 42.8)
  * `__rich_console__` **(Many-Argument Workhorses)** (Impact: 31.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 58 instances
* *State Mutation (weighted view):* 229
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 113`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.55
  * `Betweenness (structural):` 0.001498 | `Closeness (structural):` 0.150111
  * `Imports (Out-Degree: 13):` ._loop, .columns, .console, .constrain, .highlighter, .panel, .pretty, .scope...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `rich/syntax.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.713)
- **Top Global Matches:** file_cluster_4: 6.713, file_cluster_12: 9.826, file_cluster_16: 10.23
- **Magnitude:** 672.92 | **LOC:** 986 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **27**; blast radius 5.022; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.2%), Complexity Load (formerly Cognitive Load) (39.0%)
- **Documentation Coverage:** 44.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_syntax` **(Many-Argument Workhorses)** (Impact: 70.8)
  * `highlight` **(Many-Argument Workhorses)** (Impact: 42.2)
  * `guess_lexer` **(Defensive Guards)** (Impact: 16.0)
    * *Intent:* """Guess the alias of the Pygments lexer to use based on a path and an optional string of code. If c...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 13.8)
  * `_apply_stylized_ranges` **(Stateful Encapsulated Methods)** (Impact: 13.7)
    * *Intent:* """ Apply stylized ranges to a text instance, using the given code to determine the right portion to...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 104 instances
* *State Mutation (weighted view):* 349
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 84`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 141`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 24`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 28`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.022
  * `Betweenness (structural):` 0.000407 | `Closeness (structural):` 0.125222
  * `Imports (Out-Degree: 11):` ._loop, .cells, .color, .console, .jupyter, .measure, .segment, .style...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `rich/segment.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.007)
- **Top Global Matches:** file_cluster_5: 8.007, file_cluster_0: 8.677, file_cluster_12: 8.834
- **Magnitude:** 659.0 | **LOC:** 784 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **13**; blast radius 20.19; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (81.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.7%)
- **Documentation Coverage:** 49.0196% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `divide` **(Many-Argument Workhorses)** (Impact: 31.4)
  * `adjust_line_length` **(Many-Argument Workhorses)** (Impact: 29.1)
  * `split_and_crop_lines` **(Many-Argument Workhorses)** (Impact: 28.7)
  * `_split_cells` **(Many-Argument Workhorses)** (Impact: 22.3)
    * *Intent:* """Split a segment in to two at a given cell position. Note that splitting a double-width character,...
  * `apply_style` **(Many-Argument Workhorses)** (Impact: 19.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 98 instances
* *State Mutation (weighted view):* 317
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 121`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 20.19
  * `Betweenness (structural):` 0.001822 | `Closeness (structural):` 0.172627
  * `Imports (Out-Degree: 6):` .cells, .console, .repr, .style, enum, functools, itertools, logging...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `rich/markdown.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.895)
- **Top Global Matches:** file_cluster_15: 6.895, file_cluster_12: 7.597, file_cluster_16: 8.483
- **Magnitude:** 601.02 | **LOC:** 794 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **22**; blast radius 1.631; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (71.4%), Guard Balance (formerly Safety Score) (68.2%)
- **Documentation Coverage:** 76.1364% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__rich_console__` **(Many-Argument Workhorses)** (Impact: 77.9)
  * `__rich_console__` **(Many-Argument Workhorses)** (Impact: 15.2)
  * `create` **(Defensive Guards)** (Impact: 12.8)
  * `__rich_console__` **(Compute Cores)** (Impact: 12.7)
  * `_flatten_tokens` **(Stateful Encapsulated Methods)** (Impact: 10.8)
    * *Intent:* """Flattens the token stream."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 59 instances
* *State Mutation (weighted view):* 251
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 160`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 133`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 51`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 29`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.631
  * `Betweenness (structural):` 0.000846 | `Closeness (structural):` 0.080964
  * `Imports (Out-Degree: 12):` ._loop, ._stack, .box, .console, .containers, .jupyter, .rule, .segment...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tests/test_console.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.296)
- **Top Global Matches:** file_cluster_12: 7.296, file_cluster_5: 9.188, file_cluster_7: 10.17
- **Magnitude:** 564.58 | **LOC:** 1130 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 0.943; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (44.9%), Complexity Load (formerly Cognitive Load) (32.7%), Connectivity (formerly Api Exposure) (13.3%)
- **Documentation Coverage:** 94.6188% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_size_can_fall_back_to_std_descriptors` **(Generic / Templated Code)** (Impact: 7.0)
  * `test_console_options_update` **(Defensive Guards)** (Impact: 6.1)
  * `test_brokenpipeerror` **(Annotated & Test Methods)** (Impact: 4.8)
    * *Intent:* """Test BrokenPipe works as expected."""
  * `test_tty_compatible` **(Defensive Guards)** (Impact: 4.2)
    * *Intent:* """Check TTY_COMPATIBLE environment var."""
  * `get_terminal_size_mock_impl` **(Generic / Templated Code)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 19 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 252
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 345`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 110`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 214`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 92`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 110`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 137`, Documentation Blocks `doc: 8`, Test Assertions `test: 117`, Resource Cleanup (close/free/dispose) `cleanup: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.943
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` datetime, io, os, pytest, rich, rich._null_file, rich.color, rich.console...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_text.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.165)
- **Top Global Matches:** file_cluster_11: 7.165, file_cluster_15: 7.907, file_cluster_13: 8.124
- **Magnitude:** 448.32 | **LOC:** 1130 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.943; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (29.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.9%), Connectivity (formerly Api Exposure) (12.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.5%)
- **Documentation Coverage:** 86.9565% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_highlight_regex` **(Defensive Guards)** (Impact: 4.3)
    * *Intent:* # As a string text = Text("peek-a-boo") count = text.highlight_regex(r"NEVER_MATCH", "red") assert c...
  * `test_divide` **(Defensive Guards)** (Impact: 3.1)
  * `test_highlight_regex_callable` **(Defensive Guards)** (Impact: 2.7)
  * `test_tabs_to_spaces_spans` **(Defensive Guards)** (Impact: 2.7)
  * `test_highlight_words` **(Defensive Guards)** (Impact: 2.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 352`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 92`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 202`, Unreferenced Definitions `unreferenced_by_name: 91`
* *Architecture:* Public / Exported Surface `api: 92`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 235`, Documentation Blocks `doc: 14`, Test Assertions `test: 100`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.943
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` io, pytest, re, rich.console, rich.measure, rich.style, rich.text, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_pretty.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.795)
- **Top Global Matches:** file_cluster_12: 7.795, file_cluster_11: 9.747, file_cluster_15: 9.886
- **Magnitude:** 382.72 | **LOC:** 760 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.943; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (47.4%), Complexity Load (formerly Cognitive Load) (30.5%), Connectivity (formerly Api Exposure) (12.5%)
- **Documentation Coverage:** 88.7218% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_attrs_broken_310` **(Annotated & Test Methods)** (Impact: 3.7)
  * `test_pretty_namedtuple` **(I/O & Config Routines)** (Impact: 2.2)
  * `test_reference_cycle_custom_repr` **(Defensive Guards)** (Impact: 2.2)
  * `test_deque` **(Defensive Guards)** (Impact: 2.2)
  * `test_ipy_display_hook__special_repr_raises_exception` **(Encapsulated Accessors)** (Impact: 2.1)
    * *Intent:* """ When an IPython special repr method raises an exception, we treat it as if it doesn't exist and ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 165
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 33`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 157`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 52`
* *Architecture:* Public / Exported Surface `api: 85`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 80`, Documentation Blocks `doc: 7`, Test Assertions `test: 60`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.943
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` array, attr, collections, dataclasses, io, pytest, rich.console, rich.measure...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rich/cells.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.731)
- **Top Global Matches:** file_cluster_9: 7.731, file_cluster_12: 9.871, file_cluster_15: 10.41
- **Magnitude:** 349.16 | **LOC:** 353 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **34** in-repo importer(s); it depends on **5**; blast radius 47.549; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Guard Balance (formerly Safety Score) (89.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 31.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `split_graphemes` **(Many-Argument Workhorses)** (Impact: 27.8)
  * `_cell_len` **(Stateful Encapsulated Methods)** (Impact: 21.4)
    * *Intent:* """Get the cell length of a string (length as it appears in the terminal). Args: text: String to mea...
  * `_split_text` **(Stateful Encapsulated Methods)** (Impact: 20.1)
  * `get_character_cell_size` **(Compute Cores)** (Impact: 17.2)
    * *Intent:* """Get the cell size of a character. Args: character (str): A single character. unicode_version: Uni...
  * `chop_cells` **(Many-Argument Workhorses)** (Impact: 13.3)
    * *Intent:* """Split text into lines such that each line fits within the available (cell) width. Args: text: The...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 213
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 75`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 10`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 47.549
  * `Betweenness (structural):` 0.001752 | `Closeness (structural):` 0.201453
  * `Imports (Out-Degree: 1):` __future__, functools, operator, rich._unicode_data, typing
  * `Imported By (In-Degree: 34):` (Excluded from Brief to save tokens)

### `tests/test_progress.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.893)
- **Top Global Matches:** file_cluster_12: 6.893, file_cluster_7: 9.387, file_cluster_10: 9.545
- **Magnitude:** 334.44 | **LOC:** 691 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.943; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.7%), Complexity Load (formerly Cognitive Load) (35.2%), Connectivity (formerly Api Exposure) (11.6%)
- **Documentation Coverage:** 97.7011% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_columns` **(I/O & Config Routines)** (Impact: 4.2)
  * `test_using_default_columns` **(I/O & Config Routines)** (Impact: 4.2)
    * *Intent:* # can only check types, as the instances do not '==' each other expected_default_types = [ TextColum...
  * `test_progress_max_refresh` **(I/O & Config Routines)** (Impact: 3.9)
    * *Intent:* """Test max_refresh argument."""
  * `test_track` **(I/O & Config Routines)** (Impact: 3.4)
  * `test_progress_track` **(I/O & Config Routines)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 194
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 189`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 154`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 44`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 82`, Documentation Blocks `doc: 2`, Test Assertions `test: 37`, Resource Cleanup (close/free/dispose) `cleanup: 33`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.943
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` .render, io, os, pytest, rich.console, rich.highlighter, rich.progress, rich.progress_bar...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rich/layout.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.4)
- **Top Global Matches:** file_cluster_5: 7.4, file_cluster_12: 7.703, file_cluster_0: 7.823
- **Magnitude:** 316.62 | **LOC:** 443 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **19**; blast radius 1.192; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.8%), Connectivity (formerly Api Exposure) (54.2%)
- **Documentation Coverage:** 47.0588% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__rich_console__` **(Stateful Encapsulated Methods)** (Impact: 15.1)
  * `render` **(Many-Argument Workhorses)** (Impact: 11.4)
    * *Intent:* """Render the sub_layouts. Args: console (Console): Console instance. options (ConsoleOptions): Cons...
  * `_make_region_map` **(Stateful Encapsulated Methods)** (Impact: 11.0)
    * *Intent:* """Create a dict that maps layout on to Region."""
  * `get` **(Compute Cores)** (Impact: 9.5)
    * *Intent:* """Get a named layout, or None if it doesn't exist. Args: name (str): Name of layout. Returns: Optio...
  * `split` **(Defensive Guards)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 72`
* *Architecture:* Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 24`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.192
  * `Betweenness (structural):` 8.7e-05 | `Closeness (structural):` 0.004535
  * `Imports (Out-Degree: 13):` ._ratio, .align, .console, .highlighter, .panel, .pretty, .region, .repr...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `rich/color.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.567)
- **Top Global Matches:** file_cluster_4: 7.567, file_cluster_15: 8.538, file_cluster_13: 9.595
- **Magnitude:** 289.96 | **LOC:** 622 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **14**; blast radius 14.685; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (72.9%), Guard Balance (formerly Safety Score) (59.5%), Complexity Load (formerly Cognitive Load) (35.7%)
- **Documentation Coverage:** 29.4118% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `downgrade` **(Defensive Guards)** (Impact: 34.0)
    * *Intent:* """Downgrade a color system to a system with fewer colors."""
  * `parse` **(Type Conversions)** (Impact: 25.0)
    * *Intent:* """Parse a color definition."""
  * `get_ansi_codes` **(Defensive Guards)** (Impact: 23.8)
    * *Intent:* """Get the ANSI escape codes for this color."""
  * `get_truecolor` **(Defensive Guards)** (Impact: 17.5)
  * `from_ansi` **(Parameter Forwarders)** (Impact: 4.2)
    * *Intent:* """Create a Color number from it's 8-bit ansi number. Args: number (int): A number between 0-255 inc...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 130
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 54`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.685
  * `Betweenness (structural):` 0.002638 | `Closeness (structural):` 0.160583
  * `Imports (Out-Degree: 8):` ._palettes, .color_triplet, .console, .repr, .style, .table, .terminal_theme, .text...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `rich/_win32_console.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.49)
- **Top Global Matches:** file_cluster_12: 6.49, file_cluster_15: 7.901, file_cluster_16: 8.809
- **Magnitude:** 288.88 | **LOC:** 662 | **CtrlFlow:** 4.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **7**; blast radius 6.8; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.7%), Connectivity (formerly Api Exposure) (48.7%), Complexity Load (formerly Cognitive Load) (41.8%)
- **Documentation Coverage:** 28.0702% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write_styled` **(Many-Argument Workhorses)** (Impact: 21.9)
    * *Intent:* """Write styled text to the terminal. Args: text (str): The text to write style (Style): The style o...
  * `move_cursor_to` **(Compute Cores)** (Impact: 5.6)
    * *Intent:* """Set the position of the cursor Args: new_position (WindowsCoordinates): The WindowsCoordinates re...
  * `move_cursor_forward` **(Compute Cores)** (Impact: 4.8)
    * *Intent:* """Move the cursor forward a single cell. Wrap to the next line if required."""
  * `move_cursor_backward` **(Compute Cores)** (Impact: 4.8)
    * *Intent:* """Move the cursor backward a single cell. Wrap to the previous line if required."""
  * `GetConsoleMode` **(Type Conversions)** (Impact: 3.8)
    * *Intent:* """Retrieves the current input mode of a console's input buffer or the current output mode of a cons...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 155
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 99`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 33`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 31`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.8
  * `Betweenness (structural):` 0.000731 | `Closeness (structural):` 0.151049
  * `Imports (Out-Degree: 3):` ctypes, rich.color, rich.console, rich.style, sys, time, typing
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `rich/live.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.811)
- **Top Global Matches:** file_cluster_4: 8.811, file_cluster_5: 9.669, file_cluster_12: 9.736
- **Magnitude:** 277.82 | **LOC:** 405 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **26**; blast radius 5.539; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.5%), Complexity Load (formerly Cognitive Load) (44.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stop` **(Stateful Encapsulated Methods)** (Impact: 24.5)
    * *Intent:* """Stop live rendering display."""
  * `refresh` **(Defensive Guards)** (Impact: 15.8)
    * *Intent:* """Update the display of the Live Render."""
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 12.4)
  * `start` **(Stateful Encapsulated Methods)** (Impact: 12.0)
    * *Intent:* """Start live rendering display. Args: refresh (bool, optional): Also refresh. Defaults to False. ""...
  * `_enable_redirect_io` **(Stateful Encapsulated Methods)** (Impact: 10.3)
    * *Intent:* """Enable redirecting of stdout / stderr."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 54`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 11`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.539
  * `Betweenness (structural):` 0.002428 | `Closeness (structural):` 0.154922
  * `Imports (Out-Degree: 13):` .align, .console, .control, .file_proxy, .get_console, .jupyter, .live, .live_render...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `rich/_inspect.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.334)
- **Top Global Matches:** file_cluster_5: 10.334, file_cluster_4: 10.717, file_cluster_12: 11.768
- **Magnitude:** 268.14 | **LOC:** 273 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 5.174; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.9%), Complexity Load (formerly Cognitive Load) (48.9%), Connectivity (formerly Api Exposure) (29.4%)
- **Documentation Coverage:** 27.5862% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_render` **(Compute Cores)** (Impact: 47.0)
    * *Intent:* """Render object."""
  * `__init__` **(Many-Argument Workhorses)** (Impact: 18.6)
  * `_get_signature` **(Stateful Encapsulated Methods)** (Impact: 18.1)
    * *Intent:* """Get a signature for a callable."""
  * `_make_title` **(Stateful Encapsulated Methods)** (Impact: 7.4)
    * *Intent:* """Make a default title."""
  * `_get_formatted_doc` **(Stateful Encapsulated Methods)** (Impact: 6.2)
    * *Intent:* """ Extract the docstring of an object, process it and returns it. The processing consists in cleani...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 140
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 52`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.174
  * `Betweenness (structural):` 0.000431 | `Closeness (structural):` 0.097059
  * `Imports (Out-Degree: 8):` .console, .control, .highlighter, .jupyter, .panel, .pretty, .table, .text...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `rich/align.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.906)
- **Top Global Matches:** file_cluster_4: 7.906, file_cluster_0: 9.754, file_cluster_15: 10.705
- **Magnitude:** 254.46 | **LOC:** 321 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **11**; blast radius 8.705; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.6%), Guard Balance (formerly Safety Score) (69.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__rich_console__` **(Many-Argument Workhorses)** (Impact: 60.5)
  * `generate_segments` **(I/O & Config Routines)** (Impact: 15.9)
  * `__rich_console__` **(Compute Cores)** (Impact: 15.3)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 13.3)
  * `blank_lines` **(Generic / Templated Code)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 52`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.705
  * `Betweenness (structural):` 0.000854 | `Closeness (structural):` 0.159523
  * `Imports (Out-Degree: 8):` .console, .constrain, .jupyter, .measure, .segment, .style, itertools, rich.console...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `rich/columns.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.569)
- **Top Global Matches:** file_cluster_8: 8.569, file_cluster_6: 10.38, file_cluster_4: 18.371
- **Magnitude:** 247.9 | **LOC:** 188 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **13**; blast radius 3.277; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (62.7%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__rich_console__` **(Many-Argument Workhorses)** (Impact: 73.5)
  * `iter_renderables` **(Compute Cores)** (Impact: 18.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 7.7)
  * `add_renderable` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* """Add a renderable to the columns. Args: renderable (RenderableType): Any renderable object. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 138
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 54`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 5`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.277
  * `Betweenness (structural):` 0.000381 | `Closeness (structural):` 0.112148
  * `Imports (Out-Degree: 8):` .align, .console, .constrain, .jupyter, .measure, .padding, .table, .text...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `rich/tree.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.94)
- **Top Global Matches:** file_cluster_6: 6.94, file_cluster_8: 12.197, file_cluster_4: 13.706
- **Magnitude:** 244.14 | **LOC:** 258 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **13**; blast radius 1.443; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.0%), Complexity Load (formerly Cognitive Load) (52.6%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__rich_console__` **(Many-Argument Workhorses)** (Impact: 58.5)
  * `add` **(Many-Argument Workhorses)** (Impact: 12.1)
  * `make_guide` **(Compute Cores)** (Impact: 10.8)
    * *Intent:* """Make a Segment for a level of the guide lines."""
  * `__rich_measure__` **(Defensive Guards)** (Impact: 9.3)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 140
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 68`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.443
  * `Betweenness (structural):` 0.000222 | `Closeness (structural):` 0.008098
  * `Imports (Out-Degree: 11):` ._loop, .console, .jupyter, .measure, .segment, .style, .styled, rich.console...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `rich/progress_bar.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.45)
- **Top Global Matches:** file_cluster_4: 8.45, file_cluster_6: 8.808, file_cluster_0: 14.648
- **Magnitude:** 231.74 | **LOC:** 224 | **CtrlFlow:** 20.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 1.342; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (62.0%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__rich_console__` **(Many-Argument Workhorses)** (Impact: 44.1)
  * `_get_pulse_segments` **(Many-Argument Workhorses)** (Impact: 23.4)
  * `_render_pulse` **(Stateful Encapsulated Methods)** (Impact: 5.9)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 4.5)
  * `update` **(Generic / Templated Code)** (Impact: 4.5)
    * *Intent:* """Update progress with new values. Args: completed (float): Number of steps completed. total (float...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 130
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 54`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 7`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.342
  * `Betweenness (structural):` 7e-05 | `Closeness (structural):` 0.01148
  * `Imports (Out-Degree: 7):` .color, .color_triplet, .console, .jupyter, .measure, .segment, .style, functools...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `rich/markup.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.306)
- **Top Global Matches:** file_cluster_6: 8.306, file_cluster_4: 9.875, file_cluster_12: 16.09
- **Magnitude:** 230.68 | **LOC:** 252 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 5.228; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (78.3%), Complexity Load (formerly Cognitive Load) (34.5%), Connectivity (formerly Api Exposure) (31.6%)
- **Documentation Coverage:** 46.1538% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `render` **(Many-Argument Workhorses)** (Impact: 57.7)
  * `_parse` **(Stateful Encapsulated Methods)** (Impact: 12.9)
    * *Intent:* """Parse markup in to an iterable of tuples of (position, text, tag). Args: markup (str): A string c...
  * `escape` **(Compute Cores)** (Impact: 6.3)
  * `pop_style` **(Generic / Templated Code)** (Impact: 4.5)
    * *Intent:* """Pop tag matching given style name."""
  * `markup` **(Annotated & Test Methods)** (Impact: 3.2)
    * *Intent:* """Get the string representation of this tag."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 47`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.228
  * `Betweenness (structural):` 0.000553 | `Closeness (structural):` 0.151999
  * `Imports (Out-Degree: 7):` ._emoji_replace, .emoji, .errors, .style, .text, ast, operator, re...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `rich/progress.py` (PYTHON) | Magnitude: 1111.1 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1059), Variable Declarations (core_var_decl: 332), snake_case Names (design_snake_case: 294), Structural Keywords (return/def/void/export) (structural_boundaries: 279)
- `rich/emoji.py` (PYTHON) | Magnitude: 41.14 | Delta: **0.15** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Imports & Includes (import: 11), State Mutation (state_mutation: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/test_color_triplet.py` (PYTHON) | Magnitude: 6.5 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Defensive Checks (assert/try/guards) (safety: 6), Space Indentation (indent_spaces: 6), Calls & Signatures With Arguments (args: 3)
- `tests/test_markup.py` (PYTHON) | Magnitude: 85.76 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 127), Structural Keywords (return/def/void/export) (structural_boundaries: 95), Defensive Checks (assert/try/guards) (safety: 60), State Mutation (state_mutation: 32)
- `tests/test_protocol.py` (PYTHON) | Magnitude: 40.5 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 50), Space Indentation (indent_spaces: 47), Defensive Checks (assert/try/guards) (safety: 17), Calls & Signatures With Arguments (args: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `rich/highlighter.py` (PYTHON) | Magnitude: 76.3 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 108), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Print / Console Output (debug_prints: 19), State Mutation (state_mutation: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/test_ansi.py` (PYTHON) | Magnitude: 28.16 | Delta: **0.138** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 21), snake_case Names (design_snake_case: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `tests/test_palette.py` (PYTHON) | Magnitude: 3.32 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Defensive Checks (assert/try/guards) (safety: 3), Space Indentation (indent_spaces: 3), Imports & Includes (import: 2)
- `tests/test_filesize.py` (PYTHON) | Magnitude: 6.12 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Space Indentation (indent_spaces: 13), Defensive Checks (assert/try/guards) (safety: 12), Variable Declarations (core_var_decl: 6)
- `tests/test_box.py` (PYTHON) | Magnitude: 29.34 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Variable Declarations (core_var_decl: 26), snake_case Names (design_snake_case: 26)
- `tests/test_constrain.py` (PYTHON) | Magnitude: 5.62 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 7), State Mutation (state_mutation: 3), Imports & Includes (import: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/test_jupyter.py` (PYTHON) | Magnitude: 14.64 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)
- `examples/table_movie.py` (PYTHON) | Magnitude: 72.58 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 131), Structural Keywords (return/def/void/export) (structural_boundaries: 52), State Mutation (state_mutation: 39), Resource Cleanup (close/free/dispose) (cleanup: 36)
- `tests/test_stack.py` (PYTHON) | Magnitude: 4.56 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 6), Defensive Checks (assert/try/guards) (safety: 3), State Mutation (state_mutation: 2)
- `tests/test_pick.py` (PYTHON) | Magnitude: 2.84 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Defensive Checks (assert/try/guards) (safety: 10), Space Indentation (indent_spaces: 10), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `rich/json.py` (PYTHON) | Magnitude: 67.28 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Variable Declarations (core_var_decl: 44), snake_case Names (design_snake_case: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `rich/_wrap.py` (PYTHON) | Magnitude: 93.08 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), State Mutation (state_mutation: 20), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 19)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `rich/console.py` -> **Will McGugan** (100.0% isolated ownership) | Magnitude: 2164.22
- `rich/text.py` -> **Will McGugan** (100.0% isolated ownership) | Magnitude: 1353.54
- `rich/progress.py` -> **Will McGugan** (100.0% isolated ownership) | Magnitude: 1111.1
- `rich/pretty.py` -> **Joel Ostblom** (100.0% isolated ownership) | Magnitude: 962.82
- `rich/table.py` -> **Will McGugan** (100.0% isolated ownership) | Magnitude: 961.36

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `rich/console.py` -> **Severity: 3.441** (Bridge: 0.0344 * Flux: 100.0%)
- `rich/text.py` -> **Severity: 0.548** (Bridge: 0.0055 * Flux: 100.0%)
- `rich/table.py` -> **Severity: 0.345** (Bridge: 0.0035 * Flux: 100.0%)
- `rich/__init__.py` -> **Severity: 0.309** (Bridge: 0.0031 * Flux: 99.9743%)
- `rich/color.py` -> **Severity: 0.264** (Bridge: 0.0026 * Flux: 99.9711%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `rich/console.py` -> **Severity: 19.422** (Embedded: 0.2641 * Error Risk: 73.532%)
- `rich/cells.py` -> **Severity: 17.921** (Embedded: 0.2015 * Error Risk: 88.9588%)
- `rich/text.py` -> **Severity: 16.128** (Embedded: 0.1973 * Error Risk: 81.7509%)
- `rich/style.py` -> **Severity: 14.442** (Embedded: 0.1918 * Error Risk: 75.2927%)
- `rich/jupyter.py` -> **Severity: 13.668** (Embedded: 0.1655 * Error Risk: 82.5715%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `rich/console.py` -> **Severity: 4468.683** (Blast Radius: 96.98 * Doc Risk: 46.0784%)
- `rich/cells.py` -> **Severity: 1485.906** (Blast Radius: 47.549 * Doc Risk: 31.25%)
- `rich/text.py` -> **Severity: 1427.542** (Blast Radius: 30.766 * Doc Risk: 46.4%)
- `rich/terminal_theme.py` -> **Severity: 1350.8** (Blast Radius: 13.508 * Doc Risk: 100.0%)
- `rich/segment.py` -> **Severity: 989.706** (Blast Radius: 20.19 * Doc Risk: 49.0196%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 525 literal sites + 11 sites through wrappers = 536

- `render` (function, debug_prints, primitive): 8 call sites in 1 files -- `tests/test_markdown.py`
- `bar` (function, debug_prints, primitive): 1 call sites in 1 files -- `rich/traceback.py`
- `render` (function, debug_prints, primitive): 1 call sites in 1 files -- `tests/test_card.py`
- `render` (function, debug_prints, primitive): 1 call sites in 1 files -- `tests/test_panel.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 6061 call pairs -- scoped 57.7%, unique 0.0%, ambiguous 7.3%, external 34.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 6061 | 57.7% | 0.0% | 7.3% | 34.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 151 source files by call graph, 0 headers by include count, 291 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `rich/console.py` | 104 (+4 possible) | 328 | 371 |
| `rich/text.py` | 61 (+1 possible) | 218 | 241 |
| `rich/table.py` | 27 | 20 | 32 |
| `rich/style.py` | 25 (+8 possible) | 75 | 89 |
| `rich/panel.py` | 23 (+3 possible) | 19 | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 33 | 33 | 0 |
| IPython | 3 | 3 | 0 |
| attr | 3 | 3 | 0 |
| pygments | 2 | 9 | 0 |
| typing_extensions | 2 | 2 | 0 |
| click | 1 | 1 | 0 |
| ipywidgets | 1 | 1 | 0 |
| markdown_it | 1 | 2 | 0 |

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
