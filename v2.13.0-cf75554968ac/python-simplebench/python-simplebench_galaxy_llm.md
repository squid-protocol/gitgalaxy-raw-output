# ARCHITECTURAL_BRIEF: python-simplebench
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/JerilynFranz/python-simplebench.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1296 analyzed artifact(s), 270416 LOC.
- **Load-bearing artifact:** `docs/_static/copybutton.js` -- 275 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `tests/factories/reporter/reporter_methods.py` -- pulls in 27 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `.env` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 1704 |
| Analyzed Artifacts (Scanned) | 1296 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 408 |
| Total LOC | 270416 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 76.1% |
| Dominant Lang | HTML |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6276 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.1608 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.756 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 9 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| HTML | 537 | 232251 | 41.4% |
| PLAINTEXT | 393 | 1 | 30.3% |
| PYTHON | 301 | 20999 | 23.2% |
| CSS | 28 | 13106 | 2.2% |
| JAVASCRIPT | 20 | 2354 | 1.5% |
| YAML | 4 | 72 | 0.3% |
| XML | 4 | 0 | 0.3% |
| JSON | 3 | 1554 | 0.2% |
| MARKDOWN | 2 | 0 | 0.2% |
| MAKEFILE | 1 | 21 | 0.1% |
| SHELL | 1 | 4 | 0.1% |
| BATCH | 1 | 52 | 0.1% |
| CSV | 1 | 2 | 0.1% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 1295 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 78%, Declarative / Non-Code 8%, Large Core Modules (2) 3%, Many-Argument Workhorses Files 3%, Large Core Modules 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 901 | 69.5% |
| Unknown | 1 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 394 | 30.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 408*

**Composition by Extension & Reason:**
- `.rst`: 193x Excluded (Unsupported Extension: '.rst')
- `.doctree`: 147x Excluded (Unsupported Extension: '.doctree')
- `.html`: 2x Excluded (ignored directory: log), 2x Packed Payload Guard (Impossible Density: 4.60 hits/line), 2x Packed Payload Guard (Impossible Density: 4.07 hits/line)
- `no_extension`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 51001 LOC), 1x Excluded (Unsupported Extension: '.code-workspace')
- `.svg`: 5x Excluded (Static Asset Blob without Intent: 1266 LOC), 3x Excluded (Machine-Generated Source Code Signature: 278 LOC)
- `.js`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Saturation: Line 2 exceeds 500 chars), 2x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.png`: 6x Excluded (Explicitly Denied Extension: '.png')
- `.map`: 6x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.css`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yaml`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 2x Excluded (ignored directory: .vscode)
- `.inv`: 2x Excluded (Unsupported Extension: '.inv')
- `.cfg`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ql`: 1x Excluded (Unsupported Extension: '.ql')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 78.4 | 5.8 | 5.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 88.4 | 47.7 | 49.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 1.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.1 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 16.8 | 12.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.9 | 0.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 18.7 | 9.3 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 48.2 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 67.4 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 164 | 50 | 0 | `tests/test_stats.py` |
| cleanup | 88 | 31 | 0 | `tests/test_decorators.py` |
| guards | 1219 | 215 | 1 | `tests/test_decorators.py` |
| danger | 1551 | 157 | 2 | `tests/test_case.py` |
| concurrency | 60 | 17 | 0 | `tests/timeout/test_timeout.py` |
| connectivity | 26903 | 796 | 48 | `docs/_static/styles/furo.css` |
| io | 91427 | 552 | 149 | `documentation/html/genindex.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 2 | 1 | 0 | `documentation/_helpers/doctest_utils.py` |
| time | 25 | 5 | 0 | `tests/test_timers.py` |
| serialization | 2 | 2 | 0 | `src/simplebench/reporters/csv/reporter/reporter.py` |
| regex | 182 | 17 | 0 | `docs/_static/language_data.js` |
| events | 18 | 10 | 0 | `docs/_static/copybutton.js` |
| tests | 435 | 48 | 0 | `tests/test_decorators.py` |
| docs | 11298 | 842 | 16 | `src/simplebench/reporters/reporter/exceptions/reporter.py` |
| debt | 141 | 51 | 0 | `src/simplebench/tasks.py` |
| mutation | 157378 | 821 | 300 | `documentation/html/genindex.html` |
| dead_code | 264 | 73 | 0 | `tests/test_decorators.py` |
| credential | 130 | 19 | 0 | `docs/source/simplebench.reporters.graph.matplotlib.enums.html` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 32162 | 540 | 60 | `docs/reports/rich_table_report.html` |
| ui | 16383 | 582 | 27 | `docs/source/simplebench.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `documentation/html/genindex.html` (Hits: 3512)
- `docs/genindex.html` (Hits: 3496)
- `documentation/html/source/simplebench.html` (Hits: 2811)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **copybutton.js** (`docs/_static/copybutton.js`) — 275 inbound connections
2. **design-tabs.js** (`docs/_static/design-tabs.js`) — 275 inbound connections
3. **doctools.js** (`docs/_static/doctools.js`) — 275 inbound connections
4. **documentation_options.js** (`docs/_static/documentation_options.js`) — 275 inbound connections
5. **sphinx_highlight.js** (`docs/_static/sphinx_highlight.js`) — 275 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **reporter_methods.py** (`tests/factories/reporter/reporter_methods.py`) — 27 outbound dependencies
2. **reporter.py** (`src/simplebench/reporters/reporter/reporter.py`) — 24 outbound dependencies
3. **session.py** (`src/simplebench/session.py`) — 21 outbound dependencies
4. **test_reporter.py** (`tests/reporters/reporter/test_reporter.py`) — 21 outbound dependencies
5. **test_session.py** (`tests/test_session.py`) — 21 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `benchmark` **(Many-Argument Workhorses)** (@ `src/simplebench/decorators.py`) -> Impact: **117.8** | LOC: 294
- `render` **(Many-Argument Workhorses)** (@ `src/simplebench/reporters/rich_table/reporter/reporter.py`) -> Impact: **109.8** | LOC: 138
  * *Intent:* """Prints the benchmark results in a rich table format if available. It creates a :class:`~rich.table.Table` instance containing the benchmark results...
- `media` **(I/O & Config Routines)** (@ `docs/_static/pygments.css`) -> Impact: **96.7** | LOC: 174
  * *Intent:* .highlight .se { color: #79C0FF } /* Literal.String.Escape */ .highlight .sh { color: #79C0FF } /* Literal.String.Heredoc */ .highlight .si { color: #...
- `media` **(I/O & Config Routines)** (@ `documentation/html/_static/pygments.css`) -> Impact: **96.7** | LOC: 174
  * *Intent:* .highlight .se { color: #79C0FF } /* Literal.String.Escape */ .highlight .sh { color: #79C0FF } /* Literal.String.Heredoc */ .highlight .si { color: #...
- `render` **(Many-Argument Workhorses)** (@ `src/simplebench/reporters/csv/reporter/reporter.py`) -> Impact: **93.1** | LOC: 117
  * *Intent:* """Renders the benchmark results as tagged CSV data and returns it as a string. :param case: The :class:`~simplebench.case.Case` instance representing...
