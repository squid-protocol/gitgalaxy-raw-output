# ARCHITECTURAL_BRIEF: contourpy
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
- **Scope:** 115 analyzed artifact(s), 15139 LOC.
- **Load-bearing artifact:** `contourpy-1.3.3/lib/contourpy/__init__.py` -- 43 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `contourpy-1.3.3/lib/contourpy/util/bokeh_renderer.py` -- pulls in 19 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `contourpy-1.3.3/src/base_impl.h` at magnitude 3383.54 (structural weight, not risk).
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
| Total Artifacts | 259 |
| Analyzed Artifacts (Scanned) | 115 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 144 |
| Total LOC | 15139 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 44.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4906 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1714 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 4.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.8701 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 9 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 69 | 8194 | 60.0% |
| CPP | 32 | 6241 | 27.8% |
| MARKDOWN | 5 | 0 | 4.3% |
| YAML | 5 | 645 | 4.3% |
| JSON | 1 | 24 | 0.9% |
| PLAINTEXT | 1 | 0 | 0.9% |
| MAKEFILE | 1 | 9 | 0.9% |
| BATCH | 1 | 26 | 0.9% |

## 4.1 SOURCE ENCODINGS
All 115 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Parameter Forwarders Files 16%, Data / Markup / Trivial 15%, Declarative / Non-Code 14%, Large Core Modules (2) 14%, Many-Argument Workhorses Files 13%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 109 | 94.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 6 | 5.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 144*

