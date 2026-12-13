# ARCHITECTURAL_BRIEF: matplotlib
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
- **Scope:** 1896 analyzed artifact(s), 217581 LOC.
- **Load-bearing artifact:** `matplotlib-3.10.8/lib/matplotlib/pyplot.py` -- 651 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `matplotlib-3.10.8/lib/matplotlib/pyplot.py` -- pulls in 51 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `matplotlib-3.10.8/lib/matplotlib/axes/_axes.py` at magnitude 6633.34 (structural weight, not risk).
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
| Total Artifacts | 4416 |
| Analyzed Artifacts (Scanned) | 1896 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2520 |
| Total LOC | 217581 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 42.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.522 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3217 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.2766 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 37 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 985 | 152259 | 52.0% |
| XML | 570 | 0 | 30.1% |
| CPP | 213 | 57512 | 11.2% |
| PLAINTEXT | 50 | 0 | 2.6% |
| YAML | 29 | 2074 | 1.5% |
| HTML | 11 | 217 | 0.6% |
| JSON | 10 | 2504 | 0.5% |
| MARKDOWN | 9 | 0 | 0.5% |
| CSS | 6 | 393 | 0.3% |
| JAVASCRIPT | 3 | 756 | 0.2% |
| SHELL | 2 | 35 | 0.1% |
| CSV | 2 | 77 | 0.1% |
| MAKEFILE | 1 | 31 | 0.1% |
| BATCH | 1 | 55 | 0.1% |
| LUA | 1 | 2 | 0.1% |
| BMS | 1 | 33 | 0.1% |
| OBJECTIVE-C | 1 | 1617 | 0.1% |
| C | 1 | 16 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 1896 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 39%, Declarative / Non-Code 21%, Parameter Forwarders Files 14%, Large Core Modules (3) 10%, Many-Argument Workhorses Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1837 | 96.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 59 | 3.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2520*

