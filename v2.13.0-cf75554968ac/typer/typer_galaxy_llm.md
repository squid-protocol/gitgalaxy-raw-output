# ARCHITECTURAL_BRIEF: typer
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
- **Scope:** 612 analyzed artifact(s), 17196 LOC.
- **Load-bearing artifact:** `typer-0.24.1/typer/__init__.py` -- 298 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `typer-0.24.1/typer/main.py` -- pulls in 26 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `typer-0.24.1/typer/main.py` at magnitude 1070.36 (structural weight, not risk).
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
| Total Artifacts | 616 |
| Analyzed Artifacts (Scanned) | 612 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 4 |
| Total LOC | 17196 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 99.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3174 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1524 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.2349 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 11 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 599 | 17146 | 97.9% |
| SHELL | 6 | 24 | 1.0% |
| MARKDOWN | 4 | 0 | 0.7% |
| DOCKERFILE | 1 | 18 | 0.2% |
| YAML | 1 | 8 | 0.2% |
| PLAINTEXT | 1 | 0 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 612 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 29%, Large Core Modules (2) 28%, Declarative / Non-Code 15%, Generic / Templated Code Files 14%, Large Core Modules 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 607 | 99.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 5 | 0.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 4*

**Composition by Extension & Reason:**
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 90.7 | 5.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 86.2 | 37.0 | 47.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 15.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.3 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 67.9 | 6.7 | 5.6 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 18.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 10.9 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 72.8 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 76 | 29 | 0 | `typer-0.24.1/tests/test_others.py` |
| cleanup | 67 | 36 | 0 | `typer-0.24.1/typer/main.py` |
| guards | 2065 | 215 | 10 | `typer-0.24.1/tests/test_tutorial/test_subcommands/test_tutorial003.py` |
| danger | 671 | 230 | 1 | `typer-0.24.1/typer/main.py` |
| concurrency | 23 | 19 | 0 | `typer-0.24.1/typer/rich_utils.py` |
| connectivity | 1548 | 476 | 6 | `typer-0.24.1/tests/test_others.py` |
| io | 102 | 30 | 0 | `typer-0.24.1/scripts/docs.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 491 | 185 | 2 | `typer-0.24.1/tests/test_completion/test_completion_option_colon.py` |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 14 | 7 | 0 | `typer-0.24.1/tests/utils.py` |
| events | 13 | 2 | 0 | `typer-0.24.1/scripts/docs.py` |
| tests | 1307 | 201 | 9 | `typer-0.24.1/tests/test_rich_markup_mode.py` |
| docs | 306 | 67 | 1 | `typer-0.24.1/typer/params.py` |
| debt | 530 | 271 | 2 | `typer-0.24.1/tests/test_others.py` |
| mutation | 7303 | 480 | 21 | `typer-0.24.1/typer/main.py` |
| dead_code | 1168 | 420 | 5 | `typer-0.24.1/tests/test_others.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 1 | 1 | 0 | `typer-0.24.1/typer/rich_utils.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `typer-0.24.1/scripts/docs.py` (Hits: 18)
- `typer-0.24.1/tests/test_completion/test_completion_install.py` (Hits: 15)
- `typer-0.24.1/typer/_completion_shared.py` (Hits: 15)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`typer-0.24.1/typer/__init__.py`) — 298 inbound connections
2. **main.py** (`typer-0.24.1/typer/main.py`) — 288 inbound connections
3. **params.py** (`typer-0.24.1/typer/params.py`) — 172 inbound connections
4. **testing.py** (`typer-0.24.1/typer/testing.py`) — 169 inbound connections
5. **utils.py** (`typer-0.24.1/tests/utils.py`) — 17 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **main.py** (`typer-0.24.1/typer/main.py`) — 26 outbound dependencies
2. **rich_utils.py** (`typer-0.24.1/typer/rich_utils.py`) — 24 outbound dependencies
3. **core.py** (`typer-0.24.1/typer/core.py`) — 20 outbound dependencies
4. **test_others.py** (`typer-0.24.1/tests/test_others.py`) — 16 outbound dependencies
5. **cli.py** (`typer-0.24.1/typer/cli.py`) — 11 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `get_docs_for_click` **(Many-Argument Workhorses)** (@ `typer-0.24.1/typer/cli.py`) -> Impact: **78.2** | LOC: 82
- `_print_options_panel` **(Many-Argument Workhorses)** (@ `typer-0.24.1/typer/rich_utils.py`) -> Impact: **64.2** | LOC: 109
- `_main` **(Many-Argument Workhorses)** (@ `typer-0.24.1/typer/core.py`) -> Impact: **61.6** | LOC: 92
- `get_click_type` **(Compute Cores)** (@ `typer-0.24.1/typer/main.py`) -> Impact: **60.5** | LOC: 101
- `get_help_record` **(Many-Argument Workhorses)** (@ `typer-0.24.1/typer/core.py`) -> Impact: **56.7** | LOC: 94
  * *Intent:* # Duplicate all of Click's logic only to modify a single line, to allow boolean # flags with only names for False values as it's currently supported b...
- `rich_format_help` **(Many-Argument Workhorses)** (@ `typer-0.24.1/typer/rich_utils.py`) -> Impact: **55.0** | LOC: 140
- `_get_parameter_help` **(Many-Argument Workhorses)** (@ `typer-0.24.1/typer/rich_utils.py`) -> Impact: **46.4** | LOC: 87
- `get_click_param` **(Compute Cores)** (@ `typer-0.24.1/typer/main.py`) -> Impact: **46.2** | LOC: 161
- `_get_default_string` **(Many-Argument Workhorses)** (@ `typer-0.24.1/typer/core.py`) -> Impact: **42.6** | LOC: 47
- `remove_unused_docs_src` **(I/O & Config Routines)** (@ `typer-0.24.1/scripts/docs.py`) -> Impact: **39.4** | LOC: 108
  * *Intent:* """ Delete .py files in docs_src that are not included in any .md file under docs/. """

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `typer-0.24.1/typer` | 16 | 3813.4 | 39.21% | 19.38% |
| `typer-0.24.1/tests` | 20 | 989.14 | 8.82% | 0.0% |
| `typer-0.24.1/scripts` | 9 | 455.14 | 21.71% | 9.22% |
| `typer-0.24.1/tests/test_completion` | 13 | 351.62 | 2.88% | 0.0% |
| `typer-0.24.1/docs_src/options_autocompletion` | 19 | 279.5 | 15.68% | 35.77% |
| `typer-0.24.1/tests/test_cli` | 18 | 248.04 | 0.0% | 0.0% |
| `typer-0.24.1/tests/test_tutorial/test_commands/test_help` | 9 | 214.68 | 0.0% | 0.0% |
| `typer-0.24.1/tests/test_tutorial/test_subcommands` | 4 | 177.58 | 11.8% | 0.0% |
| `typer-0.24.1/tests/test_tutorial/test_options_autocompletion` | 9 | 162.16 | 0.0% | 0.0% |
| `typer-0.24.1/tests/test_tutorial/test_arguments/test_help` | 9 | 159.56 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `typer-0.24.1/typer/_completion_classes.py` -> **99.9999%** Exposure
- `typer-0.24.1/docs_src/commands/help/tutorial006_py310.py` -> **99.9925%** Exposure
- `typer-0.24.1/typer/core.py` -> **97.3488%** Exposure
- `typer-0.24.1/docs_src/commands/callback/tutorial001_py310.py` -> **97.0688%** Exposure
- `typer-0.24.1/docs_src/commands/context/tutorial001_py310.py` -> **97.0688%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `typer-0.24.1/scripts/deploy_docs_status.py` -> **100.0%** Exposure
- `typer-0.24.1/scripts/docs.py` -> **100.0%** Exposure
- `typer-0.24.1/scripts/mkdocs_hooks.py` -> **100.0%** Exposure
- `typer-0.24.1/typer/_completion_classes.py` -> **100.0%** Exposure
- `typer-0.24.1/typer/_completion_shared.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `typer-0.24.1/tests/test_others.py` -> **18** Orphaned Functions | **6** Duplicates
- `typer-0.24.1/tests/test_rich_markup_mode.py` -> **9** Orphaned Functions | **7** Duplicates
- `typer-0.24.1/tests/test_tutorial/test_subcommands/test_tutorial003.py` -> **16** Orphaned Functions | **0** Duplicates
- `typer-0.24.1/tests/test_type_conversion.py` -> **14** Orphaned Functions | **2** Duplicates
- `typer-0.24.1/tests/test_suggest_commands.py` -> **5** Orphaned Functions | **9** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1566` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `typer-0.24.1/typer/main.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 11.921)
- **Top Global Matches:** file_cluster_6: 11.921, file_cluster_4: 12.173, file_cluster_5: 14.668
- **Magnitude:** 1070.36 | **LOC:** 2014 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **288** in-repo importer(s); it depends on **26**; blast radius 146.376; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.1%), Connectivity (formerly Api Exposure) (60.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_click_type` **(Compute Cores)** (Impact: 60.5)
  * `get_click_param` **(Compute Cores)** (Impact: 46.2)
  * `solve_typer_info_help` **(Defensive Guards)** (Impact: 32.9)
    * *Intent:* # Priority 1: Explicit value was set in app.add_typer() if not isinstance(typer_info.help, DefaultPl...
  * `get_param_callback` **(Compute Cores)** (Impact: 31.9)
  * `get_param_completion` **(Compute Cores)** (Impact: 28.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 151 instances
* *State Mutation (weighted view):* 479
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 151`, Structural Keywords (return/def/void/export) `structural_boundaries: 180`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 85`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 177`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 37`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 77`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 146.376
  * `Betweenness (structural):` 0.009964 | `Closeness (structural):` 0.537583
  * `Imports (Out-Degree: 7):` ._typing, .completion, .core, .models, .rich_utils, .utils, annotated_doc, click...
  * `Imported By (In-Degree: 288):` (Excluded from Brief to save tokens)

### `typer-0.24.1/typer/core.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 12.209)
- **Top Global Matches:** file_cluster_4: 12.209, file_cluster_6: 12.841, file_cluster_5: 13.713
- **Magnitude:** 691.68 | **LOC:** 822 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **20**; blast radius 81.946; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.3%), Complexity Load (formerly Cognitive Load) (89.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 96.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_main` **(Many-Argument Workhorses)** (Impact: 61.6)
  * `get_help_record` **(Many-Argument Workhorses)** (Impact: 56.7)
    * *Intent:* # Duplicate all of Click's logic only to modify a single line, to allow boolean # flags with only na...
  * `_get_default_string` **(Many-Argument Workhorses)** (Impact: 42.6)
  * `get_help_record` **(Defensive Guards)** (Impact: 35.7)
    * *Intent:* # Modified version of click.core.Option.get_help_record() # to support Arguments if self.hidden: ret...
  * `_typer_format_options` **(Stateful Encapsulated Methods)** (Impact: 14.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 90 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 285
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 93`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 51`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 105`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 19`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 81.946
  * `Betweenness (structural):` 0.000295 | `Closeness (structural):` 0.326221
  * `Imports (Out-Degree: 4):` ._typing, .completion, .rich_utils, .utils, click, click.core, click.formatting, click.shell_completion...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `typer-0.24.1/typer/rich_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.765)