**Composition by Extension & Reason:**
- `.png`: 58x Excluded (Explicitly Denied Extension: '.png')
- `.rst`: 37x Excluded (Unsupported Extension: '.rst')
- `.svg`: 4x Excluded (Static Asset Blob without Intent: 1765 LOC), 4x Excluded (Static Asset Blob without Intent: 2294 LOC), 2x Excluded (Static Asset Blob without Intent: 2157 LOC)
- `.build`: 4x Excluded (Unsupported Extension: '.build')
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.yaml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.4 | 24.6 | 7.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.7 | 44.3 | 50.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 23.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 13.9 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 13.5 | 7.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 98.8 | 1.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 33.0 | 11.9 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 9.5 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 74.0 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 199 | 30 | 8 | `contourpy-1.3.3/tests/test_typecheck.py` |
| cleanup | 238 | 18 | 2 | `contourpy-1.3.3/tests/test_typecheck.py` |
| guards | 1378 | 65 | 38 | `contourpy-1.3.3/src/mpl2014.cpp` |
| danger | 431 | 44 | 11 | `contourpy-1.3.3/lib/contourpy/typecheck.py` |
| concurrency | 53 | 9 | 0 | `contourpy-1.3.3/src/threaded.cpp` |
| connectivity | 547 | 78 | 13 | `contourpy-1.3.3/src/base_impl.h` |
| io | 42 | 8 | 0 | `contourpy-1.3.3/.github/workflows/test.yml` |
| crypto | 0 | 0 | 0 | - |
| ipc | 1 | 1 | 0 | `contourpy-1.3.3/tests/test_codebase.py` |
| time | 1 | 1 | 0 | `contourpy-1.3.3/benchmarks/loader.py` |
| serialization | 0 | 0 | 0 | - |
| regex | 7 | 4 | 0 | `contourpy-1.3.3/tests/test_renderer.py` |
| events | 7 | 4 | 0 | `contourpy-1.3.3/.github/workflows/build_wheels.yml` |
| tests | 800 | 22 | 20 | `contourpy-1.3.3/tests/test_filled.py` |
| docs | 103 | 14 | 2 | `contourpy-1.3.3/.github/workflows/test.yml` |
| debt | 111 | 13 | 1 | `contourpy-1.3.3/lib/contourpy/_contourpy.pyi` |
| mutation | 6276 | 91 | 163 | `contourpy-1.3.3/src/base_impl.h` |
| dead_code | 337 | 57 | 6 | `contourpy-1.3.3/src/mpl2014.cpp` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 59 | 29 | 2 | `contourpy-1.3.3/lib/contourpy/util/mpl_renderer.py` |
| ui | 14 | 1 | 0 | `contourpy-1.3.3/benchmarks/plot_benchmarks.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.5**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `contourpy-1.3.3/.github/workflows/test.yml` (Hits: 19)
- `contourpy-1.3.3/tests/conftest.py` (Hits: 7)
- `contourpy-1.3.3/tests/image_comparison.py` (Hits: 5)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`contourpy-1.3.3/lib/contourpy/__init__.py`) — 43 inbound connections
2. **_contourpy.pyi** (`contourpy-1.3.3/lib/contourpy/_contourpy.pyi`) — 38 inbound connections
3. **bench_base.py** (`contourpy-1.3.3/benchmarks/benchmarks/bench_base.py`) — 16 inbound connections
4. **util_bench.py** (`contourpy-1.3.3/benchmarks/benchmarks/util_bench.py`) — 16 inbound connections
5. **mpl_renderer.py** (`contourpy-1.3.3/lib/contourpy/util/mpl_renderer.py`) — 10 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **bokeh_renderer.py** (`contourpy-1.3.3/lib/contourpy/util/bokeh_renderer.py`) — 19 outbound dependencies
2. **mpl_renderer.py** (`contourpy-1.3.3/lib/contourpy/util/mpl_renderer.py`) — 18 outbound dependencies
3. **test_bokeh_renderer.py** (`contourpy-1.3.3/tests/test_bokeh_renderer.py`) — 17 outbound dependencies
4. **test.yml** (`contourpy-1.3.3/.github/workflows/test.yml`) — 15 outbound dependencies
5. **test_filled.py** (`contourpy-1.3.3/tests/test_filled.py`) — 14 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `BaseContourGenerator::init_cache_levels_and_starts` **(Compute Cores)** (@ `contourpy-1.3.3/src/base_impl.h`) -> Impact: **682.0** | LOC: 658
- `BaseContourGenerator::follow_interior` **(Many-Argument Workhorses)** (@ `contourpy-1.3.3/src/base_impl.h`) -> Impact: **310.7** | LOC: 311
- `Mpl2014ContourGenerator::single_quad_filled` **(Many-Argument Workhorses)** (@ `contourpy-1.3.3/src/mpl2014.cpp`) -> Impact: **277.7** | LOC: 187
- `Mpl2014ContourGenerator::follow_interior` **(Many-Argument Workhorses)** (@ `contourpy-1.3.3/src/mpl2014.cpp`) -> Impact: **268.4** | LOC: 149
- `Mpl2014ContourGenerator::follow_boundary` **(Many-Argument Workhorses)** (@ `contourpy-1.3.3/src/mpl2014.cpp`) -> Impact: **188.6** | LOC: 120
- `contour_generator` **(Many-Argument Workhorses)** (@ `contourpy-1.3.3/lib/contourpy/__init__.py`) -> Impact: **152.1** | LOC: 198
- `by_name_and_type` **(Many-Argument Workhorses)** (@ `contourpy-1.3.3/benchmarks/plot_benchmarks.py`) -> Impact: **150.8** | LOC: 125
- `BaseContourGenerator::march_chunk` **(Many-Argument Workhorses)** (@ `contourpy-1.3.3/src/base_impl.h`) -> Impact: **145.6** | LOC: 211
- `zone_crosser` **(Many-Argument Workhorses)** (@ `contourpy-1.3.3/src/mpl2005_original.cpp`) -> Impact: **138.3** | LOC: 206
  * *Intent:* /* ------------------------------------------------------------------------ */ /* zone_crosser assumes you are sitting at a cut edge about to cross * ...
- `curve_tracer` **(Many-Argument Workhorses)** (@ `contourpy-1.3.3/src/mpl2005_original.cpp`) -> Impact: **113.2** | LOC: 186
  * *Intent:* /* ------------------------------------------------------------------------ */ /* curve_tracer finds the next starting point, then traces the curve, *...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `contourpy-1.3.3/src` | 32 | 8349.02 | 22.76% | 23.91% |
| `contourpy-1.3.3/tests` | 24 | 4595.62 | 28.44% | 0.0% |
| `contourpy-1.3.3/lib/contourpy` | 10 | 1880.94 | 36.39% | 11.0% |
| `contourpy-1.3.3/lib/contourpy/util` | 9 | 1094.8 | 35.13% | 13.57% |
| `contourpy-1.3.3/benchmarks` | 4 | 732.94 | 43.8% | 0.0% |
| `contourpy-1.3.3/docs/sphinxext` | 4 | 275.64 | 75.75% | 56.35% |
| `contourpy-1.3.3/benchmarks/benchmarks` | 19 | 257.38 | 4.21% | 68.85% |
| `contourpy-1.3.3/.github/workflows` | 3 | 117.64 | 9.57% | 6.72% |
| `contourpy-1.3.3/docs` | 3 | 51.72 | 0.0% | 12.58% |
| `contourpy-1.3.3/.github` | 4 | 33.24 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `contourpy-1.3.3/lib/contourpy/_contourpy.pyi` -> **100.0%** Exposure
- `contourpy-1.3.3/src/mpl2005.cpp` -> **99.9608%** Exposure
- `contourpy-1.3.3/src/chunk_local.cpp` -> **97.0688%** Exposure
- `contourpy-1.3.3/src/util.cpp` -> **97.0688%** Exposure
- `contourpy-1.3.3/src/mpl2014.cpp` -> **85.4551%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `contourpy-1.3.3/benchmarks/loader.py` -> **100.0%** Exposure
- `contourpy-1.3.3/benchmarks/plot_benchmarks.py` -> **100.0%** Exposure
- `contourpy-1.3.3/docs/sphinxext/name_supports.py` -> **100.0%** Exposure
- `contourpy-1.3.3/docs/sphinxext/name_supports_type.py` -> **100.0%** Exposure
- `contourpy-1.3.3/docs/sphinxext/plot_directive.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `contourpy-1.3.3/src/mpl2014.cpp` -> **53** Orphaned Functions | **0** Duplicates
- `contourpy-1.3.3/tests/test_filled.py` -> **31** Orphaned Functions | **0** Duplicates
- `contourpy-1.3.3/tests/test_lines.py` -> **31** Orphaned Functions | **0** Duplicates
- `contourpy-1.3.3/lib/contourpy/_contourpy.pyi` -> **0** Orphaned Functions | **30** Duplicates
- `contourpy-1.3.3/tests/test_constructor.py` -> **30** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `487` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `contourpy-1.3.3/src/base_impl.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.805)
- **Top Global Matches:** file_cluster_6: 7.805, file_cluster_8: 12.863, file_cluster_4: 13.894
- **Magnitude:** 3383.54 | **LOC:** 2525 | **CtrlFlow:** 49.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 5.523; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BaseContourGenerator::init_cache_levels_and_starts` **(Compute Cores)** (Impact: 682.0)
  * `BaseContourGenerator::follow_interior` **(Many-Argument Workhorses)** (Impact: 310.7)
  * `BaseContourGenerator::march_chunk` **(Many-Argument Workhorses)** (Impact: 145.6)
  * `BaseContourGenerator::follow_boundary` **(Many-Argument Workhorses)** (Impact: 112.3)
  * `BaseContourGenerator::move_to_next_boundary_edge` **(Many-Argument Workhorses)** (Impact: 111.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 427 instances
* *State Mutation (weighted view):* 1317
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 873`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 55`
* *Risk/State:* State Mutation `state_mutation: 463`
* *Architecture:* Public / Exported Surface `api: 55`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 82`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 55`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.523
  * `Betweenness (structural):` 0.001268 | `Closeness (structural):` 0.026316
  * `Imports (Out-Degree: 6):` base.h, converter.h, iostream, util.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `contourpy-1.3.3/src/mpl2014.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.702)
- **Top Global Matches:** file_cluster_6: 8.702, file_cluster_8: 10.343, file_cluster_4: 16.056
- **Magnitude:** 2322.22 | **LOC:** 1711 | **CtrlFlow:** 59.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 4.013; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.4%), Debt Markers (formerly Tech Debt) (85.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Mpl2014ContourGenerator::single_quad_filled` **(Many-Argument Workhorses)** (Impact: 277.7)
  * `Mpl2014ContourGenerator::follow_interior` **(Many-Argument Workhorses)** (Impact: 268.4)
  * `Mpl2014ContourGenerator::follow_boundary` **(Many-Argument Workhorses)** (Impact: 188.6)
  * `Mpl2014ContourGenerator::init_cache_grid` **(Compute Cores)** (Impact: 96.7)
  * `Mpl2014ContourGenerator::lines` **(Compute Cores)** (Impact: 89.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 212 instances
* *State Mutation (weighted view):* 644
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 457`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 57`
* *Risk/State:* State Mutation `state_mutation: 220`, Unreferenced Definitions `unreferenced_by_name: 53`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 88`, Immutability (const/readonly/final) `immutability_locks: 68`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.013
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` algorithm, mpl2014.h, mpl_kind_code.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `contourpy-1.3.3/src/mpl2005_original.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.782)
- **Top Global Matches:** file_cluster_3: 7.782, file_cluster_8: 16.561, file_cluster_6: 29.504
- **Magnitude:** 1698.86 | **LOC:** 1527 | **CtrlFlow:** 31.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 5.149; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.6%), Complexity Load (formerly Cognitive Load) (84.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `zone_crosser` **(Many-Argument Workhorses)** (Impact: 138.3)
    * *Intent:* /* ------------------------------------------------------------------------ */ /* zone_crosser assum...
  * `curve_tracer` **(Many-Argument Workhorses)** (Impact: 113.2)
    * *Intent:* /* ------------------------------------------------------------------------ */ /* curve_tracer finds...
  * `edge_walker` **(Many-Argument Workhorses)** (Impact: 103.4)
    * *Intent:* /* edge_walker assumes that the current edge is being drawn CCW * around the current zone. Since onl...
  * `reorder` **(Many-Argument Workhorses)** (Impact: 99.2)
  * `data_init` **(Compute Cores)** (Impact: 93.1)
    * *Intent:* /* ------------------------------------------------------------------------ */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 321 instances
* *State Mutation (weighted view):* 983
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 255`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 341`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.149
  * `Betweenness (structural):` 0.000132 | `Closeness (structural):` 0.008772
  * `Imports (Out-Degree: 2):` mpl2005_original.h, mpl_kind_code.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `contourpy-1.3.3/tests/util_config.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.778)
- **Top Global Matches:** file_cluster_6: 7.778, file_cluster_4: 13.352, file_cluster_8: 13.988
- **Magnitude:** 788.4 | **LOC:** 602 | **CtrlFlow:** 29.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 5.149; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (83.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.9%), Connectivity (formerly Api Exposure) (26.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 91.5)
  * `_next_quad` **(Many-Argument Workhorses)** (Impact: 75.4)
  * `_quad_lines` **(Many-Argument Workhorses)** (Impact: 73.1)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 41.9)
  * `_decode_config` **(Stateful Encapsulated Methods)** (Impact: 23.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 106 instances
* *State Mutation (weighted view):* 368
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 156`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.149
  * `Betweenness (structural):` 0.000349 | `Closeness (structural):` 0.008772
  * `Imports (Out-Degree: 2):` __future__, abc, collections.abc, contourpy, contourpy._contourpy, enum, io, matplotlib...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `contourpy-1.3.3/tests/test_filled.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.758)