- `media` **(Compute Cores)** (@ `docs/_static/pygments.css`) -> Impact: **91.3** | LOC: 87
  * *Intent:* body[data-theme="dark"] .highlight .se { color: #ED9D13 } /* Literal.String.Escape */ body[data-theme="dark"] .highlight .sh { color: #ED9D13 } /* Lit...
- `media` **(Compute Cores)** (@ `documentation/html/_static/pygments.css`) -> Impact: **91.3** | LOC: 87
  * *Intent:* body[data-theme="dark"] .highlight .se { color: #ED9D13 } /* Literal.String.Escape */ body[data-theme="dark"] .highlight .sh { color: #ED9D13 } /* Lit...
- `__init__` **(Many-Argument Workhorses)** (@ `src/simplebench/case.py`) -> Impact: **78.1** | LOC: 221
- `dispatch_to_targets` **(Many-Argument Workhorses)** (@ `src/simplebench/reporters/reporter/mixins/_orchestration.py`) -> Impact: **72.2** | LOC: 128
- `validate_assertion` **(Many-Argument Workhorses)** (@ `tests/testspec/assertions.py`) -> Impact: **69.3** | LOC: 66
  * *Intent:* """Helper function to perform an assertion check. This function takes an assertion operator, an expected value, and a found value, and performs the sp...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `docs/source` | 171 | 11129.7 | 5.17% | 0.1% |
| `__monolith__` | 5 | 5025.04 | 3.59% | 0.0% |
| `src/simplebench` | 15 | 2188.38 | 18.47% | 2.06% |
| `docs/_static` | 16 | 1277.64 | 24.54% | 8.38% |
| `documentation/html/_static` | 16 | 1277.64 | 24.54% | 8.38% |
| `tests` | 13 | 1086.04 | 3.71% | 0.0% |
| `docs/_modules/simplebench` | 14 | 919.16 | 5.06% | 0.0% |
| `docs` | 9 | 695.28 | 5.2% | 0.98% |
| `src/simplebench/validators` | 4 | 630.62 | 11.03% | 0.0% |
| `tests/testspec` | 13 | 555.18 | 9.63% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/simplebench/exceptions/__init__.py` -> **100.0%** Exposure
- `src/simplebench/stats/stats.py` -> **88.4088%** Exposure
- `docs/_static/copybutton_funcs.js` -> **79.35%** Exposure
- `documentation/html/_static/copybutton_funcs.js` -> **79.35%** Exposure
- `docs/_downloads/88e7aae14d90ceb1db4850c2e54e5bc2/minimal_parameterized_benchmark.py` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `documentation/_helpers/doctest_utils.py` -> **100.0%** Exposure
- `src/simplebench/cli.py` -> **100.0%** Exposure
- `src/simplebench/enums/decorators.py` -> **100.0%** Exposure
- `src/simplebench/exceptions/case.py` -> **100.0%** Exposure
- `src/simplebench/exceptions/decorators.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/test_decorators.py` -> **72** Orphaned Functions | **2** Duplicates
- `tests/test_case.py` -> **9** Orphaned Functions | **6** Duplicates
- `tests/reporters/reporter/test_reporter.py` -> **13** Orphaned Functions | **0** Duplicates
- `tests/test_cache_factory.py` -> **2** Orphaned Functions | **10** Duplicates
- `tests/test_stats.py` -> **11** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `8` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1384` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/_static/searchtools.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.706)
- **Top Global Matches:** file_cluster_4: 7.706, file_cluster_10: 10.043, file_cluster_15: 10.955
- **Magnitude:** 473.92 | **LOC:** 633 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.976; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (89.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.9%)
- **Documentation Coverage:** 73.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_performSearch` **(Many-Argument Workhorses)** (Impact: 46.3)
    * *Intent:* /** * execute search (requires search index to be loaded) */
  * `performTermsSearch` **(Compute Cores)** (Impact: 43.2)
    * *Intent:* /** * search for full-text terms in the index */
  * `performObjectSearch` **(Compute Cores)** (Impact: 27.6)
    * *Intent:* /** * search for object names */
  * `objectSearchCallback` **(Compute Cores)** (Impact: 26.8)
  * `_displayItem` **(Many-Argument Workhorses)** (Impact: 26.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 55 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 70`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 4`
* *Defense:* Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.976
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.105314
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `documentation/html/_static/searchtools.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.706)
- **Top Global Matches:** file_cluster_4: 7.706, file_cluster_10: 10.043, file_cluster_15: 10.955
- **Magnitude:** 473.92 | **LOC:** 633 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.976; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (89.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.9%)
- **Documentation Coverage:** 73.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_performSearch` **(Many-Argument Workhorses)** (Impact: 46.3)
    * *Intent:* /** * execute search (requires search index to be loaded) */
  * `performTermsSearch` **(Compute Cores)** (Impact: 43.2)
    * *Intent:* /** * search for full-text terms in the index */
  * `performObjectSearch` **(Compute Cores)** (Impact: 27.6)
    * *Intent:* /** * search for object names */
  * `objectSearchCallback` **(Compute Cores)** (Impact: 26.8)
  * `_displayItem` **(Many-Argument Workhorses)** (Impact: 26.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 55 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 70`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 4`
* *Defense:* Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.976
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.105314
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/simplebench/validators/misc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.521)
- **Top Global Matches:** file_cluster_5: 7.521, file_cluster_12: 9.111, file_cluster_7: 9.617
- **Magnitude:** 430.64 | **LOC:** 1100 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **6**; blast radius 4.185; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.7%), Connectivity (formerly Api Exposure) (51.7%), Mutation Surface (formerly State Flux) (46.9%)
- **Documentation Coverage:** 78.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validate_string` **(Many-Argument Workhorses)** (Impact: 47.2)
  * `validate_sequence_of_type` **(Many-Argument Workhorses)** (Impact: 30.2)
  * `validate_frozenset_of_type` **(Many-Argument Workhorses)** (Impact: 27.8)
  * `validate_sequence_of_str` **(Many-Argument Workhorses)** (Impact: 25.1)
  * `validate_dirpath` **(Many-Argument Workhorses)** (Impact: 24.6)
    * *Intent:* """Validate a directory path for use in the filesystem. It validates that: - The directory path is a...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Documentation Blocks `doc: 22`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.185
  * `Betweenness (structural):` 0.000178 | `Closeness (structural):` 0.055651
  * `Imports (Out-Degree: 3):` pathlib, re, simplebench.exceptions, simplebench.type_proxies.lazy_type_proxy, simplebench.validators.exceptions, typing
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `src/simplebench/case.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.307)
- **Top Global Matches:** file_cluster_5: 6.307, file_cluster_12: 8.813, file_cluster_7: 9.773
- **Magnitude:** 391.72 | **LOC:** 1016 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **43** in-repo importer(s); it depends on **20**; blast radius 4.466; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.1%), Connectivity (formerly Api Exposure) (51.6%)
- **Documentation Coverage:** 13.4328% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 78.1)
  * `validate_action_signature` **(Many-Argument Workhorses)** (Impact: 28.8)
  * `run` **(Many-Argument Workhorses)** (Impact: 14.8)
    * *Intent:* """Run the benchmark tests. This method will execute the benchmark for each combination of keyword a...
  * `validate_variation_cols` **(Defensive Guards)** (Impact: 14.3)
  * `validate_kwargs_variations` **(Defensive Guards)** (Impact: 13.9)
    * *Intent:* """Validate the kwargs_variations dictionary. Validates that the kwargs_variations is a dictionary w...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 117
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 55`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 32`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.466
  * `Betweenness (structural):` 0.001978 | `Closeness (structural):` 0.048104
  * `Imports (Out-Degree: 15):` .doc_utils, .enums, .exceptions, .protocols, .reporters.protocols, .reporters.reporter.options, .reporters.validators.validators, .results...
  * `Imported By (In-Degree: 43):` (Excluded from Brief to save tokens)

### `src/simplebench/tasks.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.118)
- **Top Global Matches:** file_cluster_12: 7.118, file_cluster_16: 7.613, file_cluster_15: 8.135
- **Magnitude:** 310.2 | **LOC:** 534 | **CtrlFlow:** 24.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 0.907; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.7%), Connectivity (formerly Api Exposure) (37.4%)
- **Documentation Coverage:** 14.5455% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Many-Argument Workhorses)** (Impact: 35.9)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 23.0)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 20.6)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 12.3)
    * *Intent:* """Initialize a new RichProgressTasks instance. This instance manages multiple :class:`RichTask` ins...
  * `update` **(Stateful Encapsulated Methods)** (Impact: 10.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 24`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 45`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.907
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.034285
  * `Imports (Out-Degree: 4):` .enums, .exceptions, .exceptions.tasks, .session, __future__, rich.console, rich.progress, typing
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/simplebench/runners.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 13.318)
- **Top Global Matches:** file_cluster_5: 13.318, file_cluster_4: 13.793, file_cluster_6: 14.522
- **Magnitude:** 308.76 | **LOC:** 544 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **19**; blast radius 1.765; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (35.4%)
- **Documentation Coverage:** 77.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `calibrate_rounds` **(Many-Argument Workhorses)** (Impact: 55.1)
  * `default_runner` **(Many-Argument Workhorses)** (Impact: 44.9)
  * `_run_timed_iteration` **(Many-Argument Workhorses)** (Impact: 27.9)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 6.2)
  * `_timer_function` **(Stateful Encapsulated Methods)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 62`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.765
  * `Betweenness (structural):` 0.00088 | `Closeness (structural):` 0.036785
  * `Imports (Out-Degree: 14):` .case, .defaults, .enums, .exceptions, .iteration, .results, .session, .tasks...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `src/simplebench/session.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.945)
- **Top Global Matches:** file_cluster_0: 7.945, file_cluster_5: 8.697, file_cluster_12: 8.792
- **Magnitude:** 284.62 | **LOC:** 607 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **21**; blast radius 2.772; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.5%), Connectivity (formerly Api Exposure) (51.7%)
- **Documentation Coverage:** 3.3898% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `report` **(I/O & Config Routines)** (Impact: 23.4)
    * *Intent:* """Generate reports for all benchmark cases in the session."""
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 18.9)
  * `parse_args` **(Stateful Encapsulated Methods)** (Impact: 12.3)
    * *Intent:* """Parse the command line arguments using the session's :class:`~argparse.ArgumentParser`. This meth...
  * `run` **(I/O & Config Routines)** (Impact: 12.3)
    * *Intent:* """Run all benchmark cases in the session. This method iterates over all :class:`~.case.Case` instan...
  * `default_runner` **(Stateful Encapsulated Methods)** (Impact: 8.1)
    * *Intent:* """Set the session scoped default runner class to use for Cases that do not specify a runner. Exampl...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 47`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 39`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.772
  * `Betweenness (structural):` 0.002468 | `Closeness (structural):` 0.042715
  * `Imports (Out-Degree: 18):` __future__, argparse, datetime, pathlib, rich.console, rich.progress, simplebench, simplebench.case...
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `docs/_static/language_data.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 6.986)
- **Top Global Matches:** file_cluster_1: 6.986, file_cluster_3: 48.368, file_cluster_8: 70.144
- **Magnitude:** 267.58 | **LOC:** 193 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.976; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.6%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stemWord` **(Compute Cores)** (Impact: 54.6)
  * `Stemmer` **(I/O & Config Routines)** (Impact: 42.9)
    * *Intent:* /* Non-minified version is copied as a separate JS file, if available */ /** * Porter Stemmer */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 165
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 55`
* *Architecture:* Public / Exported Surface `api: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.976
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.105314
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `documentation/html/_static/language_data.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 6.986)
- **Top Global Matches:** file_cluster_1: 6.986, file_cluster_3: 48.368, file_cluster_8: 70.144
- **Magnitude:** 267.58 | **LOC:** 193 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.976; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.6%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stemWord` **(Compute Cores)** (Impact: 54.6)
  * `Stemmer` **(I/O & Config Routines)** (Impact: 42.9)
    * *Intent:* /* Non-minified version is copied as a separate JS file, if available */ /** * Porter Stemmer */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 165
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 55`
* *Architecture:* Public / Exported Surface `api: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.976
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.105314
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/simplebench/reporters/reporter/reporter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.386)
- **Top Global Matches:** file_cluster_5: 7.386, file_cluster_12: 8.895, file_cluster_7: 10.802
- **Magnitude:** 259.5 | **LOC:** 647 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **24**; blast radius 1.82; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.1%), Guard Balance (formerly Safety Score) (60.0%)
- **Documentation Coverage:** 6.4516% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `report` **(Many-Argument Workhorses)** (Impact: 56.0)
  * `_validate_subclass_config` **(Defensive Guards)** (Impact: 17.5)
    * *Intent:* """Validate that the subclass has correctly defined its options configuration. This method checks th...
  * `get_base_unit_for_section` **(Compute Cores)** (Impact: 13.2)
    * *Intent:* """Return the base unit for the specified section. :param section: The section to get the base unit ...
  * `find_options_by_type` **(Defensive Guards)** (Impact: 10.4)
    * *Intent:* """Retrieve an instance of type ``cls`` (if present) from a collection of :class:`~.ReporterOptions`...
  * `add_choice` **(Compute Cores)** (Impact: 10.4)
    * *Intent:* """Add a :class:`~simplebench.reporters.choice.choice.Choice` to the reporter's choices. :param choi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 22`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 30`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.82
  * `Betweenness (structural):` 0.002291 | `Closeness (structural):` 0.040713
  * `Imports (Out-Degree: 22):` __future__, abc, argparse, pathlib, rich.table, rich.text, simplebench.case, simplebench.defaults...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `src/simplebench/stats/stats.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.953)
- **Top Global Matches:** file_cluster_5: 6.953, file_cluster_12: 7.926, file_cluster_0: 9.317
- **Magnitude:** 254.12 | **LOC:** 614 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **8**; blast radius 1.002; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.7%), Debt Markers (formerly Tech Debt) (88.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.7%)
- **Documentation Coverage:** 4.7619% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__eq__` **(Compute Cores)** (Impact: 26.9)
    * *Intent:* """Compare two Stats objects for equality. Equality is based on stats statistics and not on object i...
  * `__eq__` **(Compute Cores)** (Impact: 26.7)
    * *Intent:* """Compare this StatsSummary to another Stats or StatsSummary object. Equality is based on stats sta...
  * `from_dict` **(Many-Argument Workhorses)** (Impact: 12.6)
    * *Intent:* """Construct a Stats object from a dictionary. Example: .. code-block:: python stats_dict = { "unit"...
  * `from_dict` **(Many-Argument Workhorses)** (Impact: 9.3)
    * *Intent:* """Construct a StatsSummary object from a dictionary. Example: .. code-block:: python stats_summary_...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 6.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 27`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 36`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.002
  * `Betweenness (structural):` 0.000165 | `Closeness (structural):` 0.026522
  * `Imports (Out-Degree: 5):` ..exceptions, ..si_units, ..validators, .exceptions.stats, __future__, math, statistics, typing
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `docs/source/simplebench.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 9.268)
- **Top Global Matches:** file_cluster_13: 9.268, file_cluster_2: 11.256, file_cluster_11: 11.395
- **Magnitude:** 242.1 | **LOC:** 3267 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.4; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (49.9%), Connectivity (formerly Api Exposure) (12.7%), Mutation Surface (formerly State Flux) (8.4%), Complexity Load (formerly Cognitive Load) (4.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `media` **(I/O & Config Routines)** (Impact: 4.7)
  * `media` **(I/O & Config Routines)** (Impact: 3.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 6472`, Calls & Signatures With Arguments `args: 568`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* File & Network I/O `io: 2799`, Public / Exported Surface `api: 172`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` clipboard.min.js?v=a7894cd8, copybutton.css?v=76b2166b, copybutton.js?v=30646c52, custom.css?v=c2cf19b8, design-tabs.js?v=f930bc37, doctools.js?v=9bcbadda, documentation_options.js?v=a100ed86, pygments.css?v=c309799c...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/simplebench/decorators.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.141)
- **Top Global Matches:** file_cluster_6: 9.141, file_cluster_4: 12.658, file_cluster_8: 16.665
- **Magnitude:** 237.4 | **LOC:** 373 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **10**; blast radius 2.336; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.2%), Connectivity (formerly Api Exposure) (42.6%), Complexity Load (formerly Cognitive Load) (35.9%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `benchmark` **(Many-Argument Workhorses)** (Impact: 117.8)
  * `decorator` **(Compute Cores)** (Impact: 17.2)
    * *Intent:* """The actual decorator that wraps the user's function."""
  * `validate_timer` **(Many-Argument Workhorses)** (Impact: 10.4)
  * `case_action_wrapper` **(Defensive Guards)** (Impact: 7.7)
    * *Intent:* """This wrapper becomes the `action` for the `Case`. It calls the user's decorated function inside `...
  * `get_registered_cases` **(Generic / Templated Code)** (Impact: 1.4)
    * *Intent:* """Retrieve all benchmark cases registered via the `@benchmark` decorator. :return: A list of :class...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.336
  * `Betweenness (structural):` 0.000237 | `Closeness (structural):` 0.013486
  * `Imports (Out-Degree: 9):` .case, .doc_utils, .exceptions, .reporters.reporter.options, .runners, .validators, .vcs, __future__...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `tests/test_decorators.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.6)
- **Top Global Matches:** file_cluster_7: 8.6, file_cluster_5: 9.542, file_cluster_12: 9.773
- **Magnitude:** 224.52 | **LOC:** 708 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.4; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (41.2%), Connectivity (formerly Api Exposure) (13.3%), Complexity Load (formerly Cognitive Load) (2.0%)
- **Documentation Coverage:** 44.1558% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_decorator_use_field_for_n_valid` **(Annotated & Test Methods)** (Impact: 3.9)
    * *Intent:* """Test that the ``@benchmark`` decorator works correctly with valid use_field_for_n."""
  * `test_run_decorated_case` **(Annotated & Test Methods)** (Impact: 3.5)
    * *Intent:* """Test that the action of a decorated case can be run."""
  * `run` **(Parameter Forwarders)** (Impact: 2.7)
    * *Intent:* """Mock run method that just calls the action. :param n: The number of iterations. :param action: Th...
  * `test_decorator_with_no_parameters` **(Defensive Guards)** (Impact: 2.6)
    * *Intent:* """Test that the ``@benchmark`` decorator works correctly with no optional parameters."""
  * `test_benchmark_decorator_registers_case` **(Annotated & Test Methods)** (Impact: 2.5)
    * *Intent:* """Test that the ``@benchmark`` decorator registers a case correctly."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 266`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 21`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 72`
* *Architecture:* Public / Exported Surface `api: 78`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 74`, Documentation Blocks `doc: 45`, Test Assertions `test: 71`, Resource Cleanup (close/free/dispose) `cleanup: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, pytest, simplebench.decorators, simplebench.defaults, simplebench.enums, simplebench.exceptions, simplebench.session
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_case.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.431)
- **Top Global Matches:** file_cluster_7: 7.431, file_cluster_5: 9.115, file_cluster_12: 9.255
- **Magnitude:** 206.48 | **LOC:** 1140 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.4; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (11.2%), Complexity Load (formerly Cognitive Load) (1.8%)
- **Documentation Coverage:** 43.4343% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_run` **(Defensive Guards)** (Impact: 13.4)
    * *Intent:* """Test the run method of the Case class. :param capsys: The pytest capsys fixture. :param testspec:...
  * `benchcase_with_size_and_factor` **(Parameter Forwarders)** (Impact: 5.8)
    * *Intent:* """A simple benchmark case function. :param _bench: The benchmark runner. :param kwargs: The keyword...
  * `broken_benchcase_extra_param` **(Parameter Forwarders)** (Impact: 4.8)
    * *Intent:* """A broken benchmark case function that has an extra parameter (should only have 'bench' and '**kwa...
  * `benchcase_with_size` **(Parameter Forwarders)** (Impact: 4.1)
    * *Intent:* """A simple benchmark case function. :param _bench: The benchmark runner. :param kwargs: The keyword...
  * `broken_callback_invalid_output_type_hint` **(Parameter Forwarders)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 109`, State Mutation `state_mutation: 16`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 50`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 50`, Test Assertions `test: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 18):` .kwargs, .testspec, argparse, functools, inspect, pytest, rich.console, simplebench.case...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/simplebench/reporters/reporter/mixins/_orchestration.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.359)
- **Top Global Matches:** file_cluster_8: 8.359, file_cluster_6: 10.354, file_cluster_4: 18.418
- **Magnitude:** 204.3 | **LOC:** 467 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 0.5; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (57.2%), Complexity Load (formerly Cognitive Load) (28.0%), Connectivity (formerly Api Exposure) (15.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dispatch_to_targets` **(Many-Argument Workhorses)** (Impact: 72.2)
  * `_validate_render_by_args` **(Many-Argument Workhorses)** (Impact: 45.3)
  * `render_by_section` **(Many-Argument Workhorses)** (Impact: 14.6)
  * `render_by_case` **(Many-Argument Workhorses)** (Impact: 11.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.5
  * `Betweenness (structural):` 0.000106 | `Closeness (structural):` 0.023545
  * `Imports (Out-Degree: 18):` __future__, argparse, pathlib, rich.table, rich.text, simplebench.case, simplebench.enums, simplebench.exceptions...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/simplebench/reporters/csv/reporter/reporter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 11.661)
- **Top Global Matches:** file_cluster_3: 11.661, file_cluster_8: 22.609, file_cluster_6: 34.677
- **Magnitude:** 197.98 | **LOC:** 213 | **CtrlFlow:** 33.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 0.56; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (43.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `render` **(Many-Argument Workhorses)** (Impact: 93.1)
    * *Intent:* """Renders the benchmark results as tagged CSV data and returns it as a string. :param case: The :cl...
  * `__init__` **(Compute Cores)** (Impact: 4.5)
    * *Intent:* """Initialize the :class:`~.CSVReporter`. .. note:: The exception documentation below refers to vali...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 35`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 3`, Imports & Includes `import: 18`
* *Defense:* Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.56
  * `Betweenness (structural):` 0.000103 | `Closeness (structural):` 0.001147
  * `Imports (Out-Degree: 18):` .config, .exceptions, .options, __future__, csv, io, simplebench.case, simplebench.defaults...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/simplebench/reporters/rich_table/reporter/reporter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 10.209)
- **Top Global Matches:** file_cluster_3: 10.209, file_cluster_8: 21.905, file_cluster_6: 34.229
- **Magnitude:** 195.22 | **LOC:** 226 | **CtrlFlow:** 35.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 0.61; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.5%), Complexity Load (formerly Cognitive Load) (61.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `render` **(Many-Argument Workhorses)** (Impact: 109.8)
    * *Intent:* """Prints the benchmark results in a rich table format if available. It creates a :class:`~rich.tabl...
  * `__init__` **(Compute Cores)** (Impact: 4.8)
    * *Intent:* """Initialize the RichTableReporter. .. note:: The exception documentation below refers to validatio...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 16`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.61
  * `Betweenness (structural):` 0.000112 | `Closeness (structural):` 0.001019
  * `Imports (Out-Degree: 17):` .config, .exceptions, .options, __future__, rich.table, simplebench.case, simplebench.defaults, simplebench.enums...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/simplebench/reporters/graph/matplotlib/reporter/options/options.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.844)