**Composition by Extension & Reason:**
- `.png`: 1373x Excluded (Explicitly Denied Extension: '.png')
- `.pdf`: 515x Excluded (Explicitly Denied Extension: '.pdf')
- `.rst`: 377x Excluded (Unsupported Extension: '.rst')
- `.afm`: 60x Excluded (Unsupported Extension: '.afm')
- `.ttf`: 39x Excluded (Explicitly Denied Extension: '.ttf')
- `.build`: 29x Excluded (Unsupported Extension: '.build')
- `.mplstyle`: 29x Excluded (Unsupported Extension: '.mplstyle')
- `.svg`: 1x Excluded (Embedded Array/Matrix Payload: 6995 commas in 553 LOC), 1x Excluded (Massive Static Asset Blob: 3172 LOC), 1x Excluded (Static Asset Blob without Intent: 1028 LOC)
- `no_extension`: 12x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Unsupported Format (.undeterminable), 1x Excluded (Machine-Generated Source Code Signature: 814 LOC)
- `.eps`: 11x Excluded (Explicitly Denied Extension: '.eps')
- `.py`: 1x Excluded (Saturation: Line 18 exceeds 500 chars), 1x Excluded (Machine-Generated Source Code Signature: 374 LOC), 1x Excluded (Embedded Array/Matrix Payload: 12940 commas in 1313 LOC)
- `.yml`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Zero-Density Threshold (LOC: 274, Signals: 0)
- `.ipynb`: 3x Excluded (Unsupported Extension: '.ipynb')
- `.npz`: 3x Excluded (Unsupported Extension: '.npz')
- `.json`: 1x Excluded (Static Asset Blob without Intent: 1412 LOC), 1x Excluded (Static Asset Blob without Intent: 1296 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 16.6 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 97.1 | 39.1 | 52.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 8.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 10.9 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 10.2 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.8 | 0.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 21.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 76.7 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 36.0 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 2662 | 440 | 3 | `matplotlib-3.10.8/src/_macosx.m` |
| cleanup | 1681 | 247 | 1 | `matplotlib-3.10.8/lib/matplotlib/tests/test_axes.py` |
| guards | 14004 | 548 | 18 | `matplotlib-3.10.8/lib/matplotlib/tests/test_axes.py` |
| danger | 3122 | 404 | 3 | `matplotlib-3.10.8/lib/matplotlib/axes/_axes.py` |
| concurrency | 222 | 72 | 0 | `matplotlib-3.10.8/lib/matplotlib/_type1font.py` |
| connectivity | 13484 | 739 | 18 | `matplotlib-3.10.8/lib/matplotlib/tests/test_axes.py` |
| io | 553 | 114 | 0 | `matplotlib-3.10.8/lib/matplotlib/backends/backend_ps.py` |
| crypto | 5 | 5 | 0 | `matplotlib-3.10.8/lib/matplotlib/__init__.py` |
| ipc | 103 | 28 | 0 | `matplotlib-3.10.8/lib/matplotlib/tests/test_backends_interactive.py` |
| time | 530 | 46 | 0 | `matplotlib-3.10.8/lib/matplotlib/tests/test_dates.py` |
| serialization | 95 | 24 | 0 | `matplotlib-3.10.8/lib/matplotlib/tests/test_pickle.py` |
| regex | 87 | 33 | 0 | `matplotlib-3.10.8/lib/matplotlib/_type1font.py` |
| events | 288 | 65 | 0 | `matplotlib-3.10.8/lib/matplotlib/backends/backend_wx.py` |
| tests | 5129 | 173 | 0 | `matplotlib-3.10.8/lib/matplotlib/tests/test_axes.py` |
| docs | 5137 | 830 | 3 | `matplotlib-3.10.8/lib/matplotlib/patches.py` |
| debt | 1773 | 271 | 1 | `matplotlib-3.10.8/extern/agg24-svn/include/agg_pixfmt_rgba.h` |
| mutation | 108180 | 1179 | 125 | `matplotlib-3.10.8/lib/matplotlib/tests/test_axes.py` |
| dead_code | 4171 | 312 | 3 | `matplotlib-3.10.8/lib/matplotlib/tests/test_axes.py` |
| credential | 8 | 2 | 0 | `matplotlib-3.10.8/doc/_static/quiver_sizes.svg` |
| threat | 9 | 3 | 0 | `matplotlib-3.10.8/lib/matplotlib/tests/test_ft2font.py` |
| ml_ai | 3386 | 905 | 4 | `matplotlib-3.10.8/lib/matplotlib/pyplot.py` |
| ui | 50 | 19 | 0 | `matplotlib-3.10.8/lib/matplotlib/_mathtext.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `matplotlib-3.10.8/lib/matplotlib/backends/backend_ps.py` (Hits: 35)
- `matplotlib-3.10.8/tools/gh_api.py` (Hits: 27)
- `matplotlib-3.10.8/lib/matplotlib/backends/backend_pdf.py` (Hits: 26)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **pyplot.py** (`matplotlib-3.10.8/lib/matplotlib/pyplot.py`) — 651 inbound connections
2. **figure.py** (`matplotlib-3.10.8/lib/matplotlib/figure.py`) — 217 inbound connections
3. **__init__.py** (`matplotlib-3.10.8/lib/matplotlib/__init__.py`) — 165 inbound connections
4. **agg_basics.h** (`matplotlib-3.10.8/extern/agg24-svn/include/agg_basics.h`) — 150 inbound connections
5. **__init__.py** (`matplotlib-3.10.8/lib/matplotlib/_api/__init__.py`) — 102 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **pyplot.py** (`matplotlib-3.10.8/lib/matplotlib/pyplot.py`) — 51 outbound dependencies
2. **test_axes.py** (`matplotlib-3.10.8/lib/matplotlib/tests/test_axes.py`) — 39 outbound dependencies
3. **_axes.py** (`matplotlib-3.10.8/lib/matplotlib/axes/_axes.py`) — 36 outbound dependencies
4. **__init__.py** (`matplotlib-3.10.8/lib/matplotlib/__init__.py`) — 35 outbound dependencies
5. **_backend_agg.h** (`matplotlib-3.10.8/src/_backend_agg.h`) — 33 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `platform_specific::put_image` **(Compute Cores)** (@ `matplotlib-3.10.8/extern/agg24-svn/src/platform/X11/agg_platform_support.cpp`) -> Impact: **449.5** | LOC: 221
  * *Intent:* //------------------------------------------------------------------------
- `hist` **(Many-Argument Workhorses)** (@ `matplotlib-3.10.8/lib/matplotlib/axes/_axes.py`) -> Impact: **441.0** | LOC: 504
  * *Intent:* #### Data analysis
- `platform_specific::load_pmap` **(Many-Argument Workhorses)** (@ `matplotlib-3.10.8/extern/agg24-svn/src/platform/win32/agg_platform_support.cpp`) -> Impact: **387.4** | LOC: 267
  * *Intent:* //------------------------------------------------------------------------
- `add` **(Many-Argument Workhorses)** (@ `matplotlib-3.10.8/lib/matplotlib/sankey.py`) -> Impact: **350.4** | LOC: 426
  * *Intent:* # This might be more efficient, but it fails because 'tuple' object # doesn't support item assignment: # path[1] = path[1][-1:0:-1] # path[1][0] = fir...
- `__init__` **(Many-Argument Workhorses)** (@ `matplotlib-3.10.8/lib/matplotlib/legend.py`) -> Impact: **288.1** | LOC: 267
- `bxp` **(Many-Argument Workhorses)** (@ `matplotlib-3.10.8/lib/matplotlib/axes/_axes.py`) -> Impact: **263.8** | LOC: 377
- `errorbar` **(Many-Argument Workhorses)** (@ `matplotlib-3.10.8/lib/matplotlib/axes/_axes.py`) -> Impact: **260.6** | LOC: 376
- `hexbin` **(Many-Argument Workhorses)** (@ `matplotlib-3.10.8/lib/matplotlib/axes/_axes.py`) -> Impact: **245.1** | LOC: 400
- `boxplot` **(Many-Argument Workhorses)** (@ `matplotlib-3.10.8/lib/matplotlib/axes/_axes.py`) -> Impact: **228.8** | LOC: 345
- `markers` **(Compute Cores)** (@ `matplotlib-3.10.8/extern/agg24-svn/include/agg_renderer_markers.h`) -> Impact: **213.4** | LOC: 26
  * *Intent:* //--------------------------------------------------------------------

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `matplotlib-3.10.8/lib/matplotlib` | 132 | 69261.74 | 23.12% | 31.42% |
| `matplotlib-3.10.8/extern/agg24-svn/include` | 127 | 29969.5 | 42.66% | 33.93% |
| `matplotlib-3.10.8/lib/matplotlib/tests` | 94 | 28502.84 | 24.7% | 0.0% |
| `matplotlib-3.10.8/lib/matplotlib/backends` | 39 | 13168.4 | 37.46% | 22.94% |
| `matplotlib-3.10.8/lib/matplotlib/axes` | 8 | 11461.42 | 20.25% | 2.06% |
| `matplotlib-3.10.8/src` | 26 | 6307.92 | 33.38% | 19.65% |
| `matplotlib-3.10.8/lib/mpl_toolkits/mplot3d` | 5 | 5647.4 | 37.24% | 24.53% |
| `matplotlib-3.10.8/lib/matplotlib/tests/baseline_images/test_mathtext` | 391 | 4113.32 | 0.0% | 0.0% |
| `matplotlib-3.10.8/extern/agg24-svn/src` | 28 | 3464.32 | 55.96% | 63.56% |
| `matplotlib-3.10.8/extern/agg24-svn/src/ctrl` | 9 | 2746.42 | 81.31% | 91.8% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `matplotlib-3.10.8/lib/matplotlib/_tri.pyi` -> **100.0%** Exposure
- `matplotlib-3.10.8/lib/matplotlib/animation.pyi` -> **100.0%** Exposure
- `matplotlib-3.10.8/lib/matplotlib/axis.pyi` -> **100.0%** Exposure
- `matplotlib-3.10.8/lib/matplotlib/backend_tools.pyi` -> **100.0%** Exposure
- `matplotlib-3.10.8/lib/matplotlib/cbook.pyi` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `matplotlib-3.10.8/.circleci/fetch_doc_logs.py` -> **100.0%** Exposure
- `matplotlib-3.10.8/ci/schemas/vendor_schemas.py` -> **100.0%** Exposure
- `matplotlib-3.10.8/doc/conf.py` -> **100.0%** Exposure
- `matplotlib-3.10.8/doc/sphinxext/github.py` -> **100.0%** Exposure
- `matplotlib-3.10.8/doc/sphinxext/math_symbol_table.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `matplotlib-3.10.8/lib/matplotlib/tests/test_axes.py` -> **582** Orphaned Functions | **11** Duplicates
- `matplotlib-3.10.8/lib/mpl_toolkits/mplot3d/tests/test_axes3d.py` -> **135** Orphaned Functions | **0** Duplicates
- `matplotlib-3.10.8/lib/matplotlib/tests/test_legend.py` -> **110** Orphaned Functions | **0** Duplicates
- `matplotlib-3.10.8/lib/matplotlib/tests/test_figure.py` -> **100** Orphaned Functions | **0** Duplicates
- `matplotlib-3.10.8/src/tri/_tri.cpp` -> **100** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `14` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `5368` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `matplotlib-3.10.8/lib/matplotlib/axes/_axes.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.436)
- **Top Global Matches:** file_cluster_6: 6.436, file_cluster_4: 12.423, file_cluster_8: 13.392
- **Magnitude:** 6633.34 | **LOC:** 8872 | **CtrlFlow:** 26.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **37** in-repo importer(s); it depends on **36**; blast radius 6.741; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.9%), Complexity Load (formerly Cognitive Load) (72.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 62.1302% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hist` **(Many-Argument Workhorses)** (Impact: 441.0)
    * *Intent:* #### Data analysis
  * `bxp` **(Many-Argument Workhorses)** (Impact: 263.8)
  * `errorbar` **(Many-Argument Workhorses)** (Impact: 260.6)
  * `hexbin` **(Many-Argument Workhorses)** (Impact: 245.1)
  * `boxplot` **(Many-Argument Workhorses)** (Impact: 228.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 875 instances
* *State Mutation (weighted view):* 2866
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 723`, Structural Keywords (return/def/void/export) `structural_boundaries: 282`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, State Mutation `state_mutation: 1116`
* *Architecture:* Public / Exported Surface `api: 77`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Documentation Blocks `doc: 66`, Test Assertions `test: 23`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.741
  * `Betweenness (structural):` 0.005738 | `Closeness (structural):` 0.210606
  * `Imports (Out-Degree: 25):` builtins, functools, itertools, logging, math, matplotlib, matplotlib.axes._base, matplotlib.axes._secondary_axes...
  * `Imported By (In-Degree: 37):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/lib/matplotlib/tests/test_axes.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.886)
- **Top Global Matches:** file_cluster_15: 9.886, file_cluster_12: 10.031, file_cluster_11: 10.074
- **Magnitude:** 5415.1 | **LOC:** 9666 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **39**; blast radius 0.142; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (58.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.1%), Connectivity (formerly Api Exposure) (13.8%)
- **Documentation Coverage:** 94.2948% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_wrong_use_colorizer` **(I/O & Config Routines)** (Impact: 17.9)
    * *Intent:* # test using the colorizer keyword and norm or cmap np.random.seed(0) rand_x = np.random.random(100)...
  * `test_title_above_offset` **(Defensive Guards)** (Impact: 11.2)
    * *Intent:* # Test that title moves if overlaps with yaxis offset text. mpl.rcParams['axes.titley'] = None fig, ...
  * `_assert_equal` **(Stateful Encapsulated Methods)** (Impact: 9.8)
  * `test_indicate_inset_inverted` **(Defensive Guards)** (Impact: 9.8)
    * *Intent:* """ Test that the inset lines are correctly located with inverted data axes. """
  * `test_axes_clear_reference_cycle` **(Defensive Guards)** (Impact: 9.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 499 instances
* *State Mutation (weighted view):* 3148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 314`, Structural Keywords (return/def/void/export) `structural_boundaries: 1544`, Calls & Signatures With Arguments `args: 636`, Function Declarations `func_start: 627`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 2150`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 7`, Duplicated Logic `duplicate_logic: 11`, Unreferenced Definitions `unreferenced_by_name: 582`
* *Architecture:* Public / Exported Surface `api: 624`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 596`, Documentation Blocks `doc: 36`, Test Assertions `test: 839`, Resource Cleanup (close/free/dispose) `cleanup: 238`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.142
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 33):` collections, contextlib, cycler, datetime, dateutil.tz, decimal, functools, gc...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `matplotlib-3.10.8/lib/matplotlib/axes/_base.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.204)
- **Top Global Matches:** file_cluster_4: 5.204, file_cluster_16: 9.922, file_cluster_12: 10.175
- **Magnitude:** 3738.98 | **LOC:** 4858 | **CtrlFlow:** 28.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **52** in-repo importer(s); it depends on **27**; blast radius 8.485; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 29.7814% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 128.1)
  * `_plot_args` **(Many-Argument Workhorses)** (Impact: 108.1)
  * `autoscale_view` **(Many-Argument Workhorses)** (Impact: 73.4)
    * *Intent:* """ Autoscale the view limits using the data limits. Parameters ---------- tight : bool or None If *...
  * `axis` **(Many-Argument Workhorses)** (Impact: 62.8)
    * *Intent:* """ Convenience method to get or set some axis properties. Call signatures:: xmin, xmax, ymin, ymax ...
  * `__call__` **(Many-Argument Workhorses)** (Impact: 61.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 465 instances
* *State Mutation (weighted view):* 1597
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 501`, Structural Keywords (return/def/void/export) `structural_boundaries: 417`, Calls & Signatures With Arguments `args: 194`, Function Declarations `func_start: 193`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 667`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 151`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 153`, Test Assertions `test: 35`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.485
  * `Betweenness (structural):` 0.001391 | `Closeness (structural):` 0.215199
  * `Imports (Out-Degree: 13):` collections.abc, contextlib, functools, inspect, logging, matplotlib, matplotlib.artist, matplotlib.axis...
  * `Imported By (In-Degree: 52):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/lib/mpl_toolkits/mplot3d/axes3d.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.031)