- **Top Global Matches:** file_cluster_6: 7.765, file_cluster_8: 13.087, file_cluster_4: 13.914
- **Magnitude:** 563.4 | **LOC:** 754 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **24**; blast radius 38.825; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.2%), Complexity Load (formerly Cognitive Load) (62.2%)
- **Documentation Coverage:** 70.2703% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_print_options_panel` **(Many-Argument Workhorses)** (Impact: 64.2)
  * `rich_format_help` **(Many-Argument Workhorses)** (Impact: 55.0)
  * `_get_parameter_help` **(Many-Argument Workhorses)** (Impact: 46.4)
  * `_print_commands_panel` **(Many-Argument Workhorses)** (Impact: 30.6)
  * `_get_help_text` **(Stateful Encapsulated Methods)** (Impact: 12.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 74 instances
* *State Mutation (weighted view):* 291
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 143`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 38.825
  * `Betweenness (structural):` 5.2e-05 | `Closeness (structural):` 0.318757
  * `Imports (Out-Degree: 2):` .core, click, collections, collections.abc, gettext, inspect, io, os...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `typer-0.24.1/typer/cli.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.668)
- **Top Global Matches:** file_cluster_4: 7.668, file_cluster_12: 9.409, file_cluster_5: 11.383
- **Magnitude:** 435.48 | **LOC:** 318 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 0.888; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.7%), Guard Balance (formerly Safety Score) (86.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_docs_for_click` **(Many-Argument Workhorses)** (Impact: 78.2)
  * `get_typer_from_module` **(Defensive Guards)** (Impact: 22.1)
    * *Intent:* # Try to get defined app if state.app: obj = getattr(module, state.app, None) if not isinstance(obj,...
  * `docs` **(Many-Argument Workhorses)** (Impact: 19.6)
  * `maybe_update_state` **(Compute Cores)** (Impact: 12.3)
  * `maybe_add_run_to_cli` **(Compute Cores)** (Impact: 9.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 79 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 242
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 84`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 16`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.888
  * `Betweenness (structural):` 3.5e-05 | `Closeness (structural):` 0.001637
  * `Imports (Out-Degree: 5):` .__version__, .core, .rich_utils, click, importlib.util, pathlib, re, sys...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `typer-0.24.1/scripts/docs.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.763)
- **Top Global Matches:** file_cluster_4: 7.763, file_cluster_13: 11.343, file_cluster_15: 11.449
- **Magnitude:** 309.3 | **LOC:** 363 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.48; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.9%), Complexity Load (formerly Cognitive Load) (59.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `remove_unused_docs_src` **(I/O & Config Routines)** (Impact: 39.4)
    * *Intent:* """ Delete .py files in docs_src that are not included in any .md file under docs/. """
  * `generate_docs_src_versions_for_file` **(Compute Cores)** (Impact: 19.9)
  * `copy_py39_to_py310` **(I/O & Config Routines)** (Impact: 9.4)
    * *Intent:* """ For each docs_src file/directory with a _py39 label that has no _py310 counterpart, copy it with...
  * `update_docs_includes_py39_to_py310` **(I/O & Config Routines)** (Impact: 5.0)
    * *Intent:* """ Update .md files in docs/en/ to replace _py39 includes with _py310 versions. For each include li...
  * `live` **(Annotated & Test Methods)** (Impact: 3.6)
    * *Intent:* """ Serve with livereload a docs site for a specific language. This only shows the actual translated...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 63 instances
* *State Mutation (weighted view):* 201
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 12`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 75`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 12`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.48
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` http.server, logging, os, pathlib, re, ruff.__main__, shutil, subprocess...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `typer-0.24.1/typer/models.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.506)
- **Top Global Matches:** file_cluster_5: 7.506, file_cluster_7: 9.486, file_cluster_12: 9.741
- **Magnitude:** 204.94 | **LOC:** 652 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **9**; blast radius 105.444; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.7%), Connectivity (formerly Api Exposure) (65.4%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 26.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 23.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 11.2)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 6.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 86`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 105.444
  * `Betweenness (structural):` 8.9e-05 | `Closeness (structural):` 0.321207
  * `Imports (Out-Degree: 2):` .core, .main, click, click.shell_completion, collections.abc, inspect, io, typing...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `typer-0.24.1/tests/test_rich_markup_mode.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.848)