- **Top Global Matches:** file_cluster_13: 6.844, file_cluster_0: 7.651, file_cluster_15: 8.395
- **Magnitude:** 187.8 | **LOC:** 638 | **CtrlFlow:** 15.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 0.817; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (66.1%), Mutation Surface (formerly State Flux) (53.6%), Guard Balance (formerly Safety Score) (48.8%)
- **Documentation Coverage:** 3.0303% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 30.2)
  * `set_default_theme` **(Defensive Guards)** (Impact: 6.1)
    * *Intent:* """Set the default theme for all MatPlotLib graphs. This static method allows setting a global defau...
  * `set_default_style` **(Defensive Guards)** (Impact: 6.0)
    * *Intent:* """Set the default style/theme for all MatPlotLib graphs. This static method allows setting a global...
  * `set_default_y_starts_at_zero` **(Defensive Guards)** (Impact: 5.9)
    * *Intent:* """Set the default value for whether Y-axis starts at zero for all MatPlotLib graphs Setting this to...
  * `set_default_x_labels_rotation` **(Defensive Guards)** (Impact: 5.9)
    * *Intent:* """Set the default rotation angle in degrees for X-axis labels for all MatPlotLib graphs. Setting th...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 58`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.817
  * `Betweenness (structural):` 5.4e-05 | `Closeness (structural):` 0.004834
  * `Imports (Out-Degree: 8):` ...enums.style, ...theme, .exceptions, simplebench.exceptions, simplebench.reporters.graph.enums.image_type, simplebench.reporters.graph.options, simplebench.validators, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/simplebench/results.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 5.639)
- **Top Global Matches:** file_cluster_5: 5.639, file_cluster_12: 8.123, file_cluster_7: 9.278
- **Magnitude:** 185.1 | **LOC:** 670 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **10**; blast radius 1.834; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.8%), Mutation Surface (formerly State Flux) (36.9%), Connectivity (formerly Api Exposure) (34.3%)
- **Documentation Coverage:** 3.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `results_section` **(Compute Cores)** (Impact: 15.3)
    * *Intent:* """Returns the requested section of the benchmark results. Args: section (Section): The section of t...
  * `_validate_variation_cols` **(Stateful Encapsulated Methods)** (Impact: 14.1)
    * *Intent:* """Validate the variation_cols dictionary. Args: value (dict[str, str]): The variation_cols dictiona...
  * `_validate_variation_marks` **(Stateful Encapsulated Methods)** (Impact: 12.5)
    * *Intent:* """Validate the variation_marks dictionary. Performs shallow copy of the dictionary to help mitigate...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 11.5)
  * `_validate_iterations` **(Stateful Encapsulated Methods)** (Impact: 8.0)
    * *Intent:* """Validate the iterations Sequence. Args: value (Sequence[Iteration]): The iterations Sequence to v...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 107`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 35`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.834
  * `Betweenness (structural):` 0.000969 | `Closeness (structural):` 0.041428
  * `Imports (Out-Degree: 11):` .defaults, .enums, .iteration, .stats, .validators, __future__, copy, simplebench.exceptions...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `docs/_static/copybutton.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.162)