- **Top Global Matches:** file_cluster_4: 6.031, file_cluster_12: 8.591, file_cluster_16: 9.393
- **Magnitude:** 3574.42 | **LOC:** 4163 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **21**; blast radius 1.712; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.7246% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `errorbar` **(Many-Argument Workhorses)** (Impact: 179.6)
  * `plot_surface` **(Many-Argument Workhorses)** (Impact: 122.7)
  * `plot_wireframe` **(Many-Argument Workhorses)** (Impact: 93.5)
    * *Intent:* """ Plot a 3D wireframe. .. note:: The *rcount* and *ccount* kwargs, which both default to 50, deter...
  * `voxels` **(Many-Argument Workhorses)** (Impact: 91.7)
  * `fill_between` **(Many-Argument Workhorses)** (Impact: 62.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 536 instances
* *State Mutation (weighted view):* 1894
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 346`, Structural Keywords (return/def/void/export) `structural_boundaries: 260`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 117`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 822`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* Public / Exported Surface `api: 91`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 85`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.712
  * `Betweenness (structural):` 0.000867 | `Closeness (structural):` 0.110485
  * `Imports (Out-Degree: 18):` .art3d, .axis3d, .proj3d, collections, itertools, math, matplotlib, matplotlib.artist...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/lib/matplotlib/widgets.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.883)
- **Top Global Matches:** file_cluster_16: 6.883, file_cluster_15: 8.017, file_cluster_12: 8.736
- **Magnitude:** 3464.68 | **LOC:** 4186 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **18**; blast radius 1.016; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.4%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 31.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_onmove` **(Many-Argument Workhorses)** (Impact: 71.2)
    * *Intent:* """ Motion notify event handler. This can do one of four things: - Translate - Rotate - Re-size - Co...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 60.1)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 45.1)
  * `onmove` **(Compute Cores)** (Impact: 43.1)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 38.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 486 instances
* *State Mutation (weighted view):* 1665
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 464`, Structural Keywords (return/def/void/export) `structural_boundaries: 394`, Calls & Signatures With Arguments `args: 217`, Function Declarations `func_start: 207`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 693`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 13`
* *Architecture:* Public / Exported Surface `api: 122`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 156`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.016
  * `Betweenness (structural):` 0.000454 | `Closeness (structural):` 0.130135
  * `Imports (Out-Degree: 16):` ._api, ._docstring, .backend_tools, .cbook, .collections, .colors, .lines, .patches...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/lib/matplotlib/patches.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.587)
