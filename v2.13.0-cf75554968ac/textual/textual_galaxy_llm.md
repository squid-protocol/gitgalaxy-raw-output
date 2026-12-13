# ARCHITECTURAL_BRIEF: textual
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/Textualize/textual.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1418 analyzed artifact(s), 87430 LOC.
- **Load-bearing artifact:** `src/textual/app.py` -- 697 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/textual/app.py` -- pulls in 89 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/textual/widget.py` at magnitude 3393.8 (structural weight, not risk).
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
| Total Artifacts | 2116 |
| Analyzed Artifacts (Scanned) | 1418 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 698 |
| Total LOC | 87430 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 67.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.393 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2681 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 16.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.8486 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 72 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 988 | 84625 | 69.7% |
| MARKDOWN | 318 | 0 | 22.4% |
| XML | 86 | 1144 | 6.1% |
| YAML | 10 | 202 | 0.7% |
| SCHEME | 10 | 1061 | 0.7% |
| PLAINTEXT | 2 | 0 | 0.1% |
| MAKEFILE | 1 | 83 | 0.1% |
| HTML | 1 | 40 | 0.1% |
| CSS | 1 | 98 | 0.1% |
| TYPESCRIPT | 1 | 177 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 1418 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Parameter Forwarders Files 37%, Data / Markup / Trivial 33%, Large Core Modules (2) 11%, Large Core Modules (3) 6%, Declarative / Non-Code 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1056 | 74.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 320 | 22.6% |
| Static: Minified & Vendor Opaque Mass | 42 | 3.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 698*

**Composition by Extension & Reason:**
- `.svg`: 444x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.tcss`: 160x Excluded (Unsupported Extension: '.tcss')
- `.png`: 35x Excluded (Explicitly Denied Extension: '.png')
- `.gif`: 26x Excluded (Explicitly Denied Extension: '.gif')
- `.scm`: 1x Zero-Density Threshold (LOC: 113, Signals: 0), 1x Zero-Density Threshold (LOC: 76, Signals: 0), 1x Zero-Density Threshold (LOC: 99, Signals: 0)
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.md`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 3621 LOC), 1x Excluded (Machine-Generated Source Code Signature: 316 LOC)
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Zero-Density Threshold (LOC: 116, Signals: 0), 1x Zero-Density Threshold (LOC: 250, Signals: 0)
- `.mov`: 3x Excluded (Explicitly Denied Extension: '.mov')
- `.lock`: 2x Excluded (Unsupported Extension: '.lock')
- `.monopic`: 2x Excluded (Unsupported Extension: '.monopic')
- `.toml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.jpeg`: 1x Excluded (Explicitly Denied Extension: '.jpeg')
- `.mp4`: 1x Excluded (Explicitly Denied Extension: '.mp4')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 14.7 | 9.3 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 90.4 | 46.7 | 52.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 1.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.7 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 13.5 | 7.7 | 5.6 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 23.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 20.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 14.4 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 5.8 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 63.1 | 83.3 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 953 | 228 | 1 | `src/textual/css/_styles_builder.py` |
| cleanup | 1906 | 362 | 3 | `tests/test_tabbed_content.py` |
| guards | 7986 | 444 | 13 | `tests/snapshot_tests/test_snapshots.py` |
| danger | 1313 | 248 | 2 | `src/textual/app.py` |
| concurrency | 7181 | 783 | 10 | `tests/snapshot_tests/test_snapshots.py` |
| connectivity | 9336 | 968 | 13 | `tests/snapshot_tests/test_snapshots.py` |
| io | 213 | 69 | 0 | `tests/snapshot_tests/test_snapshots.py` |
| crypto | 1 | 1 | 0 | `src/textual/_doc.py` |
| ipc | 2 | 1 | 0 | `tests/test_pipe.py` |
| time | 82 | 35 | 0 | `tests/test_animation.py` |
| serialization | 14 | 10 | 0 | `src/textual/_markup_playground.py` |
| regex | 106 | 28 | 0 | `tests/input/test_input_restrict.py` |
| events | 126 | 31 | 0 | `src/textual/app.py` |
| tests | 2705 | 254 | 4 | `tests/snapshot_tests/test_snapshots.py` |
| docs | 5898 | 548 | 9 | `src/textual/app.py` |
| debt | 602 | 135 | 0 | `tests/test_tabbed_content.py` |
| mutation | 33337 | 959 | 50 | `src/textual/widget.py` |
| dead_code | 3216 | 722 | 4 | `tests/snapshot_tests/test_snapshots.py` |
| credential | 2 | 2 | 0 | `docs/images/weather.svg` |
| threat | 2 | 1 | 0 | `tests/test_slug.py` |
| ml_ai | 8 | 1 | 0 | `tools/gen_easings_tests.ts` |
| ui | 191 | 78 | 0 | `tests/css/test_help_text.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/snapshot_tests/test_snapshots.py` (Hits: 27)
- `src/textual/drivers/linux_driver.py` (Hits: 19)
- `src/textual/app.py` (Hits: 15)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **app.py** (`src/textual/app.py`) — 697 inbound connections
2. **__init__.py** (`src/textual/widgets/__init__.py`) — 611 inbound connections
3. **dom.py** (`src/textual/dom.py`) — 276 inbound connections
4. **containers.py** (`src/textual/containers.py`) — 218 inbound connections
5. **widget.py** (`src/textual/widget.py`) — 201 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **app.py** (`src/textual/app.py`) — 89 outbound dependencies
2. **widget.py** (`src/textual/widget.py`) — 56 outbound dependencies
3. **dom.py** (`src/textual/dom.py`) — 44 outbound dependencies
4. **__init__.py** (`src/textual/widgets/__init__.py`) — 44 outbound dependencies
5. **screen.py** (`src/textual/screen.py`) — 42 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `render_line` **(Many-Argument Workhorses)** (@ `src/textual/_styles_cache.py`) -> Impact: **233.4** | LOC: 252
- `css_lines` **(Compute Cores)** (@ `src/textual/css/styles.py`) -> Impact: **148.2** | LOC: 249
- `arrange` **(Many-Argument Workhorses)** (@ `src/textual/layouts/grid.py`) -> Impact: **143.8** | LOC: 328
- `_render_line` **(Many-Argument Workhorses)** (@ `src/textual/widgets/_text_area.py`) -> Impact: **118.8** | LOC: 229
  * *Intent:* """Render a single line of the TextArea. Called by Textual. Args: y: Y Coordinate of line relative to the widget region. Returns: A rendered line. """