- **Top Global Matches:** file_cluster_6: 8.162, file_cluster_4: 12.76, file_cluster_8: 14.775
- **Magnitude:** 184.16 | **LOC:** 248 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **275** in-repo importer(s); blast radius 9.37; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.4%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `formatCopyText` **(Many-Argument Workhorses)** (Impact: 56.5)
    * *Intent:* // Callback when a copy button is clicked. Will be passed the node that was clicked // should then g...
  * `addCopyButtonToCodeCells` **(Callbacks & Closures)** (Impact: 26.1)
  * `runWhenDOMLoaded` **(Callbacks & Closures)** (Impact: 9.0)
    * *Intent:* /** * Set up copy/paste for code blocks */
  * `clearSelection` **(Callbacks & Closures)** (Impact: 4.3)
    * *Intent:* // Clears selected text since ClipboardJS will select the text when copying
  * `filterText` **(Callbacks & Closures)** (Impact: 3.9)
    * *Intent:* /** * Removes excluded text from a Node. * */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 11`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 19`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 4`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.37
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.210245
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 275):` (Excluded from Brief to save tokens)

### `documentation/html/_static/copybutton.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.162)
- **Top Global Matches:** file_cluster_6: 8.162, file_cluster_4: 12.76, file_cluster_8: 14.775
- **Magnitude:** 184.16 | **LOC:** 248 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **275** in-repo importer(s); blast radius 9.37; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.4%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `formatCopyText` **(Many-Argument Workhorses)** (Impact: 56.5)
    * *Intent:* // Callback when a copy button is clicked. Will be passed the node that was clicked // should then g...
  * `addCopyButtonToCodeCells` **(Callbacks & Closures)** (Impact: 26.1)
  * `runWhenDOMLoaded` **(Callbacks & Closures)** (Impact: 9.0)
    * *Intent:* /** * Set up copy/paste for code blocks */
  * `clearSelection` **(Callbacks & Closures)** (Impact: 4.3)
    * *Intent:* // Clears selected text since ClipboardJS will select the text when copying
  * `filterText` **(Callbacks & Closures)** (Impact: 3.9)
    * *Intent:* /** * Removes excluded text from a Node. * */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 11`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 19`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 4`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.37
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.210245
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 275):` (Excluded from Brief to save tokens)