- **Top Global Matches:** file_cluster_16: 6.587, file_cluster_15: 7.064, file_cluster_12: 8.202
- **Magnitude:** 3190.02 | **LOC:** 4761 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **46** in-repo importer(s); it depends on **23**; blast radius 3.905; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.4%), Guard Balance (formerly Safety Score) (81.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 34.7319% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_xy` **(Many-Argument Workhorses)** (Impact: 50.0)
    * *Intent:* """Calculate the pixel position of given point."""
  * `transmute` **(Many-Argument Workhorses)** (Impact: 42.2)
    * *Intent:* # docstring inherited if self._beginarrow_head or self._endarrow_head: head_length = self.head_lengt...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 40.7)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 35.0)
  * `draw` **(Many-Argument Workhorses)** (Impact: 33.0)
    * *Intent:* """ Draw the arc to the given *renderer*. Notes ----- Ellipses are normally drawn using an approxima...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 407 instances
* *State Mutation (weighted view):* 1669
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 252`, Structural Keywords (return/def/void/export) `structural_boundaries: 510`, Calls & Signatures With Arguments `args: 256`, Function Declarations `func_start: 255`, Class / Struct Declarations `class_start: 56`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 855`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 37`
* *Architecture:* Public / Exported Surface `api: 211`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 231`, Test Assertions `test: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.905
  * `Betweenness (structural):` 0.000854 | `Closeness (structural):` 0.171741
  * `Imports (Out-Degree: 18):` ._api, ._docstring, ._enums, .artist, .bezier, .cbook, .colors, .hatch...
  * `Imported By (In-Degree: 46):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/lib/matplotlib/backends/backend_pdf.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.27)
- **Top Global Matches:** file_cluster_12: 7.27, file_cluster_4: 8.048, file_cluster_15: 9.225
- **Magnitude:** 2834.28 | **LOC:** 2807 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **31**; blast radius 0.256; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.3%)
- **Documentation Coverage:** 63.9831% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `embedTTF` **(Many-Argument Workhorses)** (Impact: 97.8)
    * *Intent:* """Embed the TTF font from the named file into the document."""
  * `draw_path_collection` **(Many-Argument Workhorses)** (Impact: 61.5)
  * `draw_text` **(Many-Argument Workhorses)** (Impact: 58.6)
    * *Intent:* # docstring inherited # TODO: combine consecutive texts into one BT/ET delimited section self.check_...
  * `draw_tex` **(Many-Argument Workhorses)** (Impact: 55.1)
    * *Intent:* # docstring inherited texmanager = self.get_texmanager() fontsize = prop.get_size_in_points() dvifil...
  * `embedTTFType42` **(Many-Argument Workhorses)** (Impact: 35.2)
    * *Intent:* """The Type 42-specific part of embedding a Truetype font"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 441 instances
* *State Mutation (weighted view):* 1540
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 319`, Structural Keywords (return/def/void/export) `structural_boundaries: 343`, Calls & Signatures With Arguments `args: 130`, Function Declarations `func_start: 129`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 658`, TODO / Stub Markers `planned_debt: 16`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 26`, Public / Exported Surface `api: 105`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 56`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.256
  * `Betweenness (structural):` 2.4e-05 | `Closeness (structural):` 0.002637
  * `Imports (Out-Degree: 16):` ._backend_pdf_ps, PIL, codecs, datetime, encodings, enum, functools, io...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/lib/matplotlib/ticker.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.643)
- **Top Global Matches:** file_cluster_16: 6.643, file_cluster_15: 7.181, file_cluster_4: 8.181
- **Magnitude:** 2772.2 | **LOC:** 2991 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **8**; blast radius 2.654; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (74.2%)
- **Documentation Coverage:** 51.0638% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tick_values` **(Many-Argument Workhorses)** (Impact: 65.8)
  * `tick_values` **(Many-Argument Workhorses)** (Impact: 63.8)
    * *Intent:* # dummy axis has no axes attribute if hasattr(self.axis, "axes") and self.axis.axes.name == "polar":...
  * `tick_values` **(Many-Argument Workhorses)** (Impact: 40.2)
  * `_raw_ticks` **(Many-Argument Workhorses)** (Impact: 33.4)
    * *Intent:* """ Generate a list of tick locations including the range *vmin* to *vmax*. In some applications, on...
  * `__call__` **(Many-Argument Workhorses)** (Impact: 29.8)
    * *Intent:* # docstring inherited if x == 0: # Symlog return r'$\mathdefault{0}$' sign_string = '-' if x < 0 els...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 444 instances
* *State Mutation (weighted view):* 1429
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 373`, Structural Keywords (return/def/void/export) `structural_boundaries: 370`, Calls & Signatures With Arguments `args: 162`, Function Declarations `func_start: 161`, Class / Struct Declarations `class_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 541`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 13`
* *Architecture:* Public / Exported Surface `api: 124`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 110`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.654
  * `Betweenness (structural):` 0.000472 | `Closeness (structural):` 0.202467
  * `Imports (Out-Degree: 6):` itertools, locale, logging, math, matplotlib, numbers, numpy, string
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/lib/matplotlib/colors.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.827)
- **Top Global Matches:** file_cluster_16: 7.827, file_cluster_15: 8.123, file_cluster_12: 8.127
- **Magnitude:** 2753.9 | **LOC:** 3716 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **38** in-repo importer(s); it depends on **14**; blast radius 3.971; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (60.8%)
- **Documentation Coverage:** 49.3007% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `to_rgba_array` **(Many-Argument Workhorses)** (Impact: 76.3)
    * *Intent:* """ Convert *c* to a (n, 4) array of RGBA colors. Parameters ---------- c : Matplotlib color or arra...
  * `_to_rgba_no_colorcycle` **(Defensive Guards)** (Impact: 67.0)
    * *Intent:* """ Convert *c* to an RGBA color, with no support for color-cycle syntax. If *alpha* is given, force...
  * `_make_norm_from_scale` **(Many-Argument Workhorses)** (Impact: 49.4)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 42.8)
  * `resampled` **(Many-Argument Workhorses)** (Impact: 33.5)
    * *Intent:* """ Return a new colormap with *lutshape* entries. Note that this function does not move the origin....
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 391 instances
* *State Mutation (weighted view):* 1399
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 339`, Structural Keywords (return/def/void/export) `structural_boundaries: 365`, Calls & Signatures With Arguments `args: 164`, Function Declarations `func_start: 161`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 617`, Commented-Out Code `dead_code: 2`, Duplicated Logic `duplicate_logic: 13`
* *Architecture:* Public / Exported Surface `api: 116`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Documentation Blocks `doc: 105`, Test Assertions `test: 7`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.971
  * `Betweenness (structural):` 0.000477 | `Closeness (structural):` 0.163534
  * `Imports (Out-Degree: 6):` ._color_data, PIL, PIL.PngImagePlugin, base64, collections.abc, functools, importlib, inspect...
  * `Imported By (In-Degree: 38):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/lib/matplotlib/_mathtext.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.81)
- **Top Global Matches:** file_cluster_4: 6.81, file_cluster_12: 8.563, file_cluster_15: 9.726
- **Magnitude:** 2734.42 | **LOC:** 2856 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **20**; blast radius 0.347; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.4%), Complexity Load (formerly Cognitive Load) (64.8%), Connectivity (formerly Api Exposure) (54.6%)
- **Documentation Coverage:** 87.8924% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `subsuper` **(Many-Argument Workhorses)** (Impact: 97.7)
  * `ship` **(Defensive Guards)** (Impact: 76.5)
    * *Intent:* """ Ship out *box* at offset *xy*, converting it to an `Output`. Since boxes can be inside of boxes ...
  * `symbol` **(Many-Argument Workhorses)** (Impact: 51.5)
  * `_get_glyph` **(Many-Argument Workhorses)** (Impact: 45.6)
  * `_map_virtual_font` **(Many-Argument Workhorses)** (Impact: 42.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 429 instances
* *State Mutation (weighted view):* 1518
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 283`, Structural Keywords (return/def/void/export) `structural_boundaries: 333`, Calls & Signatures With Arguments `args: 134`, Function Declarations `func_start: 133`, Class / Struct Declarations `class_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 660`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 124`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 70`, Documentation Blocks `doc: 52`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.347
  * `Betweenness (structural):` 4.3e-05 | `Closeness (structural):` 0.003359
  * `Imports (Out-Degree: 5):` ._mathtext_data, .cbook, .font_manager, .ft2font, __future__, abc, collections.abc, copy...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/lib/matplotlib/axis.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.324)
- **Top Global Matches:** file_cluster_4: 7.324, file_cluster_12: 7.591, file_cluster_16: 7.613
- **Magnitude:** 2280.16 | **LOC:** 2820 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **16**; blast radius 0.312; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.6%), Connectivity (formerly Api Exposure) (56.0%)
- **Documentation Coverage:** 40.5316% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 116.5)
  * `set_ticklabels` **(Many-Argument Workhorses)** (Impact: 45.5)
  * `_set_lim` **(Many-Argument Workhorses)** (Impact: 45.4)
    * *Intent:* # this is mainly in support of custom object plotting. For # example, if someone passes in a datetim...
  * `get_tightbbox` **(Many-Argument Workhorses)** (Impact: 38.5)
    * *Intent:* """ Return a bounding box that encloses the axis. It only accounts tick labels, axis label, and offs...
  * `set_tick_params` **(Many-Argument Workhorses)** (Impact: 31.3)
    * *Intent:* """ Set appearance parameters for ticks, ticklabels, and gridlines. For documentation of keyword arg...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 295 instances
* *State Mutation (weighted view):* 1023
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 279`, Structural Keywords (return/def/void/export) `structural_boundaries: 343`, Calls & Signatures With Arguments `args: 172`, Function Declarations `func_start: 172`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 433`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 127`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 108`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.312
  * `Betweenness (structural):` 0.000253 | `Closeness (structural):` 0.139002
  * `Imports (Out-Degree: 9):` datetime, dateutil.tz, functools, logging, matplotlib, matplotlib.artist, matplotlib.colors, matplotlib.lines...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/lib/matplotlib/figure.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.672)
- **Top Global Matches:** file_cluster_4: 6.672, file_cluster_12: 8.372, file_cluster_16: 9.943
- **Magnitude:** 2276.64 | **LOC:** 3727 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **217** in-repo importer(s); it depends on **25**; blast radius 12.041; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.2%), Connectivity (formerly Api Exposure) (66.2%)
- **Documentation Coverage:** 34.4978% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `subplot_mosaic` **(Many-Argument Workhorses)** (Impact: 128.2)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 78.0)
  * `ginput` **(Many-Argument Workhorses)** (Impact: 61.3)
  * `colorbar` **(Many-Argument Workhorses)** (Impact: 50.9)
  * `get_tightbbox` **(Many-Argument Workhorses)** (Impact: 45.6)
    * *Intent:* """ Return a (tight) bounding box of the figure *in inches*. Note that `.FigureBase` differs from al...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 261 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 903
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 278`, Structural Keywords (return/def/void/export) `structural_boundaries: 283`, Calls & Signatures With Arguments `args: 127`, Function Declarations `func_start: 125`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 381`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 100`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 96`, Test Assertions `test: 23`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.041
  * `Betweenness (structural):` 0.005426 | `Closeness (structural):` 0.233814
  * `Imports (Out-Degree: 22):` contextlib, functools, inspect, itertools, logging, matplotlib, matplotlib._api, matplotlib._pylab_helpers...
  * `Imported By (In-Degree: 217):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/lib/matplotlib/backend_bases.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.067)
- **Top Global Matches:** file_cluster_16: 7.067, file_cluster_15: 7.658, file_cluster_12: 7.986
- **Magnitude:** 2267.84 | **LOC:** 3586 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **45** in-repo importer(s); it depends on **31**; blast radius 4.774; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.5%), Connectivity (formerly Api Exposure) (65.3%)
- **Documentation Coverage:** 23.9669% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `print_figure` **(Many-Argument Workhorses)** (Impact: 93.9)
  * `key_press_handler` **(Many-Argument Workhorses)** (Impact: 73.0)
    * *Intent:* """ Implement the default Matplotlib key bindings for the canvas and toolbar described at :ref:`key-...
  * `_iter_collection` **(Many-Argument Workhorses)** (Impact: 72.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 37.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 25.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 240 instances
* *State Mutation (weighted view):* 893
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 269`, Structural Keywords (return/def/void/export) `structural_boundaries: 413`, Calls & Signatures With Arguments `args: 201`, Function Declarations `func_start: 192`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 413`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 170`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 166`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.774
  * `Betweenness (structural):` 0.002478 | `Closeness (structural):` 0.177043
  * `Imports (Out-Degree: 17):` .backends.registry, IPython, IPython.core, collections, contextlib, enum, functools, importlib...
  * `Imported By (In-Degree: 45):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/extern/agg24-svn/include/agg_renderer_markers.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.387)