- **Top Global Matches:** file_cluster_13: 7.848, file_cluster_15: 8.848, file_cluster_0: 9.031
- **Magnitude:** 191.16 | **LOC:** 333 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.48; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.9%), Complexity Load (formerly Cognitive Load) (20.1%), Connectivity (formerly Api Exposure) (9.8%)
- **Documentation Coverage:** 56.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_markup_mode_newline_mixed` **(Defensive Guards)** (Impact: 15.4)
  * `test_markup_mode_newline_pr815` **(Defensive Guards)** (Impact: 11.8)
  * `test_markup_mode_bullets_double_newline` **(Defensive Guards)** (Impact: 11.8)
  * `test_markup_mode_newline_issue447` **(Defensive Guards)** (Impact: 11.7)
  * `test_markup_mode_bullets_single_newline` **(Defensive Guards)** (Impact: 11.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 22 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 84
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 40`, Duplicated Logic `duplicate_logic: 7`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 7`, Test Assertions `test: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.48
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` os, pytest, subprocess, sys, typer, typer.completion, typer.testing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `typer-0.24.1/typer/_completion_classes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.518)
- **Top Global Matches:** file_cluster_5: 6.518, file_cluster_12: 7.105, file_cluster_7: 9.299
- **Magnitude:** 183.02 | **LOC:** 200 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 7.02; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.9%)
- **Documentation Coverage:** 97.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `complete` **(Compute Cores)** (Impact: 10.7)
  * `get_completion_args` **(Generic / Templated Code)** (Impact: 6.2)
  * `get_completion_args` **(Generic / Templated Code)** (Impact: 6.2)
  * `complete` **(Compute Cores)** (Impact: 6.1)
  * `format_completion` **(Parameter Forwarders)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 41`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.02
  * `Betweenness (structural):` 3e-05 | `Closeness (structural):` 0.223663
  * `Imports (Out-Degree: 2):` ._completion_shared, .rich_utils, click, click.parser, click.shell_completion, importlib.util, os, re...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `typer-0.24.1/typer/_completion_shared.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.967)