### `tests/factories/_primitives.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.781)
- **Top Global Matches:** file_cluster_0: 6.781, file_cluster_13: 7.68, file_cluster_11: 8.685
- **Magnitude:** 181.06 | **LOC:** 821 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **8**; blast radius 1.158; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (85.4%), Guard Balance (formerly Safety Score) (47.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `output_path_factory` **(Annotated & Test Methods)** (Impact: 2.2)
    * *Intent:* """Return a default output Path instance for testing purposes. This path points to a directory insid...
  * `rounds_factory` **(Annotated & Test Methods)** (Impact: 2.1)
    * *Intent:* """Return a default number of rounds for testing purposes. This is for use in configuring benchmark ...
  * `variation_cols_factory` **(Generic / Templated Code)** (Impact: 2.1)
    * *Intent:* """Return a dictionary of variation columns for testing purposes. This is for use in configuring ben...
  * `kwargs_variations_factory` **(Generic / Templated Code)** (Impact: 2.1)
    * *Intent:* """Return a set of kwargs variations for testing purposes. This is for use in configuring benchmark ...
  * `max_time_factory` **(Annotated & Test Methods)** (Impact: 2.0)
    * *Intent:* """Return a default maximum time for testing purposes. :param cache_id: An optional identifier to di...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 148`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 67`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Public / Exported Surface `api: 67`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 68`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.158
  * `Betweenness (structural):` 1.8e-05 | `Closeness (structural):` 0.012914
  * `Imports (Out-Degree: 3):` ..cache_factory, .path, __future__, pathlib, rich.table, rich.text, simplebench.enums, typing
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `tests/reporters/reporter/mixins/test_prioritization.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.632)
- **Top Global Matches:** file_cluster_12: 6.632, file_cluster_5: 8.295, file_cluster_13: 8.569
- **Magnitude:** 177.26 | **LOC:** 663 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.4; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (60.9%), Complexity Load (formerly Cognitive Load) (11.5%), Connectivity (formerly Api Exposure) (8.5%)
- **Documentation Coverage:** 7.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_prioritized_options_testspecs` **(I/O & Config Routines)** (Impact: 15.5)
    * *Intent:* """Get test specifications for get_prioritized_options method. Because the default reporter options ...
  * `get_prioritized_options_helper` **(Many-Argument Workhorses)** (Impact: 3.3)
  * `prioritize_options_testspec` **(I/O & Config Routines)** (Impact: 2.6)
    * *Intent:* """Create a TestSpec for a prioritization test case. :param testcase: The test case to create a Test...
  * `get_prioritized_default_targets_testspecs` **(I/O & Config Routines)** (Impact: 2.5)
    * *Intent:* """Get test specifications for get_prioritized_default_targets method. :return: A list of TestSpec i...
  * `get_prioritized_subdir_testspecs` **(I/O & Config Routines)** (Impact: 2.5)
    * *Intent:* """Get test specifications for get_prioritized_subdir method. :return: A list of TestSpec instances ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 90`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 22`, Test Assertions `test: 14`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 20):` ....factories, ....testspec, dataclasses, pytest, simplebench.case, simplebench.enums, simplebench.exceptions, simplebench.reporters.choice.choice...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `tests/kwargs/reporters/reporter/methods/test_target_callback_method_kwargs.py` (PYTHON) | Magnitude: 7.2 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 7)
- `tests/kwargs/reporters/reporter/methods/test_target_console_method_kwargs.py` (PYTHON) | Magnitude: 7.2 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 7)
- `tests/kwargs/reporters/reporter/methods/test_target_filesystem_method_kwargs.py` (PYTHON) | Magnitude: 7.2 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tests/kwargs/reporters/reporter/methods/render_by_section_method_kwargs.py` (PYTHON) | Magnitude: 6.46 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 22), Space Indentation (indent_spaces: 12), Imports & Includes (import: 10), Variable Declarations (core_var_decl: 8)
- `tests/kwargs/reporters/reporter/methods/render_by_case_method_kwargs.py` (PYTHON) | Magnitude: 7.46 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 22), Space Indentation (indent_spaces: 12), Imports & Includes (import: 10), Variable Declarations (core_var_decl: 8)
- `tests/validators/test_validate_string.py` (PYTHON) | Magnitude: 16.68 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 393), Variable Declarations (core_var_decl: 233), snake_case Names (design_snake_case: 231), Structural Keywords (return/def/void/export) (structural_boundaries: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `src/simplebench/reporters/csv/reporter/options/fields.py` (PYTHON) | Magnitude: 28.32 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 14), State Mutation (state_mutation: 12), Space Indentation (indent_spaces: 12), Variable Declarations (core_var_decl: 12)
- `src/simplebench/reporters/rich_table/reporter/options/fields.py` (PYTHON) | Magnitude: 28.32 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 14), State Mutation (state_mutation: 12), Space Indentation (indent_spaces: 12), Variable Declarations (core_var_decl: 12)
- `src/simplebench/exceptions/iteration.py` (PYTHON) | Magnitude: 29.38 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 15), Space Indentation (indent_spaces: 15), State Mutation (state_mutation: 14), Variable Declarations (core_var_decl: 14)
- `src/simplebench/reporters/rich_table/reporter/exceptions.py` (PYTHON) | Magnitude: 27.38 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Documentation Blocks (doc: 14), State Mutation (state_mutation: 12), Variable Declarations (core_var_decl: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `src/simplebench/type_proxies/lazy_type_proxy.py` (PYTHON) | Magnitude: 37.92 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Documentation Blocks (doc: 8), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 7)
- `tests/kwargs/kwargs.py` (PYTHON) | Magnitude: 171.38 | Delta: **0.194** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Branches & Conditionals (branch: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 29), State Mutation (state_mutation: 29)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `tests/testspec/__init__.py` (PYTHON) | Magnitude: 18.52 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 22), Space Indentation (indent_spaces: 12), Imports & Includes (import: 11), State Mutation (state_mutation: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/simplebench/enums/__init__.py` (PYTHON) | Magnitude: 17.36 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 8), Space Indentation (indent_spaces: 8), Public / Exported Surface (api: 1)
- `docs/genindex.html` (HTML) | Magnitude: 172.78 | Delta: **0.136** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3545), File & Network I/O (io: 3496), Structural Keywords (return/def/void/export) (structural_boundaries: 2568), Variable Declarations (core_var_decl: 1915)
- `documentation/html/genindex.html` (HTML) | Magnitude: 0.17 | Delta: **0.138** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3557), File & Network I/O (io: 3512), Structural Keywords (return/def/void/export) (structural_boundaries: 2578), Variable Declarations (core_var_decl: 1923)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `tests/testspec/test_set.py` (PYTHON) | Magnitude: 68.02 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Branches & Conditionals (branch: 17), Variable Declarations (core_var_decl: 15)
- `src/simplebench/vcs.py` (PYTHON) | Magnitude: 54.94 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `docs/_sphinx_design_static/design-tabs.js` (JAVASCRIPT) | Magnitude: 37.82 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 10), Variable Declarations (core_var_decl: 9)
- `docs/_static/design-tabs.js` (JAVASCRIPT) | Magnitude: 37.82 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 10), Variable Declarations (core_var_decl: 9)
- `documentation/html/_sphinx_design_static/design-tabs.js` (JAVASCRIPT) | Magnitude: 37.82 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 10), Variable Declarations (core_var_decl: 9)
- `documentation/html/_static/design-tabs.js` (JAVASCRIPT) | Magnitude: 37.82 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 10), Variable Declarations (core_var_decl: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/simplebench/session.py` -> **Severity: 0.247** (Bridge: 0.0025 * Flux: 99.9745%)
- `src/simplebench/reporters/reporter/reporter.py` -> **Severity: 0.228** (Bridge: 0.0023 * Flux: 99.3842%)
- `src/simplebench/case.py` -> **Severity: 0.198** (Bridge: 0.002 * Flux: 99.976%)
- `src/simplebench/exceptions/__init__.py` -> **Severity: 0.128** (Bridge: 0.0013 * Flux: 99.9589%)
- `src/simplebench/runners.py` -> **Severity: 0.088** (Bridge: 0.0009 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `docs/_static/design-tabs.js` -> **Severity: 13.975** (Embedded: 0.2102 * Error Risk: 66.4678%)
- `documentation/html/_static/design-tabs.js` -> **Severity: 13.975** (Embedded: 0.2102 * Error Risk: 66.4678%)
- `docs/_static/copybutton.js` -> **Severity: 13.833** (Embedded: 0.2102 * Error Risk: 65.7953%)
- `documentation/html/_static/copybutton.js` -> **Severity: 13.833** (Embedded: 0.2102 * Error Risk: 65.7953%)
- `docs/_static/sphinx_highlight.js` -> **Severity: 12.784** (Embedded: 0.2102 * Error Risk: 60.8044%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `docs/_static/copybutton.js` -> **Severity: 766.637** (Blast Radius: 9.37 * Doc Risk: 81.8182%)
- `documentation/html/_static/copybutton.js` -> **Severity: 766.637** (Blast Radius: 9.37 * Doc Risk: 81.8182%)
- `docs/_static/doctools.js` -> **Severity: 468.5** (Blast Radius: 9.37 * Doc Risk: 50.0%)
- `documentation/html/_static/doctools.js` -> **Severity: 468.5** (Blast Radius: 9.37 * Doc Risk: 50.0%)
- `docs/_static/sphinx_highlight.js` -> **Severity: 374.8** (Blast Radius: 9.37 * Doc Risk: 40.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 4619 call pairs -- scoped 43.3%, unique 0.0%, ambiguous 2.9%, external 53.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 3463 | 55.2% | 0.0% | 3.6% | 41.2% |
| javascript | 602 | 15.3% | 0.0% | 1.3% | 83.4% |
| html | 550 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 4 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 742 source files by call graph, 0 headers by include count, 554 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/simplebench/exceptions/__init__.py` | 44 | 145 | 275 |
| `src/simplebench/validators/misc.py` | 26 | 36 | 91 |
| `src/simplebench/tasks.py` | 24 | 33 | 82 |
| `src/simplebench/decorators.py` | 16 | 38 | 35 |
| `src/simplebench/reporters/choice/choice_conf.py` | 9 | 16 | 32 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 39 | 39 | 0 |
| rich | 23 | 42 | 0 |
| cpuinfo | 1 | 1 | 0 |
| dulwich | 1 | 4 | 0 |
| numpy | 1 | 1 | 0 |
| pandas | 1 | 1 | 0 |
| seaborn | 1 | 1 | 0 |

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