- **Top Global Matches:** file_cluster_12: 8.758, file_cluster_4: 9.668, file_cluster_5: 10.229
- **Magnitude:** 775.44 | **LOC:** 1045 | **CtrlFlow:** 12.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 4.013; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (42.6%), Connectivity (formerly Api Exposure) (10.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_return_by_fill_type_chunk` **(Defensive Guards)** (Impact: 77.4)
  * `test_return_by_fill_type` **(Defensive Guards)** (Impact: 48.6)
  * `test_filled_random_chunk` **(Many-Argument Workhorses)** (Impact: 18.0)
  * `test_filled_random_big` **(Defensive Guards)** (Impact: 12.8)
  * `test_multi_filled_levels_type` **(Many-Argument Workhorses)** (Impact: 11.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 88 instances
* *State Mutation (weighted view):* 390
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 78`, Structural Keywords (return/def/void/export) `structural_boundaries: 264`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 214`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Public / Exported Surface `api: 41`, Imports & Includes `import: 52`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 124`, Test Assertions `test: 126`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.013
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` .image_comparison, .util_test, __future__, contourpy, contourpy._contourpy, contourpy.util.data, contourpy.util.mpl_renderer, functools...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `contourpy-1.3.3/lib/contourpy/convert.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 14.867)
- **Top Global Matches:** file_cluster_8: 14.867, file_cluster_3: 16.533, file_cluster_6: 25.581
- **Magnitude:** 737.58 | **LOC:** 622 | **CtrlFlow:** 38.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 17.422; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_convert_filled_from_ChunkCombinedOffsetOffset` **(Defensive Guards)** (Impact: 46.6)
  * `_convert_filled_from_ChunkCombinedCodeOffset` **(Defensive Guards)** (Impact: 41.0)
  * `_convert_lines_from_ChunkCombinedCode` **(Stateful Encapsulated Methods)** (Impact: 36.6)
  * `_convert_lines_from_ChunkCombinedOffset` **(Stateful Encapsulated Methods)** (Impact: 36.6)
  * `_convert_lines_from_ChunkCombinedNan` **(Stateful Encapsulated Methods)** (Impact: 31.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 108 instances
* *State Mutation (weighted view):* 330
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 192`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 114`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.422
  * `Betweenness (structural):` 0.006164 | `Closeness (structural):` 0.217127
  * `Imports (Out-Degree: 5):` __future__, contourpy._contourpy, contourpy.array, contourpy.enum_util, contourpy.typecheck, contourpy.types, itertools, numpy...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `contourpy-1.3.3/tests/test_lines.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.861)