- `_get_box_model` **(Many-Argument Workhorses)** (@ `src/textual/widget.py`) -> Impact: **114.7** | LOC: 144
- `add_widget` **(Many-Argument Workhorses)** (@ `src/textual/_compositor.py`) -> Impact: **104.6** | LOC: 194
- `scroll_to_region` **(Many-Argument Workhorses)** (@ `src/textual/widget.py`) -> Impact: **100.2** | LOC: 108
- `resolve` **(Many-Argument Workhorses)** (@ `src/textual/_resolve.py`) -> Impact: **89.0** | LOC: 101
- `parse` **(Many-Argument Workhorses)** (@ `src/textual/_xterm_parser.py`) -> Impact: **87.5** | LOC: 191
- `resolve_box_models` **(Many-Argument Workhorses)** (@ `src/textual/_resolve.py`) -> Impact: **82.9** | LOC: 130

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/textual` | 122 | 28341.64 | 33.3% | 7.32% |
| `tests` | 130 | 15997.64 | 9.47% | 0.0% |
| `src/textual/widgets` | 59 | 13182.56 | 20.91% | 7.37% |
| `src/textual/css` | 20 | 5509.78 | 30.67% | 5.99% |
| `tests/text_area` | 12 | 3112.44 | 11.83% | 0.0% |
| `tests/snapshot_tests` | 4 | 2587.4 | 5.29% | 0.0% |
| `tests/snapshot_tests/snapshot_apps` | 149 | 2028.36 | 7.15% | 0.0% |
| `tests/css` | 15 | 1263.26 | 4.51% | 0.0% |
| `src/textual/document` | 7 | 1230.62 | 32.99% | 13.25% |
| `tests/input` | 12 | 1207.46 | 9.56% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/textual/_types.py` -> **100.0%** Exposure
- `src/textual/cache.py` -> **100.0%** Exposure
- `src/textual/messages.py` -> **99.2255%** Exposure
- `docs/blog/snippets/2022-12-07-responsive-app-background-task/blocking01.py` -> **97.0688%** Exposure
- `docs/blog/snippets/2022-12-07-responsive-app-background-task/blocking02.py` -> **97.0688%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `docs/examples/guide/screens/modal01.py` -> **100.0%** Exposure
- `docs/examples/guide/screens/modal02.py` -> **100.0%** Exposure
- `docs/examples/guide/screens/modal03.py` -> **100.0%** Exposure
- `docs/examples/guide/screens/questions01.py` -> **100.0%** Exposure
- `docs/examples/guide/screens/screen01.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/snapshot_tests/test_snapshots.py` -> **360** Orphaned Functions | **24** Duplicates
- `tests/test_geometry.py` -> **87** Orphaned Functions | **0** Duplicates
- `tests/test_tabbed_content.py` -> **43** Orphaned Functions | **43** Duplicates
- `tests/test_data_table.py` -> **83** Orphaned Functions | **0** Duplicates
- `tests/test_reactive.py` -> **53** Orphaned Functions | **22** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `4885` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/textual/widget.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.282)
- **Top Global Matches:** file_cluster_12: 8.282, file_cluster_16: 8.622, file_cluster_15: 9.138
- **Magnitude:** 3393.8 | **LOC:** 4955 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 96.0%
- **Blast Radius:** changing it is visible to **201** in-repo importer(s); it depends on **56**; blast radius 23.589; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (74.6%)
- **Documentation Coverage:** 40.4762% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_box_model` **(Many-Argument Workhorses)** (Impact: 114.7)
  * `scroll_to_region` **(Many-Argument Workhorses)** (Impact: 100.2)
  * `_scroll_to` **(Many-Argument Workhorses)** (Impact: 74.5)
  * `mount` **(Many-Argument Workhorses)** (Impact: 53.3)
  * `_refresh_scrollbars` **(Compute Cores)** (Impact: 38.4)
    * *Intent:* """Refresh scrollbar visibility."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 336 instances
* *Async & Concurrency (weighted view):* 106
* *State Mutation (weighted view):* 1129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 433`, Structural Keywords (return/def/void/export) `structural_boundaries: 710`, Calls & Signatures With Arguments `args: 288`, Function Declarations `func_start: 269`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 457`, TODO / Stub Markers `planned_debt: 12`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 237`, Async & Concurrency `concurrency: 46`, Imports & Includes `import: 63`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 99`, Documentation Blocks `doc: 263`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 23.589
  * `Betweenness (structural):` 0.01305 | `Closeness (structural):` 0.323133
  * `Imports (Out-Degree: 43):` __future__, asyncio, collections, contextlib, fractions, rich.console, rich.measure, rich.repr...
  * `Imported By (In-Degree: 201):` (Excluded from Brief to save tokens)

### `src/textual/app.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.643)
- **Top Global Matches:** file_cluster_12: 7.643, file_cluster_5: 8.132, file_cluster_16: 10.03
- **Magnitude:** 3181.4 | **LOC:** 4986 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **697** in-repo importer(s); it depends on **89**; blast radius 48.546; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (87.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 31.3175% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 67.3)
  * `on_event` **(Stateful Encapsulated Methods)** (Impact: 54.7)
    * *Intent:* # Handle input events that haven't been forwarded # If the event has been forwarded it may have bubb...
  * `_process_messages` **(Many-Argument Workhorses)** (Impact: 52.6)
  * `_display` **(Stateful Encapsulated Methods)** (Impact: 35.5)
    * *Intent:* """Display a renderable within a sync. Args: screen: Screen instance renderable: A Rich renderable. ...
  * `_register` **(Many-Argument Workhorses)** (Impact: 34.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 69 instances
* *Amplified Cascading Flux:* 254 instances
* *Api Near Db Sink:* 1 instances
* *Async & Concurrency (weighted view):* 503
* *State Mutation (weighted view):* 881
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 375`, Structural Keywords (return/def/void/export) `structural_boundaries: 739`, Calls & Signatures With Arguments `args: 254`, Function Declarations `func_start: 246`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 55`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 373`, TODO / Stub Markers `planned_debt: 6`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 212`, Async & Concurrency `concurrency: 158`, Imports & Includes `import: 105`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 137`, Documentation Blocks `doc: 311`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 37`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 48.546
  * `Betweenness (structural):` 0.037086 | `Closeness (structural):` 0.462424
  * `Imports (Out-Degree: 62):` __future__, asyncio, base64, concurrent.futures, contextlib, functools, gc, importlib...
  * `Imported By (In-Degree: 697):` (Excluded from Brief to save tokens)

### `tests/snapshot_tests/test_snapshots.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.314)
- **Top Global Matches:** file_cluster_15: 7.314, file_cluster_11: 8.754, file_cluster_13: 8.892
- **Magnitude:** 2494.36 | **LOC:** 4874 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **24**; blast radius 0.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.7%), Guard Balance (formerly Safety Score) (34.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (18.4%), Complexity Load (formerly Cognitive Load) (15.5%)
- **Documentation Coverage:** 66.1404% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_click_selection_disabled_when_allow_select_is_false` **(Many-Argument Workhorses)** (Impact: 10.4)
  * `test_datatable_auto_height_future_updates` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* """https://github.com/Textualize/textual/issues/4928 meant that when height=None, in add_row, future...
  * `test_add_separator` **(Annotated & Test Methods)** (Impact: 6.0)
    * *Intent:* """Regression test for https://github.com/Textualize/textual/issues/5431 You should see a button on ...
  * `compose` **(Compute Cores)** (Impact: 6.0)
  * `test_visual_style_caching` **(Defensive Guards)** (Impact: 6.0)
    * *Intent:* """Regression test for https://github.com/Textualize/textual/issues/6322 Check that `visual_style` i...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 18 instances