- **Top Global Matches:** file_cluster_6: 7.387, file_cluster_8: 12.226, file_cluster_4: 14.078
- **Magnitude:** 2202.2 | **LOC:** 707 | **CtrlFlow:** 71.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.142; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (97.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `markers` **(Compute Cores)** (Impact: 213.4)
    * *Intent:* //--------------------------------------------------------------------
  * `markers` **(Compute Cores)** (Impact: 199.7)
    * *Intent:* //--------------------------------------------------------------------
  * `markers` **(Compute Cores)** (Impact: 193.0)
    * *Intent:* //--------------------------------------------------------------------
  * `markers` **(Compute Cores)** (Impact: 185.0)
    * *Intent:* //--------------------------------------------------------------------
  * `marker` **(Compute Cores)** (Impact: 86.2)
    * *Intent:* //--------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 359 instances
* *State Mutation (weighted view):* 1077
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 419`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 359`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.142
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` agg_basics.h, agg_renderer_primitives.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `matplotlib-3.10.8/lib/matplotlib/transforms.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.917)
- **Top Global Matches:** file_cluster_16: 6.917, file_cluster_15: 7.026, file_cluster_13: 8.021
- **Magnitude:** 1912.64 | **LOC:** 2997 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **71** in-repo importer(s); it depends on **10**; blast radius 15.669; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (86.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.2%)
- **Documentation Coverage:** 44.6512% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nonsingular` **(Many-Argument Workhorses)** (Impact: 29.7)
    * *Intent:* """ Modify the endpoints of a range as needed to avoid singularities. Parameters ---------- vmin, vm...
  * `transform_non_affine` **(Defensive Guards)** (Impact: 22.1)
    * *Intent:* # docstring inherited if self._x.is_affine and self._y.is_affine: return values x = self._x y = self...
  * `__sub__` **(Compute Cores)** (Impact: 18.0)
    * *Intent:* """ Compose *self* with the inverse of *other*, cancelling identical terms if any:: # In general: A ...
  * `transform_angles` **(Many-Argument Workhorses)** (Impact: 17.1)
    * *Intent:* """ Transform a set of angles anchored at specific locations. Parameters ---------- angles : (N,) ar...
  * `update_from_path` **(Many-Argument Workhorses)** (Impact: 16.3)
    * *Intent:* """ Update the bounds of the `Bbox` to contain the vertices of the provided path. After updating, th...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 188 instances
* *State Mutation (weighted view):* 776
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 176`, Structural Keywords (return/def/void/export) `structural_boundaries: 478`, Calls & Signatures With Arguments `args: 245`, Function Declarations `func_start: 229`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 400`, Duplicated Logic `duplicate_logic: 14`
* *Architecture:* Public / Exported Surface `api: 213`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 157`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 15.669
  * `Betweenness (structural):` 0.00073 | `Closeness (structural):` 0.194309
  * `Imports (Out-Degree: 5):` .path, functools, itertools, math, matplotlib, matplotlib._path, numpy, numpy.linalg...
  * `Imported By (In-Degree: 71):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/lib/matplotlib/collections.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.413)
- **Top Global Matches:** file_cluster_16: 6.413, file_cluster_15: 7.363, file_cluster_12: 7.64
- **Magnitude:** 1887.24 | **LOC:** 2574 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **20**; blast radius 4.601; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.2%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 42.5532% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `legend_elements` **(Many-Argument Workhorses)** (Impact: 62.5)
  * `draw` **(Many-Argument Workhorses)** (Impact: 46.0)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 37.1)
  * `set_verts` **(Stateful Encapsulated Methods)** (Impact: 22.1)
    * *Intent:* """ Set the vertices of the polygons. Parameters ---------- verts : list of array-like The sequence ...
  * `get_datalim` **(Many-Argument Workhorses)** (Impact: 20.7)
    * *Intent:* # Calculate the data limits and return them as a `.Bbox`. # # This operation depends on the transfor...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 273 instances
* *State Mutation (weighted view):* 973
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 200`, Structural Keywords (return/def/void/export) `structural_boundaries: 279`, Calls & Signatures With Arguments `args: 139`, Function Declarations `func_start: 139`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 427`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 111`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 96`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.601
  * `Betweenness (structural):` 0.000795 | `Closeness (structural):` 0.16185
  * `Imports (Out-Degree: 16):` ._api, ._docstring, ._enums, ._path, .artist, .cbook, .colorizer, .colors...
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/lib/matplotlib/pyplot.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.18)
- **Top Global Matches:** file_cluster_5: 7.18, file_cluster_12: 9.006, file_cluster_7: 11.066
- **Magnitude:** 1823.26 | **LOC:** 4645 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **651** in-repo importer(s); it depends on **51**; blast radius 57.059; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (99.7%), Guard Balance (formerly Safety Score) (64.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 67.9348% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `figure` **(Many-Argument Workhorses)** (Impact: 98.5)
    * *Intent:* ## Figures ## # autoincrement if None, else integer from 1-N num: int | str | Figure | SubFigure | N...
  * `switch_backend` **(Compute Cores)** (Impact: 38.7)
    * *Intent:* """ Set the pyplot backend. Switching to an interactive backend is possible only if no event loop fo...
  * `subplot` **(Many-Argument Workhorses)** (Impact: 34.9)
    * *Intent:* ## More ways of creating Axes ## """ Add an Axes to the current figure or retrieve an existing Axes....
  * `_add_pyplot_note` **(Many-Argument Workhorses)** (Impact: 30.6)
    * *Intent:* """ Add a note to the docstring of *func* that it is a pyplot wrapper. The note is added to the "Not...
  * `rgrids` **(Many-Argument Workhorses)** (Impact: 21.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 156 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 512
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 209`, Structural Keywords (return/def/void/export) `structural_boundaries: 484`, Calls & Signatures With Arguments `args: 183`, Function Declarations `func_start: 182`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 93`, State Mutation `state_mutation: 200`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 174`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 81`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 67`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 57.059
  * `Betweenness (structural):` 0.017363 | `Closeness (structural):` 0.330508
  * `Imports (Out-Degree: 28):` .ticker, IPython, IPython.core.pylabtools, PIL.Image, __future__, collections.abc, contextlib, cycler...
  * `Imported By (In-Degree: 651):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/lib/matplotlib/cbook.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.168)
- **Top Global Matches:** file_cluster_12: 7.168, file_cluster_4: 8.914, file_cluster_16: 9.688
- **Magnitude:** 1712.32 | **LOC:** 2420 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **102** in-repo importer(s); it depends on **24**; blast radius 18.063; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.0%), Connectivity (formerly Api Exposure) (53.5%)
- **Documentation Coverage:** 33.9623% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `boxplot_stats` **(Many-Argument Workhorses)** (Impact: 58.9)
  * `delete_masked_points` **(Defensive Guards)** (Impact: 36.3)
    * *Intent:* """ Find all masked and/or non-finite points in a set of arguments, and return the arguments with on...
  * `print_cycles` **(Many-Argument Workhorses)** (Impact: 35.4)
    * *Intent:* """ Print loops of cyclic references in the given *objects*. It is often useful to pass in ``gc.garb...
  * `_reshape_2D` **(Many-Argument Workhorses)** (Impact: 28.9)
    * *Intent:* """ Use Fortran ordering to convert ndarrays and lists of iterables to lists of 1D arrays. Lists of ...
  * `_combine_masks` **(Stateful Encapsulated Methods)** (Impact: 22.9)
    * *Intent:* """ Find all masked and/or non-finite points in a set of arguments, and return the arguments as mask...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 225 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 771
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 253`, Structural Keywords (return/def/void/export) `structural_boundaries: 350`, Calls & Signatures With Arguments `args: 120`, Function Declarations `func_start: 119`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 321`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 81`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 105`, Documentation Blocks `doc: 82`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.063
  * `Betweenness (structural):` 0.000706 | `Closeness (structural):` 0.241807
  * `Imports (Out-Degree: 4):` bz2, collections, collections.abc, contextlib, functools, gc, gi.repository, gzip...
  * `Imported By (In-Degree: 102):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/extern/agg24-svn/include/agg_blur.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.105)