- **Top Global Matches:** file_cluster_12: 7.861, file_cluster_5: 9.287, file_cluster_13: 9.738
- **Magnitude:** 610.48 | **LOC:** 878 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 4.013; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.9%), Complexity Load (formerly Cognitive Load) (42.5%), Connectivity (formerly Api Exposure) (10.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_return_by_line_type_chunk` **(Many-Argument Workhorses)** (Impact: 51.0)
  * `test_return_by_line_type` **(Defensive Guards)** (Impact: 27.0)
  * `test_e_to_w` **(Defensive Guards)** (Impact: 12.9)
  * `test_lines_random_chunk` **(Defensive Guards)** (Impact: 11.7)
  * `test_multi_lines_levels_type` **(Many-Argument Workhorses)** (Impact: 11.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 324
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 251`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 186`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 49`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 125`, Test Assertions `test: 118`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.013
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` .image_comparison, .util_test, __future__, contourpy, contourpy._contourpy, contourpy.util.data, contourpy.util.mpl_renderer, numpy...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `contourpy-1.3.3/benchmarks/plot_benchmarks.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.511)
- **Top Global Matches:** file_cluster_8: 9.511, file_cluster_6: 10.868, file_cluster_4: 18.642
- **Magnitude:** 572.88 | **LOC:** 340 | **CtrlFlow:** 39.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 4.013; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.3%), Guard Balance (formerly Safety Score) (89.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 55.6% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `by_name_and_type` **(Many-Argument Workhorses)** (Impact: 150.8)
  * `comparison_two_benchmarks` **(Many-Argument Workhorses)** (Impact: 97.0)
  * `main` **(I/O & Config Routines)** (Impact: 8.9)
  * `get_corner_mask_label` **(Compute Cores)** (Impact: 4.5)
  * `in_bar_label` **(Generic / Templated Code)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 92 instances
* *State Mutation (weighted view):* 288
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 104`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.013
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, asv.util, contourpy, loader, matplotlib.axes, matplotlib.patches, matplotlib.pyplot, numpy...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `contourpy-1.3.3/lib/contourpy/util/mpl_renderer.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.308)
- **Top Global Matches:** file_cluster_12: 6.308, file_cluster_5: 7.6, file_cluster_7: 9.034
- **Magnitude:** 451.62 | **LOC:** 536 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **18**; blast radius 13.172; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (75.3%), Connectivity (formerly Api Exposure) (52.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 78.9474% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `filled` **(Many-Argument Workhorses)** (Impact: 51.1)
  * `lines` **(Many-Argument Workhorses)** (Impact: 41.7)
  * `z_levels` **(Many-Argument Workhorses)** (Impact: 22.2)
  * `z_values` **(Many-Argument Workhorses)** (Impact: 20.1)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 18.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 189
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 77`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 12`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.172
  * `Betweenness (structural):` 0.003377 | `Closeness (structural):` 0.087719
  * `Imports (Out-Degree: 6):` __future__, collections.abc, contourpy, contourpy._contourpy, contourpy.convert, contourpy.enum_util, contourpy.util.mpl_util, contourpy.util.renderer...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `contourpy-1.3.3/tests/util_test.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 12.263)