* *Amplified Cascading Flux:* 36 instances
* *Api Near Db Sink:* 12 instances
* *Async & Concurrency (weighted view):* 233
* *State Mutation (weighted view):* 332
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 1253`, Calls & Signatures With Arguments `args: 572`, Function Declarations `func_start: 571`, Class / Struct Declarations `class_start: 136`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 260`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 24`, Unreferenced Definitions `unreferenced_by_name: 360`
* *Architecture:* File & Network I/O `io: 27`, Public / Exported Surface `api: 705`, Async & Concurrency `concurrency: 143`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 343`, Documentation Blocks `doc: 198`, Test Assertions `test: 357`, Resource Cleanup (close/free/dispose) `cleanup: 44`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 45):` __future__, asyncio, pathlib, pytest, rich.panel, rich.text, tests.snapshot_tests.language_snippets, textual...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/textual/widgets/_data_table.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.267)
- **Top Global Matches:** file_cluster_12: 7.267, file_cluster_16: 7.923, file_cluster_15: 8.127
- **Magnitude:** 2201.8 | **LOC:** 2865 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **37** in-repo importer(s); it depends on **30**; blast radius 2.124; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (83.6%), Guard Balance (formerly Safety Score) (78.5%), Connectivity (formerly Api Exposure) (43.9%)
- **Documentation Coverage:** 45.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_render_line_in_row` **(Many-Argument Workhorses)** (Impact: 52.3)
  * `_render_cell` **(Many-Argument Workhorses)** (Impact: 50.3)
  * `_get_styles_to_render_cell` **(Many-Argument Workhorses)** (Impact: 46.0)
  * `_update_dimensions` **(Many-Argument Workhorses)** (Impact: 33.1)
    * *Intent:* """Called to recalculate the virtual (scrollable) size. This recomputes column widths and then check...
  * `add_row` **(Many-Argument Workhorses)** (Impact: 27.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 331 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 1120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 250`, Structural Keywords (return/def/void/export) `structural_boundaries: 322`, Calls & Signatures With Arguments `args: 133`, Function Declarations `func_start: 133`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 458`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 18`
* *Architecture:* Public / Exported Surface `api: 103`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 175`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.124
  * `Betweenness (structural):` 0.001936 | `Closeness (structural):` 0.242868
  * `Imports (Out-Degree: 20):` __future__, dataclasses, functools, itertools, operator, rich.console, rich.padding, rich.protocol...
  * `Imported By (In-Degree: 37):` (Excluded from Brief to save tokens)

### `src/textual/widgets/_text_area.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.923)
- **Top Global Matches:** file_cluster_16: 7.923, file_cluster_15: 8.373, file_cluster_12: 9.049
- **Magnitude:** 1827.32 | **LOC:** 2656 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **32** in-repo importer(s); it depends on **36**; blast radius 2.003; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.1%), Concurrency Surface (formerly Concurrency) (50.3%)
- **Documentation Coverage:** 21.8107% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_render_line` **(Many-Argument Workhorses)** (Impact: 118.8)
    * *Intent:* """Render a single line of the TextArea. Called by Textual. Args: y: Y Coordinate of line relative t...
  * `find_matching_bracket` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `render_line` **(Many-Argument Workhorses)** (Impact: 27.4)
    * *Intent:* """Render a single line of the TextArea. Called by Textual. Args: y: Y Coordinate of line relative t...
  * `_set_document` **(Stateful Encapsulated Methods)** (Impact: 27.2)
    * *Intent:* """Construct and return an appropriate document. Args: text: The text of the document. language: The...
  * `_redo_batch` **(Stateful Encapsulated Methods)** (Impact: 19.7)
    * *Intent:* """Redo a batch of Edits in order. The sequence must be chronologically ordered by edit time. Edits ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 260 instances
* *Async & Concurrency (weighted view):* 38
* *State Mutation (weighted view):* 882
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 215`, Structural Keywords (return/def/void/export) `structural_boundaries: 320`, Calls & Signatures With Arguments `args: 133`, Function Declarations `func_start: 133`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 362`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 116`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 163`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.003
  * `Betweenness (structural):` 0.00486 | `Closeness (structural):` 0.247403
  * `Imports (Out-Degree: 30):` __future__, collections, dataclasses, functools, pathlib, re, rich.console, rich.segment...
  * `Imported By (In-Degree: 32):` (Excluded from Brief to save tokens)

### `tests/test_data_table.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.531)
- **Top Global Matches:** file_cluster_11: 8.531, file_cluster_12: 8.614, file_cluster_15: 8.704
- **Magnitude:** 1782.54 | **LOC:** 1492 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (39.8%), Guard Balance (formerly Safety Score) (37.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (16.2%)
- **Documentation Coverage:** 75.419% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_sort_by_function_sum` **(Defensive Guards)** (Impact: 6.8)
    * *Intent:* """Test sorting a `DataTable` using a custom sort function."""
  * `test_datatable_message_emission` **(I/O & Config Routines)** (Impact: 6.2)
  * `test_move_cursor_respects_animate_parameter` **(C Struct Operations)** (Impact: 3.8)
    * *Intent:* """Regression test for https://github.com/Textualize/textual/issues/3840 Make sure that the call to ...
  * `record_data_table_event` **(Parameter Forwarders)** (Impact: 3.7)
  * `on_mount` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 193 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 1183