- **Top Global Matches:** file_cluster_4: 7.105, file_cluster_0: 9.297, file_cluster_15: 9.422
- **Magnitude:** 1704.06 | **LOC:** 1504 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.142; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stack_blur_rgba32` **(Many-Argument Workhorses)** (Impact: 60.4)
    * *Intent:* //=======================================================stack_blur_rgba32
  * `stack_blur_rgb24` **(Many-Argument Workhorses)** (Impact: 58.5)
    * *Intent:* //========================================================stack_blur_rgb24
  * `stack_blur_gray8` **(Many-Argument Workhorses)** (Impact: 54.0)
    * *Intent:* //========================================================stack_blur_gray8
  * `blur_x` **(Many-Argument Workhorses)** (Impact: 28.6)
    * *Intent:* //--------------------------------------------------------------------
  * `blur` **(Compute Cores)** (Impact: 26.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 360 instances
* *State Mutation (weighted view):* 1315
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 108`, Structural Keywords (return/def/void/export) `structural_boundaries: 210`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* State Mutation `state_mutation: 595`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 49`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.142
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` agg_array.h, agg_pixfmt_base.h, agg_pixfmt_transposer.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `matplotlib-3.10.8/extern/agg24-svn/include/agg_renderer_outline_aa.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.501)
- **Top Global Matches:** file_cluster_15: 6.501, file_cluster_11: 7.356, file_cluster_16: 8.067
- **Magnitude:** 1680.34 | **LOC:** 1838 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 0.186; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.3%), Complexity Load (formerly Cognitive Load) (74.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `line_interpolator_aa3` **(Many-Argument Workhorses)** (Impact: 69.8)
    * *Intent:* //---------------------------------------------------------------------
  * `line_interpolator_aa1` **(Many-Argument Workhorses)** (Impact: 59.8)
    * *Intent:* //---------------------------------------------------------------------
  * `line3` **(Many-Argument Workhorses)** (Impact: 32.1)
    * *Intent:* //-------------------------------------------------------------------------
  * `pie_hline` **(Many-Argument Workhorses)** (Impact: 27.1)
    * *Intent:* //-------------------------------------------------------------------------
  * `line1` **(Many-Argument Workhorses)** (Impact: 20.1)
    * *Intent:* //-------------------------------------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 308 instances
* *State Mutation (weighted view):* 1011
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 191`, Structural Keywords (return/def/void/export) `structural_boundaries: 168`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 115`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* State Mutation `state_mutation: 395`, Duplicated Logic `duplicate_logic: 18`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 8`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 60`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.186
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.000527
  * `Imports (Out-Degree: 10):` agg_array.h, agg_clip_liang_barsky.h, agg_dda_line.h, agg_ellipse_bresenham.h, agg_gamma_functions.h, agg_line_aa_basics.h, agg_math.h, agg_renderer_base.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/src/tri/_tri.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.204)
- **Top Global Matches:** file_cluster_4: 6.204, file_cluster_15: 10.423, file_cluster_6: 11.734
- **Magnitude:** 1629.58 | **LOC:** 2072 | **CtrlFlow:** 29.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.142; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.4%), Complexity Load (formerly Cognitive Load) (91.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TrapezoidMapTriFinder::add_edge_to_tree` **(Compute Cores)** (Impact: 85.7)
  * `TrapezoidMapTriFinder::Node::search` **(Compute Cores)** (Impact: 59.1)
  * `TriContourGenerator::follow_boundary` **(Many-Argument Workhorses)** (Impact: 57.0)
  * `Triangulation::Triangulation` **(Many-Argument Workhorses)** (Impact: 47.3)
  * `TriContourGenerator::follow_interior` **(Many-Argument Workhorses)** (Impact: 36.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 178 instances
* *State Mutation (weighted view):* 575
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 319`, Structural Keywords (return/def/void/export) `structural_boundaries: 160`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 116`
* *Risk/State:* State Mutation `state_mutation: 219`, Unreferenced Definitions `unreferenced_by_name: 100`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 88`, Immutability (const/readonly/final) `immutability_locks: 155`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.142
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` mplutils.h, _tri.h, algorithm, random, set
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `matplotlib-3.10.8/lib/matplotlib/contour.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.942)
- **Top Global Matches:** file_cluster_4: 7.942, file_cluster_9: 8.383, file_cluster_12: 8.503
- **Magnitude:** 1611.12 | **LOC:** 1703 | **CtrlFlow:** 28.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **19**; blast radius 0.373; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.8%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 41.0714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 178.3)
  * `clabel` **(Many-Argument Workhorses)** (Impact: 59.5)
  * `_split_path_and_get_label_rotation` **(Many-Argument Workhorses)** (Impact: 37.8)
    * *Intent:* """ Prepare for insertion of a label at index *idx* of *path*. Parameters ---------- path : Path The...
  * `_contour_labeler_event_handler` **(Stateful Encapsulated Methods)** (Impact: 34.9)
  * `_check_xyz` **(Many-Argument Workhorses)** (Impact: 31.5)
    * *Intent:* """ Check that the shapes of the input arrays match; if x and y are 1D, convert them to 2D using mes...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 265 instances
* *State Mutation (weighted view):* 859
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 203`, Structural Keywords (return/def/void/export) `structural_boundaries: 123`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 329`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 30`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.373
  * `Betweenness (structural):` 4.1e-05 | `Closeness (structural):` 0.09462
  * `Imports (Out-Degree: 10):` contextlib, contourpy, functools, math, matplotlib, matplotlib.backend_bases, matplotlib.cbook, matplotlib.cm...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/lib/matplotlib/image.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.371)
- **Top Global Matches:** file_cluster_4: 6.371, file_cluster_16: 8.147, file_cluster_12: 8.291
- **Magnitude:** 1561.82 | **LOC:** 1787 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **18**; blast radius 1.034; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.2%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (60.7%)
- **Documentation Coverage:** 42.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_make_image` **(Many-Argument Workhorses)** (Impact: 151.9)
  * `imsave` **(Many-Argument Workhorses)** (Impact: 99.5)
  * `_draw_list_compositing_images` **(Many-Argument Workhorses)** (Impact: 38.0)
  * `make_image` **(Many-Argument Workhorses)** (Impact: 35.0)
    * *Intent:* # docstring inherited if self._A is None: raise RuntimeError('You must first set the image array') i...
  * `_resample` **(Many-Argument Workhorses)** (Impact: 34.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 216 instances
* *State Mutation (weighted view):* 747
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 179`, Structural Keywords (return/def/void/export) `structural_boundaries: 188`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 315`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* Public / Exported Surface `api: 60`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 55`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.034
  * `Betweenness (structural):` 0.000374 | `Closeness (structural):` 0.16216
  * `Imports (Out-Degree: 10):` PIL.Image, PIL.PngImagePlugin, logging, math, matplotlib, matplotlib._image, matplotlib.artist, matplotlib.backend_bases...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/lib/matplotlib/text.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.137)
- **Top Global Matches:** file_cluster_12: 7.137, file_cluster_16: 7.585, file_cluster_4: 7.832
- **Magnitude:** 1553.0 | **LOC:** 2036 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **19**; blast radius 1.258; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.7%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (54.1%)
- **Documentation Coverage:** 25.2688% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_layout` **(Many-Argument Workhorses)** (Impact: 61.2)
    * *Intent:* """ Return the extent (bbox) of the text together with multiple-alignment information. Note that it ...
  * `_get_xy_transform` **(Many-Argument Workhorses)** (Impact: 49.8)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 45.2)
  * `draw` **(Many-Argument Workhorses)** (Impact: 35.0)
    * *Intent:* # docstring inherited if renderer is not None: self._renderer = renderer if not self.get_visible(): ...
  * `set_bbox` **(Stateful Encapsulated Methods)** (Impact: 17.5)
    * *Intent:* """ Draw a bounding box around self. Parameters ---------- rectprops : dict with properties for `.pa...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 231 instances