- **Top Global Matches:** file_cluster_4: 12.263, file_cluster_5: 12.458, file_cluster_12: 13.744
- **Magnitude:** 314.66 | **LOC:** 342 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **8**; blast radius 13.343; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (75.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.0%), Guard Balance (formerly Safety Score) (40.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assert_filled` **(Defensive Guards)** (Impact: 77.5)
  * `assert_lines` **(Defensive Guards)** (Impact: 51.5)
  * `assert_equal_recursive` **(Defensive Guards)** (Impact: 14.7)
  * `sort_by_first_xy` **(Generic / Templated Code)** (Impact: 10.9)
  * `assert_point_array` **(Defensive Guards)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 129`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 38`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 113`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.343
  * `Betweenness (structural):` 0.001501 | `Closeness (structural):` 0.087719
  * `Imports (Out-Degree: 3):` __future__, contourpy, contourpy._contourpy, contourpy.types, numpy, numpy.testing, numpy.typing, typing
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `contourpy-1.3.3/tests/test_renderer.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.817)
- **Top Global Matches:** file_cluster_12: 8.817, file_cluster_9: 9.121, file_cluster_13: 10.566
- **Magnitude:** 250.66 | **LOC:** 230 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 4.013; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (71.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (36.2%), Connectivity (formerly Api Exposure) (7.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_renderer_lines` **(Many-Argument Workhorses)** (Impact: 35.8)
  * `test_renderer_filled` **(Many-Argument Workhorses)** (Impact: 35.7)
  * `test_debug_renderer_lines` **(Many-Argument Workhorses)** (Impact: 13.3)
  * `test_debug_renderer_filled` **(Annotated & Test Methods)** (Impact: 11.3)
  * `test_save_svg` **(Defensive Guards)** (Impact: 9.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 49`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 6`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 33`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.013
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` .image_comparison, PIL, __future__, _pytest._py.path, contourpy, contourpy.util.data, contourpy.util.mpl_renderer, numpy...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `contourpy-1.3.3/lib/contourpy/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 10.288)
- **Top Global Matches:** file_cluster_3: 10.288, file_cluster_8: 21.876, file_cluster_6: 34.169
- **Magnitude:** 247.26 | **LOC:** 286 | **CtrlFlow:** 24.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **43** in-repo importer(s); it depends on **11**; blast radius 70.877; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (76.7%), Complexity Load (formerly Cognitive Load) (68.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `contour_generator` **(Many-Argument Workhorses)** (Impact: 152.1)
  * `_remove_z_mask` **(Stateful Encapsulated Methods)** (Impact: 4.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 29`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 70.877
  * `Betweenness (structural):` 0.024988 | `Closeness (structural):` 0.384734
  * `Imports (Out-Degree: 6):` ._contourpy, __future__, contourpy._contourpy, contourpy._version, contourpy.chunk, contourpy.convert, contourpy.dechunk, contourpy.enum_util...
  * `Imported By (In-Degree: 43):` (Excluded from Brief to save tokens)

### `contourpy-1.3.3/lib/contourpy/typecheck.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 13.225)
- **Top Global Matches:** file_cluster_8: 13.225, file_cluster_6: 20.892, file_cluster_3: 22.644
- **Magnitude:** 243.96 | **LOC:** 204 | **CtrlFlow:** 54.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 15.585; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.0%), Guard Balance (formerly Safety Score) (73.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_filled` **(Many-Argument Workhorses)** (Impact: 87.2)
  * `check_lines` **(Compute Cores)** (Impact: 54.6)
  * `_check_tuple_of_lists_with_same_length` **(Stateful Encapsulated Methods)** (Impact: 18.9)
  * `check_code_array` **(Defensive Guards)** (Impact: 8.9)
    * *Intent:* # Minimalist array-checking functions that check dtype, ndims and shape only. # They do not walk the...
  * `check_offset_array` **(Defensive Guards)** (Impact: 8.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.585
  * `Betweenness (structural):` 0.001242 | `Closeness (structural):` 0.160072
  * `Imports (Out-Degree: 4):` __future__, contourpy, contourpy._contourpy, contourpy.enum_util, contourpy.types, numpy, typing
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `contourpy-1.3.3/tests/test_constructor.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.509)
- **Top Global Matches:** file_cluster_0: 7.509, file_cluster_13: 8.619, file_cluster_15: 10.425
- **Magnitude:** 243.36 | **LOC:** 420 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 4.013; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.9%), Complexity Load (formerly Cognitive Load) (36.1%), Connectivity (formerly Api Exposure) (11.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_chunk_size_2d` **(Defensive Guards)** (Impact: 12.3)
  * `test_thread_count` **(Defensive Guards)** (Impact: 8.9)
  * `test_chunk_size_1d` **(Defensive Guards)** (Impact: 7.0)
  * `test_corner_mask` **(Annotated & Test Methods)** (Impact: 3.7)
  * `test_quad_as_tri` **(Annotated & Test Methods)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 113
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 118`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`
* *Risk/State:* State Mutation `state_mutation: 91`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Test Assertions `test: 95`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.013
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .util_test, __future__, contourpy, contourpy._contourpy, math, numpy, numpy.typing, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `contourpy-1.3.3/lib/contourpy/util/bokeh_renderer.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.794)
- **Top Global Matches:** file_cluster_12: 6.794, file_cluster_7: 7.615, file_cluster_5: 7.798
- **Magnitude:** 239.02 | **LOC:** 340 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 4.695; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (84.4%), Guard Balance (formerly Safety Score) (80.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `z_values` **(Many-Argument Workhorses)** (Impact: 20.2)
  * `save` **(Many-Argument Workhorses)** (Impact: 12.6)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 12.0)
  * `grid` **(Many-Argument Workhorses)** (Impact: 11.6)
  * `lines` **(Many-Argument Workhorses)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 130
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 52`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.695
  * `Betweenness (structural):` 0.00022 | `Closeness (structural):` 0.008772
  * `Imports (Out-Degree: 5):` __future__, bokeh.core.enums, bokeh.io, bokeh.io.export, bokeh.layouts, bokeh.models, bokeh.models.annotations.labels, bokeh.palettes...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `contourpy-1.3.3/src/threaded.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.322)