* *State Mutation (weighted view):* 307
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 550`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 91`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 279`, Unreferenced Definitions `unreferenced_by_name: 83`
* *Architecture:* Public / Exported Surface `api: 92`, Async & Concurrency `concurrency: 218`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 245`, Documentation Blocks `doc: 22`, Test Assertions `test: 104`, Resource Cleanup (close/free/dispose) `cleanup: 94`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` __future__, pytest, rich.panel, rich.text, textual._wait, textual.actions, textual.app, textual.coordinate...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/textual/content.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.667)
- **Top Global Matches:** file_cluster_4: 7.667, file_cluster_12: 8.208, file_cluster_5: 9.265
- **Magnitude:** 1686.64 | **LOC:** 1834 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **32** in-repo importer(s); it depends on **25**; blast radius 5.13; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.7%), Connectivity (formerly Api Exposure) (68.5%)
- **Documentation Coverage:** 42.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_wrap_and_format` **(Many-Argument Workhorses)** (Impact: 60.1)
  * `render` **(Many-Argument Workhorses)** (Impact: 42.5)
  * `to_strip` **(Many-Argument Workhorses)** (Impact: 32.9)
  * `split` **(Many-Argument Workhorses)** (Impact: 29.3)
  * `_divide_spans` **(Stateful Encapsulated Methods)** (Impact: 28.8)
    * *Intent:* """Divide content from a list of offset to cut. Args: offsets: A tuple of indices in to the text. Re...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 258 instances
* *State Mutation (weighted view):* 816
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 257`, Structural Keywords (return/def/void/export) `structural_boundaries: 268`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 300`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 68`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 66`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.13
  * `Betweenness (structural):` 0.001393 | `Closeness (structural):` 0.287697
  * `Imports (Out-Degree: 11):` __future__, functools, operator, re, rich._wrap, rich.cells, rich.console, rich.repr...
  * `Imported By (In-Degree: 32):` (Excluded from Brief to save tokens)

### `src/textual/screen.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.735)
- **Top Global Matches:** file_cluster_12: 7.735, file_cluster_5: 8.522, file_cluster_16: 9.011
- **Magnitude:** 1635.38 | **LOC:** 2234 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **60** in-repo importer(s); it depends on **42**; blast radius 7.844; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (94.9%), Concurrency Surface (formerly Concurrency) (88.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 29.5858% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_forward_event` **(Stateful Encapsulated Methods)** (Impact: 73.6)
  * `_refresh_layout` **(Many-Argument Workhorses)** (Impact: 44.0)
    * *Intent:* """Refresh the layout (can change size and positions of widgets)."""
  * `_move_focus` **(Many-Argument Workhorses)** (Impact: 33.4)
  * `_check_auto_scroll` **(Many-Argument Workhorses)** (Impact: 32.1)
  * `_handle_mouse_move` **(Stateful Encapsulated Methods)** (Impact: 28.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 197 instances
* *Async & Concurrency (weighted view):* 69
* *State Mutation (weighted view):* 651
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 259`, Structural Keywords (return/def/void/export) `structural_boundaries: 307`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 98`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 257`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 75`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 122`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.844
  * `Betweenness (structural):` 0.004844 | `Closeness (structural):` 0.290855
  * `Imports (Out-Degree: 39):` __future__, asyncio, functools, operator, rich.console, rich.repr, rich.style, textual...
  * `Imported By (In-Degree: 60):` (Excluded from Brief to save tokens)

### `src/textual/css/_styles_builder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.835)
- **Top Global Matches:** file_cluster_5: 6.835, file_cluster_12: 8.195, file_cluster_7: 10.186
- **Magnitude:** 1380.38 | **LOC:** 1317 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **22**; blast radius 0.6; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.8%), Complexity Load (formerly Cognitive Load) (63.3%)
- **Documentation Coverage:** 91.8919% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_hatch` **(Many-Argument Workhorses)** (Impact: 37.7)
  * `process_color` **(Many-Argument Workhorses)** (Impact: 28.1)
    * *Intent:* """Processes a simple color declaration."""
  * `process_transition` **(Many-Argument Workhorses)** (Impact: 27.1)
  * `_parse_border` **(Stateful Encapsulated Methods)** (Impact: 21.9)
  * `process_keyline` **(Many-Argument Workhorses)** (Impact: 19.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 183 instances
* *State Mutation (weighted view):* 639
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 202`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 50`, State Mutation `state_mutation: 273`
* *Architecture:* Public / Exported Surface `api: 67`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.6
  * `Betweenness (structural):` 0.001305 | `Closeness (structural):` 0.171058
  * `Imports (Out-Degree: 19):` __future__, rich.repr, textual._border, textual._cells, textual._duration, textual._easing, textual.color, textual.css._error_tools...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/textual/widgets/_markdown.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.727)
- **Top Global Matches:** file_cluster_12: 7.727, file_cluster_5: 8.079, file_cluster_16: 9.718
- **Magnitude:** 1336.22 | **LOC:** 1669 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **28** in-repo importer(s); it depends on **29**; blast radius 1.93; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.8%), Connectivity (formerly Api Exposure) (54.3%)
- **Documentation Coverage:** 43.3962% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse_markdown` **(Many-Argument Workhorses)** (Impact: 58.1)
    * *Intent:* """Create a stream of MarkdownBlock widgets from markdown. Args: tokens: List of tokens. Yields: Wid...
  * `_token_to_content` **(Many-Argument Workhorses)** (Impact: 31.9)
    * *Intent:* """Convert an inline token to Textual Content. Args: token: A markdown token. Returns: Content insta...
  * `append` **(Stateful Encapsulated Methods)** (Impact: 27.6)
    * *Intent:* """Append to markdown. Args: markdown: A fragment of markdown to be appended. Returns: An optionally...
  * `update` **(Stateful Encapsulated Methods)** (Impact: 20.7)
    * *Intent:* """Update the document with new Markdown. Args: markdown: A string containing Markdown. Returns: An ...
  * `await_append` **(Defensive Guards)** (Impact: 15.2)
    * *Intent:* """Append new markdown widgets."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 49 instances
* *Amplified Cascading Flux:* 109 instances
* *Async & Concurrency (weighted view):* 311
* *State Mutation (weighted view):* 436
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 126`, Structural Keywords (return/def/void/export) `structural_boundaries: 280`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 218`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 102`, Async & Concurrency `concurrency: 66`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 101`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.93
  * `Betweenness (structural):` 0.001581 | `Closeness (structural):` 0.241539
  * `Imports (Out-Degree: 20):` __future__, asyncio, contextlib, functools, markdown_it, markdown_it.token, pathlib, re...
  * `Imported By (In-Degree: 28):` (Excluded from Brief to save tokens)

### `src/textual/_compositor.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.686)
- **Top Global Matches:** file_cluster_4: 6.686, file_cluster_12: 10.67, file_cluster_5: 11.245
- **Magnitude:** 1208.7 | **LOC:** 1270 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **19**; blast radius 1.11; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.5%), Complexity Load (formerly Cognitive Load) (37.7%), Connectivity (formerly Api Exposure) (29.0%)
- **Documentation Coverage:** 35.8209% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_widget` **(Many-Argument Workhorses)** (Impact: 104.6)
  * `_arrange_root` **(Many-Argument Workhorses)** (Impact: 78.6)
  * `__rich_console__` **(Many-Argument Workhorses)** (Impact: 36.4)
  * `get_widget_and_offset_at` **(Many-Argument Workhorses)** (Impact: 31.3)
  * `_get_renders` **(Many-Argument Workhorses)** (Impact: 22.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 172 instances
* *State Mutation (weighted view):* 580
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 163`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 236`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 38`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.11
  * `Betweenness (structural):` 0.000734 | `Closeness (structural):` 0.264308
  * `Imports (Out-Degree: 11):` __future__, operator, rich.cells, rich.console, rich.control, rich.repr, rich.segment, rich.style...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/textual/dom.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.04)