- **Top Global Matches:** file_cluster_12: 6.967, file_cluster_15: 7.715, file_cluster_16: 8.4
- **Magnitude:** 178.82 | **LOC:** 253 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 10.831; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.0%), Complexity Load (formerly Cognitive Load) (58.4%)
- **Documentation Coverage:** 92.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `install` **(Many-Argument Workhorses)** (Impact: 21.8)
  * `install_powershell` **(Defensive Guards)** (Impact: 14.1)
  * `install_zsh` **(Many-Argument Workhorses)** (Impact: 9.3)
    * *Intent:* # Setup Zsh and load ~/.zfunc zshrc_path = Path.home() / ".zshrc" zshrc_path.parent.mkdir(parents=Tr...
  * `install_bash` **(Many-Argument Workhorses)** (Impact: 9.2)
    * *Intent:* # Ref: https://github.com/scop/bash-completion#faq # It seems bash-completion is the official comple...
  * `get_completion_script` **(Compute Cores)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 28 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 49`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 7`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.831
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.229411
  * `Imports (Out-Degree: 0):` click, enum, os, pathlib, re, shellingham, subprocess
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `typer-0.24.1/tests/test_others.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.449)
- **Top Global Matches:** file_cluster_12: 8.449, file_cluster_13: 8.62, file_cluster_15: 8.988
- **Magnitude:** 171.12 | **LOC:** 340 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.48; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.3%), Complexity Load (formerly Cognitive Load) (14.7%), Connectivity (formerly Api Exposure) (12.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `names_callback` **(Generic / Templated Code)** (Impact: 6.2)
  * `test_callback_4_list_none` **(Annotated & Test Methods)** (Impact: 6.1)
  * `main` **(Generic / Templated Code)** (Impact: 4.6)
  * `test_completion_argument` **(Defensive Guards)** (Impact: 2.9)
  * `main` **(Parameter Forwarders)** (Impact: 2.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Amplified Cascading Flux:* 2 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 40`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 41`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Test Assertions `test: 24`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.48
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` .utils, click, os, pathlib, pytest, subprocess, sys, typer...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `typer-0.24.1/typer/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.263)
- **Top Global Matches:** file_cluster_5: 6.263, file_cluster_12: 8.199, file_cluster_7: 9.741
- **Magnitude:** 142.8 | **LOC:** 198 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 41.885; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.7%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (74.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_params_from_function` **(Compute Cores)** (Impact: 25.2)
  * `parse_boolean_env_var` **(Compute Cores)** (Impact: 7.4)
  * `_split_annotation_from_typer_annotations` **(Stateful Encapsulated Methods)** (Impact: 6.2)
  * `_param_type_to_user_string` **(Encapsulated Accessors)** (Impact: 4.7)
    * *Intent:* # Render a `ParameterInfo` subclass for use in error messages. # User code doesn't call `*Info` dire...
  * `__str__` **(Compute Cores)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 34`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 41.885
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.317848
  * `Imports (Out-Degree: 2):` ._typing, .models, collections.abc, copy, inspect, typing
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `typer-0.24.1/tests/test_type_conversion.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.518)
- **Top Global Matches:** file_cluster_5: 7.518, file_cluster_12: 8.483, file_cluster_0: 9.565
- **Magnitude:** 122.4 | **LOC:** 171 | **CtrlFlow:** 6.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.48; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.2%), Complexity Load (formerly Cognitive Load) (28.2%), Connectivity (formerly Api Exposure) (11.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `opt` **(Annotated & Test Methods)** (Impact: 4.5)
  * `opt` **(Annotated & Test Methods)** (Impact: 4.5)
  * `opt` **(Generic / Templated Code)** (Impact: 4.5)
  * `test_optional` **(Defensive Guards)** (Impact: 3.9)
  * `test_union_type_optional` **(Defensive Guards)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 26`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Test Assertions `test: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.48
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` click, enum, pathlib, pytest, typer, typer.testing, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `typer-0.24.1/tests/test_rich_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.991)
- **Top Global Matches:** file_cluster_13: 6.991, file_cluster_15: 7.378, file_cluster_11: 8.53
- **Magnitude:** 116.18 | **LOC:** 225 | **CtrlFlow:** 6.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.48; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.6%), Complexity Load (formerly Cognitive Load) (26.0%), Connectivity (formerly Api Exposure) (10.5%)
- **Documentation Coverage:** 75.7576% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_help_table_alignment_with_styled_text` **(Defensive Guards)** (Impact: 10.2)
  * `test_rich_markup_import_regression` **(Annotated & Test Methods)** (Impact: 3.8)
    * *Intent:* # Remove rich.markup if it was imported by other tests if "rich" in sys.modules: rich_module = sys.m...
  * `test_metavar_highlighter` **(Annotated & Test Methods)** (Impact: 2.8)
    * *Intent:* """ Test that the MetavarHighlighter works correctly. cf PR 1508 """
  * `main` **(Parameter Forwarders)** (Impact: 2.6)
  * `test_rich_utils_click_rewrapp` **(Annotated & Test Methods)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 56
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`
* *Risk/State:* State Mutation `state_mutation: 38`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 6`, Test Assertions `test: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.48
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` pytest, sys, tests.utils, typer, typer.completion, typer.rich_utils, typer.testing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `typer-0.24.1/typer/params.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.544)
- **Top Global Matches:** file_cluster_5: 8.544, file_cluster_7: 10.298, file_cluster_12: 10.433
- **Magnitude:** 113.26 | **LOC:** 1832 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **172** in-repo importer(s); it depends on **6**; blast radius 41.213; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (31.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Option` **(Many-Argument Workhorses)** (Impact: 31.2)
    * *Intent:* # Parameter default: Annotated[ Any | None, Doc( """
  * `Argument` **(Many-Argument Workhorses)** (Impact: 26.0)
    * *Intent:* # Parameter default: Annotated[ Any | None, Doc( """
  * `Option` **(Many-Argument Workhorses)** (Impact: 9.7)
    * *Intent:* # Overload for Option created with custom type 'parser' # Parameter default: Any | None = ..., *para...
  * `Option` **(Many-Argument Workhorses)** (Impact: 9.7)
    * *Intent:* # Overload for Option created with custom type 'click_type' # Parameter default: Any | None = ..., *...
  * `Argument` **(Many-Argument Workhorses)** (Impact: 8.5)
    * *Intent:* # Overload for Argument created with custom type 'parser' # Parameter default: Any | None = ..., *, ...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, TODO / Stub Markers `planned_debt: 9`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 81`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 41.213
  * `Betweenness (structural):` 0.000154 | `Closeness (structural):` 0.35309
  * `Imports (Out-Degree: 1):` .models, annotated_doc, click, click.shell_completion, collections.abc, typing
  * `Imported By (In-Degree: 172):` (Excluded from Brief to save tokens)

### `typer-0.24.1/typer/completion.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.26)
- **Top Global Matches:** file_cluster_5: 7.26, file_cluster_7: 8.054, file_cluster_12: 8.217
- **Magnitude:** 104.48 | **LOC:** 147 | **CtrlFlow:** 13.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **11**; blast radius 36.081; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (74.7%), Complexity Load (formerly Cognitive Load) (63.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `shell_complete` **(Many-Argument Workhorses)** (Impact: 14.3)
    * *Intent:* # Re-implement Click's shell_complete to add error message with: # Invalid completion instruction # ...
  * `show_callback` **(Defensive Guards)** (Impact: 12.9)
  * `install_callback` **(Defensive Guards)** (Impact: 10.5)
  * `get_completion_inspect_parameters` **(Generic / Templated Code)** (Impact: 3.5)
  * `_install_completion_placeholder_function` **(Stateful Encapsulated Methods)** (Impact: 2.6)
    * *Intent:* # Create a fake command function to extract the completion parameters
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 17 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 36.081
  * `Betweenness (structural):` 0.002594 | `Closeness (structural):` 0.318454
  * `Imports (Out-Degree: 5):` ._completion_classes, ._completion_shared, .models, .params, .utils, click, click.shell_completion, collections.abc...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `typer-0.24.1/scripts/deploy_docs_status.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 6.521)
- **Top Global Matches:** file_cluster_1: 6.521, file_cluster_3: 48.328, file_cluster_8: 70.117
- **Magnitude:** 101.1 | **LOC:** 128 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.48; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (73.1%), Complexity Load (formerly Cognitive Load) (68.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 25.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.48
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` github, logging, pydantic, pydantic_settings, re, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `typer-0.24.1/tests/test_tutorial/test_subcommands/test_tutorial003.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.946)
- **Top Global Matches:** file_cluster_13: 7.946, file_cluster_15: 8.133, file_cluster_11: 8.639
- **Magnitude:** 83.82 | **LOC:** 179 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.48; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (21.8%), Guard Balance (formerly Safety Score) (18.3%), Connectivity (formerly Api Exposure) (11.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_scripts` **(Type Conversions)** (Impact: 3.8)
  * `test_help` **(Defensive Guards)** (Impact: 1.8)
  * `test_help_items` **(Defensive Guards)** (Impact: 1.8)
  * `test_items_create` **(Defensive Guards)** (Impact: 1.8)
  * `test_items_sell` **(Defensive Guards)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 3 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 24`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Test Assertions `test: 19`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.48
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` docs_src.subcommands, docs_src.subcommands.tutorial003_py310, os, pytest, subprocess, sys, typer.testing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `typer-0.24.1/tests/test_ambiguous_params.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.938)
- **Top Global Matches:** file_cluster_0: 6.938, file_cluster_13: 7.154, file_cluster_11: 8.116
- **Magnitude:** 73.6 | **LOC:** 233 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.48; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.3%), Connectivity (formerly Api Exposure) (11.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_forbid_default_factory_and_default_value_in_annotated` **(Annotated & Test Methods)** (Impact: 2.6)
  * `test_forbid_default_and_default_factory_with_default_param` **(Annotated & Test Methods)** (Impact: 2.6)
  * `test_forbid_annotated_param_and_default_param` **(Annotated & Test Methods)** (Impact: 2.4)
  * `test_allow_default_factory_with_default_param` **(Annotated & Test Methods)** (Impact: 2.1)
  * `test_forbid_default_value_in_annotated_argument` **(Annotated & Test Methods)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`
* *Risk/State:* State Mutation `state_mutation: 14`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Test Assertions `test: 21`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.48
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` pytest, typer, typer.testing, typer.utils, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `typer-0.24.1/tests/test_completion/test_completion_install.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.996)
- **Top Global Matches:** file_cluster_13: 6.996, file_cluster_2: 8.083, file_cluster_15: 8.264
- **Magnitude:** 68.46 | **LOC:** 174 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.48; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (16.9%), Connectivity (formerly Api Exposure) (6.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_completion_install_zsh` **(I/O & Config Routines)** (Impact: 4.9)
  * `test_completion_install_bash` **(Defensive Guards)** (Impact: 3.9)
  * `test_completion_install_powershell` **(Annotated & Test Methods)** (Impact: 3.5)
  * `test_completion_install_fish` **(Annotated & Test Methods)** (Impact: 2.4)
  * `test_completion_install_no_shell` **(Annotated & Test Methods)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 9 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 26`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 5`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Test Assertions `test: 8`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.48
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` ..utils, docs_src.typer_app, os, pathlib, shellingham, subprocess, sys, typer.testing...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `typer-0.24.1/tests/test_annotated.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.129)
- **Top Global Matches:** file_cluster_0: 7.129, file_cluster_13: 8.063, file_cluster_11: 9.117
- **Magnitude:** 61.14 | **LOC:** 98 | **CtrlFlow:** 4.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.48; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.3%), Complexity Load (formerly Cognitive Load) (38.5%), Connectivity (formerly Api Exposure) (11.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cmd` **(Generic / Templated Code)** (Impact: 4.5)
  * `test_annotated_option_with_argname_doesnt_mutate_multiple_calls` **(Annotated & Test Methods)** (Impact: 3.9)
  * `test_annotated_custom_path` **(Annotated & Test Methods)** (Impact: 2.9)
  * `test_annotated_argument_with_default_factory` **(Annotated & Test Methods)** (Impact: 1.9)
  * `test_annotated_argument_with_default` **(Annotated & Test Methods)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.48
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` pathlib, sys, typer, typer.testing, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `typer-0.24.1/tests/test_completion/test_completion_complete.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.258)
- **Top Global Matches:** file_cluster_13: 7.258, file_cluster_2: 7.388, file_cluster_15: 7.74
- **Magnitude:** 59.44 | **LOC:** 188 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.48; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.3%), Connectivity (formerly Api Exposure) (9.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_completion_complete_subcommand_fish` **(Defensive Guards)** (Impact: 2.3)
  * `test_completion_complete_subcommand_bash` **(Defensive Guards)** (Impact: 2.2)
  * `test_completion_complete_subcommand_zsh` **(Defensive Guards)** (Impact: 2.2)
  * `test_completion_complete_subcommand_powershell` **(Defensive Guards)** (Impact: 2.2)
  * `test_completion_complete_subcommand_pwsh` **(Defensive Guards)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 10 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 10`, State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 2`, Test Assertions `test: 15`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.48
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` importlib, os, pathlib, pytest, subprocess, sys, types
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `typer-0.24.1/tests/test_completion/test_completion_option_colon.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 7.388)
- **Top Global Matches:** file_cluster_2: 7.388, file_cluster_15: 7.693, file_cluster_11: 7.932
- **Magnitude:** 52.46 | **LOC:** 220 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.48; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (32.5%), Connectivity (formerly Api Exposure) (9.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_completion_colon_bash_all` **(Defensive Guards)** (Impact: 1.8)
  * `test_completion_colon_bash_partial` **(Defensive Guards)** (Impact: 1.8)
  * `test_completion_colon_bash_single` **(Defensive Guards)** (Impact: 1.8)
  * `test_completion_colon_powershell_all` **(Defensive Guards)** (Impact: 1.8)
  * `test_completion_colon_powershell_partial` **(Defensive Guards)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 13 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 13`, State Mutation `state_mutation: 13`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Test Assertions `test: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.48
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .colon_example, os, subprocess, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `typer-0.24.1/tests/test_tutorial/test_commands/test_help/test_tutorial001.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.302)
- **Top Global Matches:** file_cluster_13: 7.302, file_cluster_15: 7.949, file_cluster_11: 8.106
- **Magnitude:** 52.36 | **LOC:** 122 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.48; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (15.5%), Connectivity (formerly Api Exposure) (11.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_help` **(Defensive Guards)** (Impact: 2.0)
  * `test_help_delete_all` **(Defensive Guards)** (Impact: 1.9)
  * `test_help_delete` **(Defensive Guards)** (Impact: 1.8)
  * `test_script` **(Defensive Guards)** (Impact: 1.8)
  * `test_help_create` **(Defensive Guards)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Test Assertions `test: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.48
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` importlib, pytest, subprocess, sys, typer.testing, types
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `typer-0.24.1/tests/test_tutorial/test_subcommands/test_tutorial001.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.075)
- **Top Global Matches:** file_cluster_13: 8.075, file_cluster_15: 8.588, file_cluster_11: 9.034
- **Magnitude:** 50.52 | **LOC:** 100 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.48; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (25.4%), Guard Balance (formerly Safety Score) (25.0%), Connectivity (formerly Api Exposure) (10.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_scripts` **(Type Conversions)** (Impact: 3.5)
  * `test_help` **(Defensive Guards)** (Impact: 1.8)
  * `test_help_items` **(Defensive Guards)** (Impact: 1.8)
  * `test_help_users` **(Defensive Guards)** (Impact: 1.8)
  * `mod` **(Type Conversions)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 3 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 12`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Test Assertions `test: 12`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.48
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` docs_src.subcommands, docs_src.subcommands.tutorial001_py310, os, pytest, subprocess, sys, typer.testing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `typer-0.24.1/tests/test_suggest_commands.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.315)
- **Top Global Matches:** file_cluster_13: 6.315, file_cluster_11: 8.788, file_cluster_15: 8.848
- **Magnitude:** 49.62 | **LOC:** 99 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.48; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.3%), Connectivity (formerly Api Exposure) (12.0%), Complexity Load (formerly Cognitive Load) (7.9%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_typo_suggestion_multiple_matches` **(Annotated & Test Methods)** (Impact: 2.9)
    * *Intent:* """Test that multiple suggestions are shown when there are multiple close matches"""
  * `test_typo_suggestion_exact_match_works` **(Annotated & Test Methods)** (Impact: 2.0)
    * *Intent:* """Test that exact matches still work normally"""
  * `test_typo_suggestion_enabled` **(Annotated & Test Methods)** (Impact: 1.8)
    * *Intent:* """Test that typo suggestions work when enabled"""
  * `test_typo_suggestion_no_matches` **(Annotated & Test Methods)** (Impact: 1.8)
    * *Intent:* """Test that no suggestions are shown when there are no close matches"""
  * `test_typo_suggestion_disabled` **(Annotated & Test Methods)** (Impact: 1.8)
    * *Intent:* """Test that typo suggestions can be explicitly disabled"""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 12`, Duplicated Logic `duplicate_logic: 9`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 5`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.48
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` typer, typer.testing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `typer-0.24.1/docs_src/progressbar/tutorial004_py310.py` (PYTHON) | Magnitude: 15.92 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 3), State Mutation (state_mutation: 3)
- `typer-0.24.1/docs_src/options/version/tutorial003_py310.py` (PYTHON) | Magnitude: 17.52 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 4)
- `typer-0.24.1/docs_src/options/version/tutorial002_py310.py` (PYTHON) | Magnitude: 17.38 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Variable Declarations (core_var_decl: 4), Branches & Conditionals (branch: 3)
- `typer-0.24.1/tests/test_completion/test_completion_complete.py` (PYTHON) | Magnitude: 59.44 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 142), Variable Declarations (core_var_decl: 54), snake_case Names (design_snake_case: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 31)
- `typer-0.24.1/docs_src/options/help/tutorial002_py310.py` (PYTHON) | Magnitude: 10.08 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6), Branches & Conditionals (branch: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `typer-0.24.1/tests/test_tutorial/test_multiple_values/test_arguments_with_multiple_values/test_tutorial001.py` (PYTHON) | Magnitude: 9.0 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Space Indentation (indent_spaces: 11), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6)
- `typer-0.24.1/tests/test_rich_import.py` (PYTHON) | Magnitude: 15.06 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Variable Declarations (core_var_decl: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), snake_case Names (design_snake_case: 6)
- `typer-0.24.1/tests/test_tutorial/test_printing/test_tutorial004.py` (PYTHON) | Magnitude: 8.96 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Space Indentation (indent_spaces: 10), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6)
- `typer-0.24.1/tests/test_tutorial/test_commands/test_context/test_tutorial004.py` (PYTHON) | Magnitude: 9.2 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 12), Defensive Checks (assert/try/guards) (safety: 6), Variable Declarations (core_var_decl: 6)
- `typer-0.24.1/docs_src/testing/app03_py310/test_main.py` (PYTHON) | Magnitude: 5.4 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), State Mutation (state_mutation: 3), Imports & Includes (import: 3), Space Indentation (indent_spaces: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `typer-0.24.1/tests/test_tutorial/test_exceptions/test_tutorial003.py` (PYTHON) | Magnitude: 9.92 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)
- `typer-0.24.1/tests/test_tutorial/test_exceptions/test_tutorial004.py` (PYTHON) | Magnitude: 9.9 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)
- `typer-0.24.1/docs_src/testing/app01_py310/test_main.py` (PYTHON) | Magnitude: 4.36 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 4), Defensive Checks (assert/try/guards) (safety: 3), State Mutation (state_mutation: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `typer-0.24.1/docs_src/options_autocompletion/tutorial004_py310.py` (PYTHON) | Magnitude: 19.76 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6), State Mutation (state_mutation: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `typer-0.24.1/typer/main.py` -> **Severity: 0.996** (Bridge: 0.01 * Flux: 99.9997%)
- `typer-0.24.1/typer/completion.py` -> **Severity: 0.259** (Bridge: 0.0026 * Flux: 100.0%)
- `typer-0.24.1/typer/testing.py` -> **Severity: 0.047** (Bridge: 0.0028 * Flux: 16.7982%)
- `typer-0.24.1/typer/__init__.py` -> **Severity: 0.034** (Bridge: 0.002 * Flux: 16.7982%)
- `typer-0.24.1/typer/core.py` -> **Severity: 0.03** (Bridge: 0.0003 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `typer-0.24.1/typer/main.py` -> **Severity: 39.839** (Embedded: 0.5376 * Error Risk: 74.1082%)
- `typer-0.24.1/typer/__init__.py` -> **Severity: 25.751** (Embedded: 0.5092 * Error Risk: 50.5714%)
- `typer-0.24.1/typer/_typing.py` -> **Severity: 25.484** (Embedded: 0.318 * Error Risk: 80.1276%)
- `typer-0.24.1/typer/core.py` -> **Severity: 24.936** (Embedded: 0.3262 * Error Risk: 76.4396%)
- `typer-0.24.1/typer/completion.py` -> **Severity: 23.804** (Embedded: 0.3185 * Error Risk: 74.749%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `typer-0.24.1/typer/main.py` -> **Severity: 14637.6** (Blast Radius: 146.376 * Doc Risk: 100.0%)
- `typer-0.24.1/typer/models.py` -> **Severity: 9226.35** (Blast Radius: 105.444 * Doc Risk: 87.5%)
- `typer-0.24.1/typer/core.py` -> **Severity: 7866.816** (Blast Radius: 81.946 * Doc Risk: 96.0%)
- `typer-0.24.1/typer/_typing.py` -> **Severity: 4456.082** (Blast Radius: 53.473 * Doc Risk: 83.3333%)
- `typer-0.24.1/typer/testing.py` -> **Severity: 4410.0** (Blast Radius: 44.1 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 462 literal sites + 1 sites through wrappers = 463

- `send_new_user_notification` (function, debug_prints, primitive): 1 call sites in 1 files -- `typer-0.24.1/docs_src/terminating/tutorial001_py310.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3974 call pairs -- scoped 45.3%, unique 0.0%, ambiguous 6.5%, external 48.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 3966 | 45.4% | 0.0% | 6.5% | 48.1% |
| shell | 8 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 476 source files by call graph, 0 headers by include count, 136 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `typer-0.24.1/typer/main.py` | 285 (+1 possible) | 71 | 19 |
| `typer-0.24.1/typer/params.py` | 171 | 198 | 0 |
| `typer-0.24.1/typer/rich_utils.py` | 5 | 10 | 19 |
| `typer-0.24.1/typer/core.py` | 4 | 5 | 18 |
| `typer-0.24.1/typer/models.py` | 4 | 17 | 280 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 96 | 96 | 0 |
| click | 15 | 27 | 0 |
| rich | 14 | 28 | 0 |
| annotated_doc | 2 | 2 | 0 |
| shellingham | 2 | 2 | 0 |
| github | 1 | 1 | 0 |
| mkdocs | 1 | 4 | 0 |
| pydantic | 1 | 1 | 0 |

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