- **Top Global Matches:** file_cluster_8: 6.322, file_cluster_6: 12.857, file_cluster_4: 21.378
- **Magnitude:** 221.04 | **LOC:** 317 | **CtrlFlow:** 22.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 4.013; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ThreadedContourGenerator::export_filled` **(Many-Argument Workhorses)** (Impact: 45.2)
  * `ThreadedContourGenerator::export_lines` **(Many-Argument Workhorses)** (Impact: 37.3)
  * `ThreadedContourGenerator::thread_function` **(Compute Cores)** (Impact: 18.3)
  * `ThreadedContourGenerator::limit_n_threads` **(Type Conversions)** (Impact: 5.6)
  * `ThreadedContourGenerator::march` **(Compute Cores)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 29`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Async & Concurrency `concurrency: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Locks & Synchronization `sync_locks: 16`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.013
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` base_impl.h, converter.h, thread, threaded.h, util.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `contourpy-1.3.3/tests/test_dechunk.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.293)
- **Top Global Matches:** file_cluster_12: 8.293, file_cluster_7: 9.135, file_cluster_5: 10.06
- **Magnitude:** 214.5 | **LOC:** 226 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 4.013; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (57.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (35.4%), Connectivity (formerly Api Exposure) (7.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_dechunk_filled` **(Defensive Guards)** (Impact: 30.8)
  * `test_dechunk_lines` **(Defensive Guards)** (Impact: 26.4)
  * `test_dechunk_lines_empty` **(Defensive Guards)** (Impact: 12.8)
  * `test_dechunk_filled_empty` **(Defensive Guards)** (Impact: 10.8)
  * `test_dechunk_multi_filled` **(Defensive Guards)** (Impact: 8.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 39`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Test Assertions `test: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.013
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .util_test, __future__, contourpy, contourpy._contourpy, numpy, numpy.testing, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `contourpy-1.3.3/lib/contourpy/array.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.03)
- **Top Global Matches:** file_cluster_0: 6.03, file_cluster_15: 8.185, file_cluster_11: 9.659
- **Magnitude:** 188.7 | **LOC:** 262 | **CtrlFlow:** 28.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **7**; blast radius 14.081; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (74.2%), Guard Balance (formerly Safety Score) (66.2%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `concat_points_with_nan` **(Type Conversions)** (Impact: 7.7)
    * *Intent:* """Concatenate a list of points into a single point array with NaNs used to separate each line. """
  * `concat_offsets_or_none` **(Generic / Templated Code)** (Impact: 7.6)
  * `concat_points_or_none` **(Generic / Templated Code)** (Impact: 7.6)
  * `concat_points_or_none_with_nan` **(Generic / Templated Code)** (Impact: 7.6)
  * `concat_codes_or_none` **(Generic / Templated Code)** (Impact: 7.5)
    * *Intent:* """Concatenate a list of codes arrays or None into a single code array or None. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`
* *Risk/State:* State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.081
  * `Betweenness (structural):` 0.000455 | `Closeness (structural):` 0.160072
  * `Imports (Out-Degree: 3):` __future__, contourpy._contourpy, contourpy.typecheck, contourpy.types, itertools, numpy, typing
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `contourpy-1.3.3/tests/test_minimal.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 18.549)
- **Top Global Matches:** file_cluster_3: 18.549, file_cluster_1: 35.247, file_cluster_8: 38.128
- **Magnitude:** 180.54 | **LOC:** 181 | **CtrlFlow:** 25.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 4.013; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (77.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (36.6%), Connectivity (formerly Api Exposure) (4.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_minimal_filled` **(Many-Argument Workhorses)** (Impact: 44.1)
  * `test_minimal_lines` **(Many-Argument Workhorses)** (Impact: 39.2)
  * `z` **(Annotated & Test Methods)** (Impact: 1.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 33`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.013
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .util_test, __future__, contourpy, contourpy._contourpy, numpy, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `contourpy-1.3.3/tests/test_array.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.907)
- **Top Global Matches:** file_cluster_12: 6.907, file_cluster_7: 8.994, file_cluster_11: 9.594
- **Magnitude:** 165.08 | **LOC:** 575 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 4.013; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.0%), Complexity Load (formerly Cognitive Load) (18.1%), Connectivity (formerly Api Exposure) (9.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_codes_from_offsets_and_points` **(I/O & Config Routines)** (Impact: 4.2)
  * `test_insert_nan_at_offsets` **(I/O & Config Routines)** (Impact: 4.2)
  * `test_split_points_at_nan` **(Defensive Guards)** (Impact: 3.4)
  * `test_concat_points_or_none_with_nan` **(Defensive Guards)** (Impact: 2.5)
  * `test_split_codes_by_offsets` **(Defensive Guards)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 89
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 87`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Test Assertions `test: 64`, Resource Cleanup (close/free/dispose) `cleanup: 43`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.013
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .util_test, __future__, contourpy.array, contourpy.types, numpy, numpy.testing, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `contourpy-1.3.3/tests/test_bokeh_renderer.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.767)
- **Top Global Matches:** file_cluster_15: 7.767, file_cluster_11: 8.455, file_cluster_13: 8.698
- **Magnitude:** 164.34 | **LOC:** 197 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 4.013; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (62.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (33.2%), Connectivity (formerly Api Exposure) (7.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_renderer_lines_bokeh` **(Many-Argument Workhorses)** (Impact: 26.6)
  * `test_renderer_filled_bokeh` **(Many-Argument Workhorses)** (Impact: 26.5)
  * `test_save_svg` **(Defensive Guards)** (Impact: 7.7)
  * `driver` **(Generic / Templated Code)** (Impact: 5.3)
    * *Intent:* # Based on Bokeh's tests/support/plugins/selenium.py def chrome() -> WebDriver: from selenium.webdri...
  * `chrome` **(Interface Declarations)** (Impact: 3.7)
    * *Intent:* # Based on Bokeh's tests/support/plugins/selenium.py
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 30`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 7`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 22`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.013
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` .image_comparison, PIL, __future__, _pytest._py.path, _pytest.logging, collections.abc, contourpy, contourpy.util.data...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `contourpy-1.3.3/lib/contourpy/dechunk.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 12.999)
- **Top Global Matches:** file_cluster_8: 12.999, file_cluster_6: 14.164, file_cluster_4: 20.976
- **Magnitude:** 163.1 | **LOC:** 208 | **CtrlFlow:** 35.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 16.408; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (51.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dechunk_filled` **(Many-Argument Workhorses)** (Impact: 39.8)
    * *Intent:* """Return the specified filled contours with chunked data moved into the first chunk. Filled contour...
  * `dechunk_lines` **(Many-Argument Workhorses)** (Impact: 28.9)
    * *Intent:* """Return the specified contour lines with chunked data moved into the first chunk. Contour lines th...
  * `dechunk_multi_filled` **(Generic / Templated Code)** (Impact: 6.6)
  * `dechunk_multi_lines` **(Generic / Templated Code)** (Impact: 6.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.408
  * `Betweenness (structural):` 0.003104 | `Closeness (structural):` 0.214998
  * `Imports (Out-Degree: 4):` __future__, contourpy._contourpy, contourpy.array, contourpy.enum_util, contourpy.typecheck, typing
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `contourpy-1.3.3/benchmarks/loader.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 11.683)
- **Top Global Matches:** file_cluster_6: 11.683, file_cluster_8: 15.612, file_cluster_4: 16.683
- **Magnitude:** 143.54 | **LOC:** 102 | **CtrlFlow:** 32.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 5.718; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.9%)
- **Documentation Coverage:** 55.6% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get` **(Many-Argument Workhorses)** (Impact: 42.2)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 11.3)
  * `_find_benchmark_by_name` **(Encapsulated Accessors)** (Impact: 5.4)
  * `commit` **(Annotated & Test Methods)** (Impact: 1.5)
  * `machine` **(Annotated & Test Methods)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.718
  * `Betweenness (structural):` 3.9e-05 | `Closeness (structural):` 0.008772
  * `Imports (Out-Degree: 2):` __future__, asv.benchmark, asv.benchmarks, asv.config, asv.results, asv_runner.statistics, contourpy, copy...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `contourpy-1.3.3/lib/contourpy/util/mpl_util.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 12.411)
- **Top Global Matches:** file_cluster_1: 12.411, file_cluster_3: 49.406, file_cluster_8: 70.845
- **Magnitude:** 141.96 | **LOC:** 78 | **CtrlFlow:** 50.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 5.879; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.5%), Guard Balance (formerly Safety Score) (89.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lines_to_mpl_paths` **(Compute Cores)** (Impact: 34.6)
  * `filled_to_mpl_paths` **(Compute Cores)** (Impact: 29.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.879
  * `Betweenness (structural):` 0.000252 | `Closeness (structural):` 0.050543
  * `Imports (Out-Degree: 3):` __future__, contourpy, contourpy._contourpy, contourpy.array, itertools, matplotlib.path, numpy, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `contourpy-1.3.3/lib/contourpy/_contourpy.pyi` (PYTHON | Tier 0)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.156)
- **Top Global Matches:** file_cluster_0: 7.156, file_cluster_13: 9.667, file_cluster_15: 10.674
- **Magnitude:** 137.56 | **LOC:** 200 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **38** in-repo importer(s); it depends on **4**; blast radius 121.928; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 4.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 4.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.3)
  * `create_filled_contour` **(Parameter Forwarders)** (Impact: 2.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Duplicated Logic `duplicate_logic: 30`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 121.928
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.366784
  * `Imports (Out-Degree: 0):` contourpy._contourpy, numpy, numpy.typing, typing
  * `Imported By (In-Degree: 38):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `contourpy-1.3.3/tests/util_test.py` (PYTHON) | Magnitude: 314.66 | Delta: **0.195** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 268), Structural Keywords (return/def/void/export) (structural_boundaries: 129), Defensive Checks (assert/try/guards) (safety: 113), Branches & Conditionals (branch: 69)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `contourpy-1.3.3/tests/conftest.py` (PYTHON) | Magnitude: 73.54 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Branches & Conditionals (branch: 16), Variable Declarations (core_var_decl: 13)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `contourpy-1.3.3/lib/contourpy/__init__.py` -> **Severity: 2.499** (Bridge: 0.025 * Flux: 100.0%)
- `contourpy-1.3.3/lib/contourpy/convert.py` -> **Severity: 0.616** (Bridge: 0.0062 * Flux: 100.0%)
- `contourpy-1.3.3/lib/contourpy/util/mpl_renderer.py` -> **Severity: 0.338** (Bridge: 0.0034 * Flux: 100.0%)
- `contourpy-1.3.3/lib/contourpy/dechunk.py` -> **Severity: 0.31** (Bridge: 0.0031 * Flux: 100.0%)
- `contourpy-1.3.3/src/base_impl.h` -> **Severity: 0.127** (Bridge: 0.0013 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `contourpy-1.3.3/lib/contourpy/__init__.py` -> **Severity: 29.493** (Embedded: 0.3847 * Error Risk: 76.6575%)
- `contourpy-1.3.3/lib/contourpy/convert.py` -> **Severity: 17.885** (Embedded: 0.2171 * Error Risk: 82.3702%)
- `contourpy-1.3.3/lib/contourpy/dechunk.py` -> **Severity: 17.757** (Embedded: 0.215 * Error Risk: 82.5911%)
- `contourpy-1.3.3/lib/contourpy/chunk.py` -> **Severity: 17.247** (Embedded: 0.2176 * Error Risk: 79.2579%)
- `contourpy-1.3.3/lib/contourpy/typecheck.py` -> **Severity: 11.8** (Embedded: 0.1601 * Error Risk: 73.7158%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `contourpy-1.3.3/lib/contourpy/_contourpy.pyi` -> **Severity: 12192.8** (Blast Radius: 121.928 * Doc Risk: 100.0%)
- `contourpy-1.3.3/lib/contourpy/__init__.py` -> **Severity: 7087.7** (Blast Radius: 70.877 * Doc Risk: 100.0%)
- `contourpy-1.3.3/lib/contourpy/util/data.py` -> **Severity: 2049.0** (Blast Radius: 20.49 * Doc Risk: 100.0%)
- `contourpy-1.3.3/lib/contourpy/convert.py` -> **Severity: 1742.2** (Blast Radius: 17.422 * Doc Risk: 100.0%)
- `contourpy-1.3.3/benchmarks/benchmarks/bench_base.py` -> **Severity: 1663.1** (Blast Radius: 16.631 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2782 call pairs -- scoped 43.0%, unique 0.0%, ambiguous 0.6%, external 56.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 2110 | 47.1% | 0.0% | 0.5% | 52.4% |
| cpp | 672 | 29.9% | 0.0% | 1.0% | 69.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 81 source files by call graph, 18 headers by include count, 16 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `contourpy-1.3.3/lib/contourpy/__init__.py` | 27 | 132 | 131 |
| `contourpy-1.3.3/lib/contourpy/_contourpy.pyi` | 9 (+18 possible) | 12 | 131 |
| `contourpy-1.3.3/lib/contourpy/util/mpl_renderer.py` | 9 (+1 possible) | 52 | 2 |
| `contourpy-1.3.3/lib/contourpy/enum_util.py` | 6 | 17 | 153 |
| `contourpy-1.3.3/lib/contourpy/array.py` | 5 | 35 | 25 |

| Header | Files that include it |
|---|---|
| `contourpy-1.3.3/src/common.h` | 5 |
| `contourpy-1.3.3/src/contour_generator.h` | 5 |
| `contourpy-1.3.3/src/util.h` | 5 |
| `contourpy-1.3.3/src/converter.h` | 4 |
| `contourpy-1.3.3/src/base.h` | 3 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| numpy | 29 | 43 | 0 |
| pytest | 19 | 19 | 0 |
| asv_runner | 5 | 5 | 0 |
| docutils | 4 | 6 | 0 |
| matplotlib | 4 | 13 | 0 |
| PIL | 3 | 3 | 0 |
| _pytest | 3 | 4 | 0 |
| asv | 2 | 5 | 0 |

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