- **Top Global Matches:** file_cluster_5: 7.04, file_cluster_12: 8.05, file_cluster_0: 9.312
- **Magnitude:** 1185.36 | **LOC:** 1917 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **276** in-repo importer(s); it depends on **44**; blast radius 36.831; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.6%), Guard Balance (formerly Safety Score) (68.4%)
- **Documentation Coverage:** 35.1931% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `query_one` **(Many-Argument Workhorses)** (Impact: 37.6)
  * `query_exactly_one` **(Many-Argument Workhorses)** (Impact: 31.3)
  * `data_bind` **(Many-Argument Workhorses)** (Impact: 20.4)
  * `query_ancestor` **(Defensive Guards)** (Impact: 17.9)
  * `__init_subclass__` **(Many-Argument Workhorses)** (Impact: 17.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 146 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 460
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 162`, Structural Keywords (return/def/void/export) `structural_boundaries: 351`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 112`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 168`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 110`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 56`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 106`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 36.831
  * `Betweenness (structural):` 0.008301 | `Closeness (structural):` 0.338186
  * `Imports (Out-Degree: 27):` __future__, _typeshed, functools, inspect, re, rich.columns, rich.console, rich.highlighter...
  * `Imported By (In-Degree: 276):` (Excluded from Brief to save tokens)

### `src/textual/widgets/_tree.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.964)
- **Top Global Matches:** file_cluster_16: 7.964, file_cluster_12: 8.053, file_cluster_15: 8.346
- **Magnitude:** 1156.0 | **LOC:** 1601 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **19**; blast radius 2.809; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.6%), Connectivity (formerly Api Exposure) (49.2%)
- **Documentation Coverage:** 29.8969% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_render_line` **(Many-Argument Workhorses)** (Impact: 77.3)
  * `add` **(Many-Argument Workhorses)** (Impact: 37.7)
  * `add_json` **(Many-Argument Workhorses)** (Impact: 20.2)
    * *Intent:* """Adds JSON data to a node. Args: json_data: An object decoded from JSON. node: Node to add data to...
  * `watch_cursor_line` **(Stateful Encapsulated Methods)** (Impact: 19.4)
  * `_build` **(Stateful Encapsulated Methods)** (Impact: 19.3)
    * *Intent:* """Builds the tree by traversing nodes, and creating tree lines."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 126 instances
* *Async & Concurrency (weighted view):* 20
* *State Mutation (weighted view):* 473
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 133`, Structural Keywords (return/def/void/export) `structural_boundaries: 235`, Calls & Signatures With Arguments `args: 111`, Function Declarations `func_start: 111`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 221`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 93`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 113`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.809
  * `Betweenness (structural):` 0.001334 | `Closeness (structural):` 0.271345
  * `Imports (Out-Degree: 18):` __future__, dataclasses, rich.highlighter, rich.repr, rich.style, rich.text, textual, textual._immutable_sequence_view...
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `tests/test_reactive.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.85)
- **Top Global Matches:** file_cluster_12: 7.85, file_cluster_5: 9.175, file_cluster_15: 10.211
- **Magnitude:** 894.78 | **LOC:** 843 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (48.1%), Complexity Load (formerly Cognitive Load) (27.7%), Connectivity (formerly Api Exposure) (13.9%)
- **Documentation Coverage:** 73.913% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_public_and_private_validate_order` **(C Struct Operations)** (Impact: 4.0)
    * *Intent:* """The private validate should be called first."""
  * `validate_value` **(Parameter Forwarders)** (Impact: 3.7)
  * `_validate_value` **(Encapsulated Accessors)** (Impact: 3.7)
  * `test_watch_compute` **(Defensive Guards)** (Impact: 3.5)
    * *Intent:* """Check that watching a computed attribute works."""
  * `test_reactive_inheritance` **(Defensive Guards)** (Impact: 3.1)
    * *Intent:* """Check that inheritance works as expected for reactives."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 63 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 388
* *State Mutation (weighted view):* 178
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 320`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 98`, Class / Struct Declarations `class_start: 45`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 174`, Duplicated Logic `duplicate_logic: 22`, Unreferenced Definitions `unreferenced_by_name: 53`
* *Architecture:* Public / Exported Surface `api: 131`, Async & Concurrency `concurrency: 73`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 95`, Documentation Blocks `doc: 24`, Test Assertions `test: 38`, Resource Cleanup (close/free/dispose) `cleanup: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` __future__, asyncio, pytest, textual.app, textual.message, textual.message_pump, textual.reactive, textual.widget
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_widget.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.893)
- **Top Global Matches:** file_cluster_15: 7.893, file_cluster_11: 8.083, file_cluster_12: 8.717
- **Magnitude:** 893.08 | **LOC:** 769 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 0.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (42.5%), Guard Balance (formerly Safety Score) (40.4%), Complexity Load (formerly Cognitive Load) (40.0%)
- **Documentation Coverage:** 85.034% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_compose_order` **(Defensive Guards)** (Impact: 7.1)
  * `test_sort_children_no_key` **(Defensive Guards)** (Impact: 5.8)
    * *Intent:* """Test sorting with no key."""
  * `test_sort_children` **(Defensive Guards)** (Impact: 5.7)
    * *Intent:* """Test the sort_children method."""
  * `test_of_type` **(Defensive Guards)** (Impact: 4.2)
  * `compose` **(Type Conversions)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 80 instances
* *Amplified Cascading Flux:* 8 instances
* *Api Near Db Sink:* 3 instances
* *Async & Concurrency (weighted view):* 497
* *State Mutation (weighted view):* 143
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 334`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 127`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 47`
* *Architecture:* Public / Exported Surface `api: 98`, Async & Concurrency `concurrency: 97`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 98`, Documentation Blocks `doc: 11`, Test Assertions `test: 61`, Resource Cleanup (close/free/dispose) `cleanup: 54`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 28):` operator, pytest, textual, textual._node_list, textual.app, textual.containers, textual.content, textual.css.errors...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_tabbed_content.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.756)
- **Top Global Matches:** file_cluster_11: 7.756, file_cluster_15: 7.818, file_cluster_12: 9.043
- **Magnitude:** 881.38 | **LOC:** 917 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (43.7%), Guard Balance (formerly Safety Score) (33.2%), Connectivity (formerly Api Exposure) (14.5%)
- **Documentation Coverage:** 90.8163% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_tabbed_content_switch_via_ui` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* """Check tab navigation via the user interface."""
  * `test_tabbed_content_add_before_pane` **(Defensive Guards)** (Impact: 3.2)
  * `test_tabbed_content_add_after_pane` **(Defensive Guards)** (Impact: 3.2)
  * `test_tabbed_content_switch_via_code` **(Defensive Guards)** (Impact: 3.0)
    * *Intent:* """Check tab navigation via code."""
  * `test_tabbed_content_add_before_id` **(Defensive Guards)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 65 instances