* *State Mutation (weighted view):* 816
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 174`, Structural Keywords (return/def/void/export) `structural_boundaries: 231`, Calls & Signatures With Arguments `args: 105`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 354`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 85`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 81`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.258
  * `Betweenness (structural):` 0.000981 | `Closeness (structural):` 0.158348
  * `Imports (Out-Degree: 11):` ._api, ._docstring, .artist, .cbook, .font_manager, .patches, .textpath, .transforms...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `matplotlib-3.10.8/lib/mpl_toolkits/mplot3d/tests/test_axes3d.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.797)
- **Top Global Matches:** file_cluster_13: 7.797, file_cluster_15: 7.953, file_cluster_11: 8.155
- **Magnitude:** 1535.94 | **LOC:** 2689 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.142; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (83.7%), Guard Balance (formerly Safety Score) (62.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (12.4%)
- **Documentation Coverage:** 90.9408% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_ticklabel_format` **(Compute Cores)** (Impact: 20.9)
  * `test_quaternion` **(Defensive Guards)** (Impact: 13.6)
    * *Intent:* # 1: q1 = Quaternion(1, [0, 0, 0]) assert q1.scalar == 1 assert (q1.vector == [0, 0, 0]).all # __neg...
  * `test_scatter3d_sorting` **(Many-Argument Workhorses)** (Impact: 10.6)
    * *Intent:* """Test that marker properties are correctly sorted."""
  * `test_toolbar_zoom_pan` **(Defensive Guards)** (Impact: 9.7)
    * *Intent:* # NOTE: The expected zoom values are rough ballparks of moving in the view # to make sure we are get...
  * `test_rotate` **(I/O & Config Routines)** (Impact: 9.0)
    * *Intent:* """Test rotating using the left mouse button."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 115 instances
* *State Mutation (weighted view):* 977
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 359`, Calls & Signatures With Arguments `args: 142`, Function Declarations `func_start: 142`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 747`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 135`
* *Architecture:* Public / Exported Surface `api: 140`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 143`, Documentation Blocks `doc: 14`, Test Assertions `test: 194`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.142
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 17):` functools, itertools, matplotlib, matplotlib.backend_bases, matplotlib.collections, matplotlib.patches, matplotlib.path, matplotlib.pyplot...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `matplotlib-3.10.8/extern/agg24-svn/include/agg_gradient_lut.h` (CPP) | Magnitude: 100.0 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 160), Structural Keywords (return/def/void/export) (structural_boundaries: 43), State Mutation (state_mutation: 25), Function Declarations (func_start: 19)
- `matplotlib-3.10.8/src/mplutils.h` (CPP) | Magnitude: 44.32 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Preprocessor Directives & Macros (macros: 15), Branches & Conditionals (branch: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `matplotlib-3.10.8/extern/agg24-svn/include/agg_span_interpolator_trans.h` (CPP) | Magnitude: 27.62 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), State Mutation (state_mutation: 12), Pointers & Addressing (pointers: 12), Variable Declarations (core_var_decl: 12)
- `matplotlib-3.10.8/lib/matplotlib/tests/test_collections.py` (PYTHON) | Magnitude: 750.6 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 893), Variable Declarations (core_var_decl: 410), snake_case Names (design_snake_case: 399), State Mutation (state_mutation: 363)
- `matplotlib-3.10.8/lib/matplotlib/tests/test_path.py` (PYTHON) | Magnitude: 318.36 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 408), Variable Declarations (core_var_decl: 177), snake_case Names (design_snake_case: 175), State Mutation (state_mutation: 150)
- `matplotlib-3.10.8/lib/matplotlib/tests/test_patheffects.py` (PYTHON) | Magnitude: 94.92 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 140), Variable Declarations (core_var_decl: 81), snake_case Names (design_snake_case: 80), State Mutation (state_mutation: 48)
- `matplotlib-3.10.8/galleries/examples/axes_grid1/demo_axes_divider.py` (PYTHON) | Magnitude: 40.74 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Variable Declarations (core_var_decl: 26), snake_case Names (design_snake_case: 26), State Mutation (state_mutation: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `matplotlib-3.10.8/lib/matplotlib/tests/test_ticker.py` (PYTHON) | Magnitude: 1003.18 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1436), Structural Keywords (return/def/void/export) (structural_boundaries: 324), Variable Declarations (core_var_decl: 299), snake_case Names (design_snake_case: 294)
- `matplotlib-3.10.8/lib/matplotlib/tests/test_legend.py` (PYTHON) | Magnitude: 894.84 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 916), Variable Declarations (core_var_decl: 509), snake_case Names (design_snake_case: 507), State Mutation (state_mutation: 338)
- `matplotlib-3.10.8/galleries/examples/specialty_plots/sankey_rankine.py` (PYTHON) | Magnitude: 22.38 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Variable Declarations (core_var_decl: 46), snake_case Names (design_snake_case: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `matplotlib-3.10.8/lib/matplotlib/tests/test_type1font.py` (PYTHON) | Magnitude: 107.94 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 117), Structural Keywords (return/def/void/export) (structural_boundaries: 58), Defensive Checks (assert/try/guards) (safety: 40), State Mutation (state_mutation: 33)
- `matplotlib-3.10.8/lib/matplotlib/backends/_backend_tk.py` (PYTHON) | Magnitude: 955.92 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 722), State Mutation (state_mutation: 202), Variable Declarations (core_var_decl: 200), snake_case Names (design_snake_case: 187)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `matplotlib-3.10.8/lib/matplotlib/tests/test_style.py` (PYTHON) | Magnitude: 112.2 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 119), Structural Keywords (return/def/void/export) (structural_boundaries: 90), State Mutation (state_mutation: 36), Variable Declarations (core_var_decl: 33)
- `matplotlib-3.10.8/lib/matplotlib/tests/test_fontconfig_pattern.py` (PYTHON) | Magnitude: 67.8 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Variable Declarations (core_var_decl: 26), snake_case Names (design_snake_case: 26), State Mutation (state_mutation: 21)
- `matplotlib-3.10.8/lib/matplotlib/_pylab_helpers.pyi` (PYTHON) | Magnitude: 31.14 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Public / Exported Surface (api: 12), Calls & Signatures With Arguments (args: 11)
- `matplotlib-3.10.8/lib/matplotlib/tests/test_spines.py` (PYTHON) | Magnitude: 61.46 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 110), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 27)
- `matplotlib-3.10.8/lib/matplotlib/_pylab_helpers.py` (PYTHON) | Magnitude: 99.08 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Branches & Conditionals (branch: 15), State Mutation (state_mutation: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `matplotlib-3.10.8/lib/matplotlib/pylab.py` (PYTHON) | Magnitude: 22.54 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 26), Imports & Includes (import: 20), Math & Scientific Calls (scientific: 12), State Mutation (state_mutation: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `matplotlib-3.10.8/extern/agg24-svn/include/agg_span_solid.h` (CPP) | Magnitude: 19.02 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Function Declarations (func_start: 4), State Mutation (state_mutation: 3)
- `matplotlib-3.10.8/galleries/examples/showcase/mandelbrot.py` (PYTHON) | Magnitude: 51.46 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Variable Declarations (core_var_decl: 26), State Mutation (state_mutation: 25), snake_case Names (design_snake_case: 17)
- `matplotlib-3.10.8/lib/matplotlib/tri/_trirefine.py` (PYTHON) | Magnitude: 154.26 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 117), State Mutation (state_mutation: 60), Variable Declarations (core_var_decl: 56), snake_case Names (design_snake_case: 56)
- `matplotlib-3.10.8/galleries/examples/subplots_axes_and_figures/custom_figure_class.py` (PYTHON) | Magnitude: 11.22 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 8), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)
- `matplotlib-3.10.8/lib/matplotlib/projections/geo.py` (PYTHON) | Magnitude: 344.18 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 313), Structural Keywords (return/def/void/export) (structural_boundaries: 136), State Mutation (state_mutation: 117), Variable Declarations (core_var_decl: 90)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `matplotlib-3.10.8/doc/sphinxext/missing_references.py` (PYTHON) | Magnitude: 153.46 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), State Mutation (state_mutation: 36), Variable Declarations (core_var_decl: 35), snake_case Names (design_snake_case: 35)
- `matplotlib-3.10.8/galleries/examples/misc/custom_projection.py` (PYTHON) | Magnitude: 178.84 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 177), Structural Keywords (return/def/void/export) (structural_boundaries: 84), State Mutation (state_mutation: 53), Variable Declarations (core_var_decl: 37)
- `matplotlib-3.10.8/lib/matplotlib/backends/backend_gtk4agg.py` (PYTHON) | Magnitude: 18.8 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 13), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 6)
- `matplotlib-3.10.8/lib/matplotlib/backends/backend_gtk3cairo.py` (PYTHON) | Magnitude: 20.7 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 10), State Mutation (state_mutation: 7), Imports & Includes (import: 3)
- `matplotlib-3.10.8/lib/mpl_toolkits/axes_grid1/parasite_axes.py` (PYTHON) | Magnitude: 214.54 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 139), State Mutation (state_mutation: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Variable Declarations (core_var_decl: 43)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `matplotlib-3.10.8/.github/workflows/labeler.yml` (YAML) | Magnitude: 15.28 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1), Class / Struct Declarations (class_start: 1)
- `matplotlib-3.10.8/.github/workflows/stale-tidy.yml` (YAML) | Magnitude: 15.46 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Calls & Signatures With Arguments (args: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Event Channels (emit/subscribe/poll) (events: 2)
- `matplotlib-3.10.8/lib/matplotlib/tests/test_textpath.py` (PYTHON) | Magnitude: 3.34 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 4), Defensive Checks (assert/try/guards) (safety: 3), Imports & Includes (import: 2)
- `matplotlib-3.10.8/lib/matplotlib/tri/__init__.py` (PYTHON) | Magnitude: 16.34 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 8), Space Indentation (indent_spaces: 8), Public / Exported Surface (api: 1)
- `matplotlib-3.10.8/galleries/examples/axes_grid1/demo_axes_grid2.py` (PYTHON) | Magnitude: 39.52 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 22), Space Indentation (indent_spaces: 20), snake_case Names (design_snake_case: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `matplotlib-3.10.8/galleries/examples/subplots_axes_and_figures/axes_demo.py` (PYTHON) | Magnitude: 23.44 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9), State Mutation (state_mutation: 8), Short Names (design_short_vars: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `matplotlib-3.10.8/lib/matplotlib/pyplot.py` -> **Severity: 1.732** (Bridge: 0.0174 * Flux: 99.7309%)
- `matplotlib-3.10.8/lib/matplotlib/axes/_axes.py` -> **Severity: 0.574** (Bridge: 0.0057 * Flux: 100.0%)
- `matplotlib-3.10.8/lib/matplotlib/figure.py` -> **Severity: 0.543** (Bridge: 0.0054 * Flux: 100.0%)
- `matplotlib-3.10.8/lib/matplotlib/backend_bases.py` -> **Severity: 0.248** (Bridge: 0.0025 * Flux: 100.0%)
- `matplotlib-3.10.8/lib/matplotlib/__init__.py` -> **Severity: 0.234** (Bridge: 0.0023 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `matplotlib-3.10.8/lib/matplotlib/pyplot.py` -> **Severity: 21.283** (Embedded: 0.3305 * Error Risk: 64.3941%)
- `matplotlib-3.10.8/lib/matplotlib/cbook.py` -> **Severity: 18.379** (Embedded: 0.2418 * Error Risk: 76.0055%)
- `matplotlib-3.10.8/lib/matplotlib/axes/_axes.py` -> **Severity: 18.299** (Embedded: 0.2106 * Error Risk: 86.8893%)
- `matplotlib-3.10.8/lib/matplotlib/figure.py` -> **Severity: 18.278** (Embedded: 0.2338 * Error Risk: 78.1716%)
- `matplotlib-3.10.8/lib/matplotlib/__init__.py` -> **Severity: 17.75** (Embedded: 0.2528 * Error Risk: 70.2264%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `matplotlib-3.10.8/lib/matplotlib/_api/deprecation.py` -> **Severity: 11240.281** (Blast Radius: 163.495 * Doc Risk: 68.75%)
- `matplotlib-3.10.8/lib/matplotlib/_api/__init__.py` -> **Severity: 6638.475** (Blast Radius: 177.026 * Doc Risk: 37.5%)
- `matplotlib-3.10.8/lib/matplotlib/pyplot.py` -> **Severity: 3876.292** (Blast Radius: 57.059 * Doc Risk: 67.9348%)
- `matplotlib-3.10.8/extern/agg24-svn/include/agg_basics.h` -> **Severity: 1971.3** (Blast Radius: 19.713 * Doc Risk: 100.0%)
- `matplotlib-3.10.8/lib/matplotlib/__init__.py` -> **Severity: 915.814** (Blast Radius: 28.106 * Doc Risk: 32.5843%)

- **Mainframe skeleton completeness:** n/a (no channel has facts) (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: none.

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 319 literal sites + 2 sites through wrappers = 321
- **`memory_alloc`:** 85 literal sites + 5 sites through wrappers = 90
- **`panics_and_aborts`:** 1241 literal sites + 4 sites through wrappers = 1245

- `Error` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `matplotlib-3.10.8/lib/matplotlib/_mathtext.py`
- `lazy_init` (function, memory_alloc, primitive): 4 call sites in 1 files -- `matplotlib-3.10.8/src/_macosx.m`
- `copy_file` (function, debug_prints, primitive): 2 call sites in 1 files -- `matplotlib-3.10.8/tools/triage_tests.py`
- `AGGApplication` (function, memory_alloc, primitive): 1 call sites in 1 files -- `matplotlib-3.10.8/extern/agg24-svn/src/platform/BeOS/agg_platform_support.cpp`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 59064 call pairs -- scoped 36.8%, unique 0.0%, ambiguous 23.0%, external 40.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 51205 | 34.9% | 0.0% | 23.7% | 41.4% |
| cpp | 7254 | 52.4% | 0.1% | 19.6% | 27.9% |
| objective-c | 420 | 17.1% | 0.5% | 1.9% | 80.5% |
| javascript | 133 | 7.5% | 0.0% | 0.0% | 92.5% |
| html | 40 | 10.0% | 0.0% | 0.0% | 90.0% |
| lua | 6 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 6 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 653 source files by call graph, 158 headers by include count, 1085 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `matplotlib-3.10.8/lib/matplotlib/axes/_base.pyi` | 100 | 162 | 49 |
| `matplotlib-3.10.8/lib/matplotlib/pyplot.py` | 73 (+577 possible) | 136 | 110 |
| `matplotlib-3.10.8/lib/matplotlib/backends/backend_pdf.py` | 33 (+4 possible) | 59 | 99 |
| `matplotlib-3.10.8/lib/matplotlib/backends/backend_webagg.py` | 30 (+10 possible) | 46 | 10 |
| `matplotlib-3.10.8/lib/matplotlib/cbook.py` | 29 (+112 possible) | 61 | 65 |

| Header | Files that include it |
|---|---|
| `matplotlib-3.10.8/extern/agg24-svn/include/agg_basics.h` | 102 |
| `matplotlib-3.10.8/extern/agg24-svn/include/agg_array.h` | 29 |
| `matplotlib-3.10.8/extern/agg24-svn/include/agg_color_rgba.h` | 19 |
| `matplotlib-3.10.8/extern/agg24-svn/include/agg_trans_affine.h` | 18 |
| `matplotlib-3.10.8/extern/agg24-svn/include/agg_math.h` | 17 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| numpy | 664 | 729 | 0 |
| pytest | 90 | 90 | 0 |
| PIL | 24 | 29 | 0 |
| gi | 16 | 28 | 0 |
| packaging | 14 | 14 | 0 |
| cycler | 11 | 11 | 0 |
| wx | 11 | 16 | 0 |
| typing_extensions | 9 | 9 | 0 |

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