* *Async & Concurrency (weighted view):* 475
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 515`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 98`, Class / Struct Declarations `class_start: 40`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 73`, Duplicated Logic `duplicate_logic: 43`, Unreferenced Definitions `unreferenced_by_name: 43`
* *Architecture:* Public / Exported Surface `api: 138`, Async & Concurrency `concurrency: 150`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 143`, Documentation Blocks `doc: 9`, Test Assertions `test: 50`, Resource Cleanup (close/free/dispose) `cleanup: 119`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` __future__, pytest, textual.app, textual.reactive, textual.widgets, textual.widgets._tabbed_content
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/textual/widgets/_input.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.304)
- **Top Global Matches:** file_cluster_16: 6.304, file_cluster_15: 6.754, file_cluster_13: 7.931
- **Magnitude:** 878.62 | **LOC:** 1124 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **79** in-repo importer(s); it depends on **24**; blast radius 3.445; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (78.0%), Guard Balance (formerly Safety Score) (74.7%)
- **Documentation Coverage:** 21.374% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 54.9)
  * `render_line` **(Many-Argument Workhorses)** (Impact: 27.4)
  * `replace` **(Many-Argument Workhorses)** (Impact: 24.2)
    * *Intent:* """Replace the text between the start and end locations with the given text. Args: text: Text to rep...
  * `action_cursor_right` **(Compute Cores)** (Impact: 14.8)
    * *Intent:* """Accept an auto-completion or move the cursor one position to the right. Args: select: If `True`, ...
  * `action_cursor_right_word` **(Compute Cores)** (Impact: 13.3)
    * *Intent:* """Move the cursor right to the start of a word. Args: select: If `True`, select the text between th...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 113 instances
* *Async & Concurrency (weighted view):* 27
* *State Mutation (weighted view):* 382
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 170`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 156`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 66`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 87`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.445
  * `Betweenness (structural):` 0.001624 | `Closeness (structural):` 0.263782
  * `Imports (Out-Degree: 18):` __future__, dataclasses, re, rich.cells, rich.console, rich.highlighter, rich.text, textual...
  * `Imported By (In-Degree: 79):` (Excluded from Brief to save tokens)

### `src/textual/strip.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.845)
- **Top Global Matches:** file_cluster_4: 7.845, file_cluster_12: 8.724, file_cluster_5: 9.099
- **Magnitude:** 799.54 | **LOC:** 818 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **15**; blast radius 4.12; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.7%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (65.9%)
- **Documentation Coverage:** 36.5854% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `align` **(Many-Argument Workhorses)** (Impact: 66.9)
  * `crop` **(Many-Argument Workhorses)** (Impact: 34.9)
    * *Intent:* """Crop a strip between two cell positions. Args: start: The start cell position (inclusive). end: T...
  * `join` **(Compute Cores)** (Impact: 25.4)
    * *Intent:* """Join a number of strips into one. Args: strips: An iterable of Strips. Returns: A new combined st...
  * `text_align` **(Compute Cores)** (Impact: 21.6)
  * `adjust_cell_length` **(Many-Argument Workhorses)** (Impact: 20.7)
    * *Intent:* """Adjust the cell length, possibly truncating or extending. Args: cell_length: New desired cell len...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 118 instances
* *State Mutation (weighted view):* 369
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 121`, Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 133`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 31`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.12
  * `Betweenness (structural):` 0.00063 | `Closeness (structural):` 0.23091
  * `Imports (Out-Degree: 7):` __future__, functools, rich.cells, rich.color, rich.console, rich.measure, rich.repr, rich.segment...
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `src/textual/css/styles.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.519)
- **Top Global Matches:** file_cluster_12: 7.519, file_cluster_5: 8.404, file_cluster_15: 9.692
- **Magnitude:** 791.52 | **LOC:** 1529 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **23**; blast radius 5.902; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (73.5%), Guard Balance (formerly Safety Score) (63.5%)
- **Documentation Coverage:** 41.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `css_lines` **(Compute Cores)** (Impact: 148.2)
  * `_get_border_css_lines` **(Many-Argument Workhorses)** (Impact: 22.6)
  * `__textual_animation__` **(Many-Argument Workhorses)** (Impact: 22.1)
  * `refresh` **(Many-Argument Workhorses)** (Impact: 18.0)
  * `extract_rules` **(Many-Argument Workhorses)** (Impact: 10.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 48 instances
* *State Mutation (weighted view):* 264
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 140`, Structural Keywords (return/def/void/export) `structural_boundaries: 188`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 168`
* *Architecture:* Public / Exported Surface `api: 68`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 105`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.902
  * `Betweenness (structural):` 0.002588 | `Closeness (structural):` 0.238281
  * `Imports (Out-Degree: 14):` __future__, dataclasses, functools, operator, rich.repr, rich.style, textual._animator, textual._types...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `src/textual/css/_style_properties.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.334)
- **Top Global Matches:** file_cluster_5: 6.334, file_cluster_12: 7.566, file_cluster_7: 9.728
- **Magnitude:** 786.84 | **LOC:** 1259 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **24**; blast radius 0.568; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (81.6%), Guard Balance (formerly Safety Score) (65.3%), Complexity Load (formerly Cognitive Load) (46.6%)
- **Documentation Coverage:** 81.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__set__` **(Many-Argument Workhorses)** (Impact: 30.9)
  * `__set__` **(Many-Argument Workhorses)** (Impact: 30.7)
    * *Intent:* """Set the string property and ensure it is in the set of allowed values. Args: obj: The `Styles` ob...
  * `__set__` **(Many-Argument Workhorses)** (Impact: 26.6)
  * `__set__` **(Many-Argument Workhorses)** (Impact: 26.1)
    * *Intent:* """Set the style using a style flag string. Args: obj: The ``Styles`` object. style_flags: The style...
  * `__set__` **(Many-Argument Workhorses)** (Impact: 22.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 257
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 133`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 119`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Documentation Blocks `doc: 56`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.568
  * `Betweenness (structural):` 0.000966 | `Closeness (structural):` 0.17139
  * `Imports (Out-Degree: 18):` __future__, operator, rich.errors, rich.repr, rich.style, textual._border, textual._cells, textual.canvas...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/textual/geometry.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.479)
- **Top Global Matches:** file_cluster_12: 7.479, file_cluster_0: 8.039, file_cluster_5: 8.159
- **Magnitude:** 757.68 | **LOC:** 1488 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **85** in-repo importer(s); it depends on **8**; blast radius 23.184; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.4%)
- **Documentation Coverage:** 16.9492% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constrain` **(Many-Argument Workhorses)** (Impact: 23.4)
  * `get_scroll_to_visible` **(Many-Argument Workhorses)** (Impact: 20.5)
  * `selection_bounds` **(Many-Argument Workhorses)** (Impact: 19.6)
    * *Intent:* """Get a shape that would be constructed by a user selecting text between two points. The shape woul...
  * `intersection` **(Compute Cores)** (Impact: 16.7)
    * *Intent:* """Get the overlapping portion of the two regions. Args: region: A region that overlaps this region....
  * `clamp` **(Compute Cores)** (Impact: 15.6)
    * *Intent:* """Restrict a value to a given range. If `value` is less than the minimum, return the minimum. If `v...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 261
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 238`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 123`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 86`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 103`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 23.184
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.312284
  * `Imports (Out-Degree: 0):` __future__, functools, operator, os, rich.repr, textual_speedups, typing, typing_extensions
  * `Imported By (In-Degree: 85):` (Excluded from Brief to save tokens)

### `src/textual/message_pump.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.109)
- **Top Global Matches:** file_cluster_5: 7.109, file_cluster_12: 7.847, file_cluster_7: 9.968
- **Magnitude:** 748.78 | **LOC:** 921 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **90** in-repo importer(s); it depends on **26**; blast radius 15.828; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.0%)
- **Documentation Coverage:** 31.5789% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_dispatch_methods` **(Many-Argument Workhorses)** (Impact: 42.9)
  * `__new__` **(Many-Argument Workhorses)** (Impact: 28.8)
  * `_on_message` **(Stateful Encapsulated Methods)** (Impact: 18.8)
    * *Intent:* """Called to process a message. Args: message: A Message object. """
  * `_process_messages_loop` **(Stateful Encapsulated Methods)** (Impact: 18.6)
    * *Intent:* """Process messages until the queue is closed."""
  * `_close_messages` **(Stateful Encapsulated Methods)** (Impact: 16.6)
    * *Intent:* """Close message queue, and optionally wait for queue to finish processing."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 28 instances
* *Amplified Cascading Flux:* 56 instances
* *Async & Concurrency (weighted view):* 196
* *State Mutation (weighted view):* 189
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 235`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 77`
* *Architecture:* Public / Exported Surface `api: 36`, Async & Concurrency `concurrency: 56`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 48`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 15.828
  * `Betweenness (structural):` 0.002217 | `Closeness (structural):` 0.300589
  * `Imports (Out-Degree: 19):` __future__, asyncio, contextlib, functools, textual, textual._callback, textual._compat, textual._context...
  * `Imported By (In-Degree: 90):` (Excluded from Brief to save tokens)

### `tests/text_area/test_edit_via_bindings.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.055)
- **Top Global Matches:** file_cluster_13: 7.055, file_cluster_11: 7.494, file_cluster_15: 7.598
- **Magnitude:** 641.4 | **LOC:** 566 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (43.6%), Connectivity (formerly Api Exposure) (10.6%)
- **Documentation Coverage:** 77.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_cut` **(Defensive Guards)** (Impact: 2.8)
  * `test_tab_with_spaces_goes_to_tab_stop` **(Defensive Guards)** (Impact: 2.6)
  * `test_deletion_with_non_empty_selection` **(Defensive Guards)** (Impact: 2.6)
    * *Intent:* """When there's a selection, pressing backspace or delete should delete everything that is selected ...
  * `test_delete_word_left` **(Defensive Guards)** (Impact: 2.5)
  * `test_delete_word_left_with_tabs` **(Defensive Guards)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 78 instances
* *Async & Concurrency (weighted view):* 468
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 84`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* Public / Exported Surface `api: 28`, Async & Concurrency `concurrency: 78`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 7`, Test Assertions `test: 41`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` pytest, textual.app, textual.events, textual.widgets, textual.widgets.text_area
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/textual/widgets/_masked_input.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.254)
- **Top Global Matches:** file_cluster_15: 6.254, file_cluster_16: 6.576, file_cluster_12: 7.199
- **Magnitude:** 630.26 | **LOC:** 708 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **14**; blast radius 0.934; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (78.0%), Connectivity (formerly Api Exposure) (53.1%), Complexity Load (formerly Cognitive Load) (37.2%)
- **Documentation Coverage:** 4.3478% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 29.2)
    * *Intent:* """Initialise the mask enforcer, which is also a subclass of `Validator`. Args: input: The `MaskedIn...
  * `insert_text_at_cursor` **(Many-Argument Workhorses)** (Impact: 28.7)
    * *Intent:* """Inserts `text` at current cursor position. If not present in `text`, any expected separator is au...
  * `delete_at_position` **(Compute Cores)** (Impact: 17.1)
    * *Intent:* """Deletes character at `position`. Args: position: Position within the control value where to delet...
  * `render_line` **(Compute Cores)** (Impact: 15.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 14.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 92 instances
* *State Mutation (weighted view):* 301
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 117`
* *Architecture:* Public / Exported Surface `api: 35`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 49`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.934
  * `Betweenness (structural):` 0.000186 | `Closeness (structural):` 0.239249
  * `Imports (Out-Degree: 8):` __future__, dataclasses, enum, re, rich.console, rich.segment, rich.text, textual...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `tests/test_screens.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.26)
- **Top Global Matches:** file_cluster_12: 7.26, file_cluster_11: 9.421, file_cluster_15: 9.522
- **Magnitude:** 629.74 | **LOC:** 626 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (39.4%), Complexity Load (formerly Cognitive Load) (36.8%), Connectivity (formerly Api Exposure) (13.8%)
- **Documentation Coverage:** 76.3441% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_screens` **(Defensive Guards)** (Impact: 5.5)
  * `test_worker_cancellation` **(Annotated & Test Methods)** (Impact: 3.9)
    * *Intent:* """Regression test for https://github.com/Textualize/textual/issues/4884 The MRE below was pushing a...
  * `test_auto_focus_on_screen_if_app_auto_focus_is_none` **(Defensive Guards)** (Impact: 3.1)
    * *Intent:* """Setting app.AUTO_FOCUS = `None` means it is not taken into consideration."""
  * `test_auto_focus_on_screen_if_app_auto_focus_is_disabled` **(Defensive Guards)** (Impact: 3.1)
    * *Intent:* """Setting app.AUTO_FOCUS = `None` means it is not taken into consideration."""
  * `test_mouse_move_event_bubbles_to_screen_from_widget` **(Interface Declarations)** (Impact: 2.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 57 instances
* *Async & Concurrency (weighted view):* 359
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 267`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 38`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 84`, Duplicated Logic `duplicate_logic: 15`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 84`, Async & Concurrency `concurrency: 74`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 86`, Documentation Blocks `doc: 11`, Test Assertions `test: 31`, Resource Cleanup (close/free/dispose) `cleanup: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.209
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` __future__, asyncio, pytest, sys, textual, textual.app, textual.containers, textual.events...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/test_binding_inheritance.py` (PYTHON) | Magnitude: 264.44 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 201), Structural Keywords (return/def/void/export) (structural_boundaries: 162), Public / Exported Surface (api: 79), Variable Declarations (core_var_decl: 60)
- `tests/input/test_input_validation.py` (PYTHON) | Magnitude: 265.98 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 162), Structural Keywords (return/def/void/export) (structural_boundaries: 103), Defensive Checks (assert/try/guards) (safety: 42), Async & Concurrency (concurrency: 38)
- `tests/test_geometry.py` (PYTHON) | Magnitude: 253.8 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 470), Structural Keywords (return/def/void/export) (structural_boundaries: 308), Defensive Checks (assert/try/guards) (safety: 202), Test Assertions (test: 109)
- `tests/test_tabbed_content.py` (PYTHON) | Magnitude: 881.38 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 672), Structural Keywords (return/def/void/export) (structural_boundaries: 515), Async & Concurrency (concurrency: 150), Defensive Checks (assert/try/guards) (safety: 143)
- `tests/test_case.py` (PYTHON) | Magnitude: 2.16 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Defensive Checks (assert/try/guards) (safety: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/textual/css/tokenize.py` (PYTHON) | Magnitude: 168.32 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 209), Variable Declarations (core_var_decl: 139), snake_case Names (design_snake_case: 110), State Mutation (state_mutation: 62)
- `src/textual/renderables/text_opacity.py` (PYTHON) | Magnitude: 82.46 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Variable Declarations (core_var_decl: 15), State Mutation (state_mutation: 14)
- `src/textual/worker.py` (PYTHON) | Magnitude: 307.1 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 233), Structural Keywords (return/def/void/export) (structural_boundaries: 104), Documentation Blocks (doc: 45), State Mutation (state_mutation: 42)
- `src/textual/_tree_sitter.py` (PYTHON) | Magnitude: 32.72 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 7), Defensive Checks (assert/try/guards) (safety: 6)
- `tests/workers/test_worker_manager.py` (PYTHON) | Magnitude: 139.68 | Delta: **0.151** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Public / Exported Surface (api: 22), Defensive Checks (assert/try/guards) (safety: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/test_tooltips.py` (PYTHON) | Magnitude: 75.56 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 79), Space Indentation (indent_spaces: 66), Async & Concurrency (concurrency: 36), Defensive Checks (assert/try/guards) (safety: 26)
- `tests/test_markup.py` (PYTHON) | Magnitude: 14.32 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 174), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 14)
- `tests/test_keys.py` (PYTHON) | Magnitude: 58.94 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Defensive Checks (assert/try/guards) (safety: 18), Async & Concurrency (concurrency: 10)
- `tests/test_cache.py` (PYTHON) | Magnitude: 104.52 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 176), Structural Keywords (return/def/void/export) (structural_boundaries: 99), Defensive Checks (assert/try/guards) (safety: 85), State Mutation (state_mutation: 45)
- `src/textual/__init__.py` (PYTHON) | Magnitude: 131.6 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Variable Declarations (core_var_decl: 31), snake_case Names (design_snake_case: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `src/textual/_types.py` (PYTHON) | Magnitude: 22.86 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Generics & Type Parameters (generics: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 15), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/textual/_files.py` (PYTHON) | Magnitude: 22.46 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Variable Declarations (core_var_decl: 5), State Mutation (state_mutation: 4)
- `tests/input/test_input_restrict.py` (PYTHON) | Magnitude: 136.9 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 116), Space Indentation (indent_spaces: 114), Defensive Checks (assert/try/guards) (safety: 63), Regex & String Matching (regex_execution: 43)
- `tests/tree/test_tree_node_parent.py` (PYTHON) | Magnitude: 11.56 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 6), Defensive Checks (assert/try/guards) (safety: 3), State Mutation (state_mutation: 3)
- `tests/command_palette/test_declare_sources.py` (PYTHON) | Magnitude: 56.72 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 54), Space Indentation (indent_spaces: 42), Public / Exported Surface (api: 21), Defensive Checks (assert/try/guards) (safety: 16)
- `tests/test_version.py` (PYTHON) | Magnitude: 4.44 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Space Indentation (indent_spaces: 4), Defensive Checks (assert/try/guards) (safety: 3), State Mutation (state_mutation: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/textual/widgets/_switch.py` (PYTHON) | Magnitude: 69.0 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Variable Declarations (core_var_decl: 23), snake_case Names (design_snake_case: 16)
- `src/textual/widgets/_tabs.py` (PYTHON) | Magnitude: 484.68 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 430), Structural Keywords (return/def/void/export) (structural_boundaries: 162), State Mutation (state_mutation: 76), Documentation Blocks (doc: 75)
- `src/textual/widgets/_tree.py` (PYTHON) | Magnitude: 1156.0 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 878), Structural Keywords (return/def/void/export) (structural_boundaries: 235), State Mutation (state_mutation: 221), Variable Declarations (core_var_decl: 208)
- `src/textual/document/_edit.py` (PYTHON) | Magnitude: 85.12 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), State Mutation (state_mutation: 22), Variable Declarations (core_var_decl: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/textual/widgets/__init__.pyi` (PYTHON) | Magnitude: 15.84 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 126), Imports & Includes (import: 42), TODO / Stub Markers (planned_debt: 1)
- `src/textual/types.py` (PYTHON) | Magnitude: 17.94 | Delta: **0.14** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Imports & Includes (import: 12), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/css/test_mega_stylesheet.py` (PYTHON) | Magnitude: 3.44 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 4), Imports & Includes (import: 2), Calls & Signatures With Arguments (args: 1)
- `tests/test_eta.py` (PYTHON) | Magnitude: 15.22 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Defensive Checks (assert/try/guards) (safety: 22), Calls & Signatures With Arguments (args: 4)
- `tests/test_features.py` (PYTHON) | Magnitude: 14.06 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Defensive Checks (assert/try/guards) (safety: 12), State Mutation (state_mutation: 4)
- `src/textual/widgets/_label.py` (PYTHON) | Magnitude: 12.54 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 10)
- `tests/test_duration.py` (PYTHON) | Magnitude: 2.72 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 8), Defensive Checks (assert/try/guards) (safety: 6), Test Assertions (test: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `src/textual/notifications.py` (PYTHON) | Magnitude: 37.3 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Documentation Blocks (doc: 19), Public / Exported Surface (api: 13)
- `tests/test_widget_visibility.py` (PYTHON) | Magnitude: 34.08 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Public / Exported Surface (api: 7), Calls & Signatures With Arguments (args: 5)
- `tests/input/test_input_messages.py` (PYTHON) | Magnitude: 81.98 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 49), Space Indentation (indent_spaces: 36), Async & Concurrency (concurrency: 20), Calls & Signatures With Arguments (args: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/textual/style.py` (PYTHON) | Magnitude: 241.6 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 386), Structural Keywords (return/def/void/export) (structural_boundaries: 79), Branches & Conditionals (branch: 78), Variable Declarations (core_var_decl: 75)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tests/test_rlock.py` (PYTHON) | Magnitude: 106.7 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Async & Concurrency (concurrency: 16), Defensive Checks (assert/try/guards) (safety: 10)
- `tests/suggester/test_suggester.py` (PYTHON) | Magnitude: 189.14 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Async & Concurrency (concurrency: 23), State Mutation (state_mutation: 20)
- `tests/notifications/test_notifications.py` (PYTHON) | Magnitude: 43.0 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Defensive Checks (assert/try/guards) (safety: 15), Variable Declarations (core_var_decl: 15)
- `tests/test_paste.py` (PYTHON) | Magnitude: 62.24 | Delta: **0.15** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Public / Exported Surface (api: 9), Calls & Signatures With Arguments (args: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/textual/widget.py` -> **Will McGugan** (96.0% isolated ownership) | Magnitude: 3393.8
- `src/textual/app.py` -> **Will McGugan** (100.0% isolated ownership) | Magnitude: 3181.4
- `tests/snapshot_tests/test_snapshots.py` -> **Will McGugan** (100.0% isolated ownership) | Magnitude: 2494.36
- `src/textual/widgets/_data_table.py` -> **Will McGugan** (100.0% isolated ownership) | Magnitude: 2201.8
- `src/textual/widgets/_text_area.py` -> **Will McGugan** (100.0% isolated ownership) | Magnitude: 1827.32

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/textual/app.py` -> **Severity: 3.709** (Bridge: 0.0371 * Flux: 99.9983%)
- `src/textual/widgets/__init__.py` -> **Severity: 1.633** (Bridge: 0.0279 * Flux: 58.5428%)
- `src/textual/widget.py` -> **Severity: 1.305** (Bridge: 0.0131 * Flux: 99.9998%)
- `src/textual/dom.py` -> **Severity: 0.83** (Bridge: 0.0083 * Flux: 100.0%)
- `src/textual/widgets/_text_area.py` -> **Severity: 0.486** (Bridge: 0.0049 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/textual/app.py` -> **Severity: 29.235** (Embedded: 0.4624 * Error Risk: 63.2216%)
- `src/textual/dom.py` -> **Severity: 23.119** (Embedded: 0.3382 * Error Risk: 68.3623%)
- `src/textual/_types.py` -> **Severity: 22.904** (Embedded: 0.2863 * Error Risk: 80.0%)
- `src/textual/content.py` -> **Severity: 22.649** (Embedded: 0.2877 * Error Risk: 78.7243%)
- `src/textual/compose.py` -> **Severity: 21.921** (Embedded: 0.274 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/textual/widgets/__init__.py` -> **Severity: 2832.5** (Blast Radius: 28.325 * Doc Risk: 100.0%)
- `src/textual/app.py` -> **Severity: 1520.339** (Blast Radius: 48.546 * Doc Risk: 31.3175%)
- `src/textual/_types.py` -> **Severity: 1406.6** (Blast Radius: 14.066 * Doc Risk: 100.0%)
- `src/textual/dom.py` -> **Severity: 1296.197** (Blast Radius: 36.831 * Doc Risk: 35.1931%)
- `src/textual/widget.py` -> **Severity: 954.793** (Blast Radius: 23.589 * Doc Risk: 40.4762%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 24049 call pairs -- scoped 64.3%, unique 0.0%, ambiguous 12.2%, external 23.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 24001 | 64.3% | 0.0% | 12.3% | 23.4% |
| typescript | 32 | 6.2% | 0.0% | 0.0% | 93.8% |
| embedded_python | 12 | 75.0% | 0.0% | 8.3% | 16.7% |
| html | 4 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 939 source files by call graph, 0 headers by include count, 479 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/textual/app.py` | 219 (+455 possible) | 1197 | 288 |
| `src/textual/widgets/_label.py` | 183 (+2 possible) | 306 | 11 |
| `src/textual/widgets/_static.py` | 116 (+16 possible) | 131 | 1 |
| `src/textual/widget.py` | 85 (+88 possible) | 225 | 321 |
| `src/textual/reactive.py` | 74 | 47 | 32 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| rich | 170 | 373 | 0 |
| pytest | 121 | 121 | 0 |
| typing_extensions | 68 | 68 | 0 |
| httpx | 8 | 8 | 0 |
| textual_dev | 6 | 7 | 0 |
| pytz | 3 | 3 | 0 |
| _typeshed | 2 | 2 | 0 |
| markdown_it | 2 | 3 | 0 |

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
