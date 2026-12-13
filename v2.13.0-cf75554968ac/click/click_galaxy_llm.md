# ARCHITECTURAL_BRIEF: click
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
- **Scope:** 83 analyzed artifact(s), 13711 LOC.
- **Load-bearing artifact:** `click-8.3.2/src/click/core.py` -- 33 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `click-8.3.2/src/click/core.py` -- pulls in 26 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `click-8.3.2/src/click/core.py` at magnitude 2758.76 (structural weight, not risk).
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
| Total Artifacts | 94 |
| Analyzed Artifacts (Scanned) | 83 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 11 |
| Total LOC | 13711 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 88.3% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2273 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1571 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 15.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.9587 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 49 | 13711 | 59.0% |
| MARKDOWN | 30 | 0 | 36.1% |
| XML | 3 | 0 | 3.6% |
| PLAINTEXT | 1 | 0 | 1.2% |

## 4.1 SOURCE ENCODINGS
All 83 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 48%, Large Core Modules (2) 19%, Large Core Modules (3) 16%, Declarative / Non-Code 5%, Generic / Templated Code Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 52 | 62.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 31 | 37.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 11*

**Composition by Extension & Reason:**
- `.rst`: 7x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 1x Unsupported Format (.undeterminable)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 84.9 | 20.5 | 10.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 83.6 | 41.7 | 42.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 59.5 | 3.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 15.8 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 74.9 | 21.1 | 12.3 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 98.8 | 3.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 32.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 7.3 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 76.3 | 92.7 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 155 | 23 | 5 | `click-8.3.2/src/click/core.py` |
| cleanup | 206 | 24 | 9 | `click-8.3.2/tests/test_utils.py` |
| guards | 1529 | 37 | 68 | `click-8.3.2/tests/test_options.py` |
| danger | 325 | 29 | 12 | `click-8.3.2/src/click/core.py` |
| concurrency | 58 | 13 | 2 | `click-8.3.2/tests/test_stream_lifecycle.py` |
| connectivity | 1323 | 48 | 54 | `click-8.3.2/tests/test_options.py` |
| io | 218 | 18 | 9 | `click-8.3.2/src/click/testing.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 22 | 4 | 0 | `click-8.3.2/src/click/_termui_impl.py` |
| time | 9 | 4 | 0 | `click-8.3.2/src/click/_termui_impl.py` |
| serialization | 1 | 1 | 0 | `click-8.3.2/tests/test_imports.py` |
| regex | 25 | 4 | 0 | `click-8.3.2/tests/test_options.py` |
| events | 7 | 2 | 0 | `click-8.3.2/tests/test_stream_lifecycle.py` |
| tests | 660 | 23 | 31 | `click-8.3.2/tests/test_options.py` |
| docs | 382 | 36 | 13 | `click-8.3.2/src/click/core.py` |
| debt | 138 | 20 | 5 | `click-8.3.2/tests/test_options.py` |
| mutation | 5130 | 42 | 169 | `click-8.3.2/src/click/core.py` |
| dead_code | 446 | 25 | 26 | `click-8.3.2/tests/test_options.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `click-8.3.2/src/click/testing.py` (Hits: 34)
- `click-8.3.2/tests/test_utils.py` (Hits: 31)
- `click-8.3.2/src/click/_compat.py` (Hits: 25)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **core.py** (`click-8.3.2/src/click/core.py`) — 33 inbound connections
2. **utils.py** (`click-8.3.2/src/click/utils.py`) — 28 inbound connections
3. **__init__.py** (`click-8.3.2/src/click/__init__.py`) — 24 inbound connections
4. **decorators.py** (`click-8.3.2/src/click/decorators.py`) — 21 inbound connections
5. **types.py** (`click-8.3.2/src/click/types.py`) — 13 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **core.py** (`click-8.3.2/src/click/core.py`) — 26 outbound dependencies
2. **_termui_impl.py** (`click-8.3.2/src/click/_termui_impl.py`) — 25 outbound dependencies
3. **types.py** (`click-8.3.2/src/click/types.py`) — 18 outbound dependencies
4. **test_utils.py** (`click-8.3.2/tests/test_utils.py`) — 18 outbound dependencies
5. **testing.py** (`click-8.3.2/src/click/testing.py`) — 17 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Many-Argument Workhorses)** (@ `click-8.3.2/src/click/core.py`) -> Impact: **222.5** | LOC: 157
- `__init__` **(Many-Argument Workhorses)** (@ `click-8.3.2/src/click/core.py`) -> Impact: **135.7** | LOC: 169
- `style` **(Many-Argument Workhorses)** (@ `click-8.3.2/src/click/termui.py`) -> Impact: **82.1** | LOC: 127
- `get_help_extra` **(Many-Argument Workhorses)** (@ `click-8.3.2/src/click/core.py`) -> Impact: **68.2** | LOC: 83
- `prompt` **(Many-Argument Workhorses)** (@ `click-8.3.2/src/click/termui.py`) -> Impact: **65.3** | LOC: 112
- `echo` **(Many-Argument Workhorses)** (@ `click-8.3.2/src/click/utils.py`) -> Impact: **54.0** | LOC: 101
- `open_stream` **(Many-Argument Workhorses)** (@ `click-8.3.2/src/click/_compat.py`) -> Impact: **50.5** | LOC: 79
- `version_option` **(Many-Argument Workhorses)** (@ `click-8.3.2/src/click/decorators.py`) -> Impact: **47.5** | LOC: 104
- `consume_value` **(Many-Argument Workhorses)** (@ `click-8.3.2/src/click/core.py`) -> Impact: **47.1** | LOC: 63
- `open_url` **(Many-Argument Workhorses)** (@ `click-8.3.2/src/click/_termui_impl.py`) -> Impact: **43.5** | LOC: 69

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `click-8.3.2/src/click` | 17 | 7929.7 | 48.49% | 10.84% |
| `click-8.3.2/tests` | 22 | 4222.98 | 10.22% | 0.0% |
| `click-8.3.2/docs` | 30 | 131.62 | 0.0% | 0.0% |
| `click-8.3.2/tests/typing` | 9 | 61.88 | 2.02% | 0.0% |
| `click-8.3.2/docs/_static` | 3 | 31.56 | 0.0% | 0.0% |
| `click-8.3.2` | 2 | 2.26 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `click-8.3.2/src/click/shell_completion.py` -> **59.4986%** Exposure
- `click-8.3.2/src/click/decorators.py` -> **34.4961%** Exposure
- `click-8.3.2/src/click/types.py` -> **23.8538%** Exposure
- `click-8.3.2/src/click/_winconsole.py` -> **13.7491%** Exposure
- `click-8.3.2/src/click/core.py` -> **13.6666%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `click-8.3.2/docs/conf.py` -> **100.0%** Exposure
- `click-8.3.2/src/click/_termui_impl.py` -> **100.0%** Exposure
- `click-8.3.2/src/click/_textwrap.py` -> **100.0%** Exposure
- `click-8.3.2/src/click/core.py` -> **100.0%** Exposure
- `click-8.3.2/src/click/decorators.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `click-8.3.2/tests/test_options.py` -> **88** Orphaned Functions | **26** Duplicates
- `click-8.3.2/tests/test_basic.py` -> **34** Orphaned Functions | **11** Duplicates
- `click-8.3.2/tests/test_context.py` -> **26** Orphaned Functions | **17** Duplicates
- `click-8.3.2/tests/test_arguments.py` -> **32** Orphaned Functions | **6** Duplicates
- `click-8.3.2/tests/test_commands.py` -> **28** Orphaned Functions | **9** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `288` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `click-8.3.2/src/click/core.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.858)
- **Top Global Matches:** file_cluster_5: 8.858, file_cluster_4: 8.887, file_cluster_12: 9.078
- **Magnitude:** 2758.76 | **LOC:** 3438 | **CtrlFlow:** 27.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **33** in-repo importer(s); it depends on **26**; blast radius 99.478; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.9%), Connectivity (formerly Api Exposure) (71.3%)
- **Documentation Coverage:** 56.5543% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 222.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 135.7)
  * `get_help_extra` **(Many-Argument Workhorses)** (Impact: 68.2)
  * `consume_value` **(Many-Argument Workhorses)** (Impact: 47.1)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 43.5)
    * *Intent:* # Literal[type] isn't valid, so use Type[type]
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 325 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 1037
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 363`, Structural Keywords (return/def/void/export) `structural_boundaries: 478`, Calls & Signatures With Arguments `args: 142`, Function Declarations `func_start: 140`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 387`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 127`, Imports & Includes `import: 54`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 85`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 99.478
  * `Betweenness (structural):` 0.035286 | `Closeness (structural):` 0.41
  * `Imports (Out-Degree: 10):` ._utils, .decorators, .exceptions, .formatting, .globals, .parser, .shell_completion, .termui...
  * `Imported By (In-Degree: 33):` (Excluded from Brief to save tokens)

### `click-8.3.2/tests/test_options.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.81)
- **Top Global Matches:** file_cluster_13: 7.81, file_cluster_15: 8.437, file_cluster_12: 8.979
- **Magnitude:** 859.38 | **LOC:** 2504 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 3.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.4%), Connectivity (formerly Api Exposure) (13.1%), Complexity Load (formerly Cognitive Load) (7.9%)
- **Documentation Coverage:** 84.7352% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_dual_options_custom_type_sentinel_flag_value` **(Many-Argument Workhorses)** (Impact: 22.1)
    * *Intent:* """Check that an object-based sentinel, used as a flag value, is returned as-is to a custom type tha...
  * `test_bad_defaults_for_multiple` **(Defensive Guards)** (Impact: 11.6)
  * `test_choice_usage_rendering` **(Defensive Guards)** (Impact: 10.2)
    * *Intent:* """BY default ``--help`` prints choice's values in the usage message. But ``show_choices=False`` mak...
  * `test_flag_value_on_option_with_zero_or_one_args` **(Defensive Guards)** (Impact: 9.5)
    * *Intent:* """An option with flag_value and is_flag=False can be omitted or used with 0 or 1 args. Regression t...
  * `test_custom_type_flag_value_dual_options` **(Defensive Guards)** (Impact: 8.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 231
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 491`, Calls & Signatures With Arguments `args: 166`, Function Declarations `func_start: 162`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 175`, Duplicated Logic `duplicate_logic: 26`, Unreferenced Definitions `unreferenced_by_name: 88`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 174`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 225`, Documentation Blocks `doc: 30`, Test Assertions `test: 129`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.208
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` click, click._utils, click.testing, contextlib, enum, os, pytest, re...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `click-8.3.2/src/click/_termui_impl.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.33)
- **Top Global Matches:** file_cluster_12: 8.33, file_cluster_4: 8.784, file_cluster_15: 9.681
- **Magnitude:** 817.86 | **LOC:** 853 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **25**; blast radius 7.971; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.2%), Complexity Load (formerly Cognitive Load) (63.6%)
- **Documentation Coverage:** 90.7692% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `open_url` **(Many-Argument Workhorses)** (Impact: 43.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 37.4)
  * `_pipepager` **(Many-Argument Workhorses)** (Impact: 28.7)
  * `pager` **(Compute Cores)** (Impact: 26.2)
    * *Intent:* """Decide what method to use for paging through text."""
  * `edit` **(Defensive Guards)** (Impact: 21.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 8 instances
* *Amplified Cascading Flux:* 138 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 434
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 174`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 158`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 23`, Public / Exported Surface `api: 31`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.971
  * `Betweenness (structural):` 0.000803 | `Closeness (structural):` 0.184685
  * `Imports (Out-Degree: 3):` ._compat, .exceptions, .utils, __future__, collections.abc, contextlib, gettext, io...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `click-8.3.2/src/click/types.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.971)
- **Top Global Matches:** file_cluster_12: 7.971, file_cluster_0: 8.499, file_cluster_4: 8.612
- **Magnitude:** 705.24 | **LOC:** 1210 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **18**; blast radius 20.692; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (74.9%), Guard Balance (formerly Safety Score) (62.5%)
- **Documentation Coverage:** 81.6514% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convert` **(Many-Argument Workhorses)** (Impact: 39.4)
  * `convert_type` **(Defensive Guards)** (Impact: 34.1)
    * *Intent:* """Find the most appropriate :class:`ParamType` for the given Python type. If the type isn't provide...
  * `convert` **(Many-Argument Workhorses)** (Impact: 23.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 21.3)
  * `shell_complete` **(Many-Argument Workhorses)** (Impact: 19.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 233
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 231`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 111`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 59`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 28`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.692
  * `Betweenness (structural):` 0.003641 | `Closeness (structural):` 0.269737
  * `Imports (Out-Degree: 5):` ._compat, .core, .exceptions, .shell_completion, .utils, __future__, click.shell_completion, collections.abc...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `click-8.3.2/src/click/parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.124)
- **Top Global Matches:** file_cluster_5: 7.124, file_cluster_12: 8.824, file_cluster_7: 10.131
- **Magnitude:** 480.06 | **LOC:** 533 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **11**; blast radius 18.398; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (59.9%)
- **Documentation Coverage:** 93.1034% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_value_from_state` **(Many-Argument Workhorses)** (Impact: 26.5)
  * `_unpack_args` **(Stateful Encapsulated Methods)** (Impact: 23.7)
  * `_match_short_opt` **(Stateful Encapsulated Methods)** (Impact: 21.9)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 21.4)
  * `process` **(Defensive Guards)** (Impact: 15.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 78 instances
* *State Mutation (weighted view):* 246
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 90`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.398
  * `Betweenness (structural):` 0.00205 | `Closeness (structural):` 0.244048
  * `Imports (Out-Degree: 4):` ._utils, .core, .exceptions, .shell_completion, __future__, collections, collections.abc, difflib...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `click-8.3.2/src/click/termui.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.348)
- **Top Global Matches:** file_cluster_4: 6.348, file_cluster_6: 10.836, file_cluster_12: 11.179
- **Magnitude:** 468.26 | **LOC:** 884 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **16**; blast radius 15.969; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.4%), Guard Balance (formerly Safety Score) (62.6%)
- **Documentation Coverage:** 77.2727% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `style` **(Many-Argument Workhorses)** (Impact: 82.1)
  * `prompt` **(Many-Argument Workhorses)** (Impact: 65.3)
  * `confirm` **(Many-Argument Workhorses)** (Impact: 32.2)
  * `_build_prompt` **(Stateful Encapsulated Methods)** (Impact: 16.6)
  * `progressbar` **(Many-Argument Workhorses)** (Impact: 12.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 140
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 118`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 48`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 20`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.969
  * `Betweenness (structural):` 0.007199 | `Closeness (structural):` 0.253086
  * `Imports (Out-Degree: 6):` ._compat, ._termui_impl, .exceptions, .globals, .types, .utils, __future__, collections.abc...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `click-8.3.2/src/click/_compat.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.112)
- **Top Global Matches:** file_cluster_12: 7.112, file_cluster_5: 7.785, file_cluster_7: 9.757
- **Magnitude:** 409.5 | **LOC:** 623 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **15**; blast radius 189.497; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (74.6%), Guard Balance (formerly Safety Score) (65.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 87.9121% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `open_stream` **(Many-Argument Workhorses)** (Impact: 50.5)
  * `_force_correct_text_stream` **(Many-Argument Workhorses)** (Impact: 24.8)
  * `_make_text_stream` **(Stateful Encapsulated Methods)** (Impact: 8.3)
  * `should_strip_ansi` **(Compute Cores)** (Impact: 7.3)
  * `_find_binary_reader` **(Stateful Encapsulated Methods)** (Impact: 6.5)
    * *Intent:* # We need to figure out if the given stream is already binary. # This can happen because the officia...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 159`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 60`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 25`, Public / Exported Surface `api: 26`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 189.497
  * `Betweenness (structural):` 0.006625 | `Closeness (structural):` 0.30116
  * `Imports (Out-Degree: 1):` ._winconsole, __future__, codecs, collections.abc, colorama, errno, io, locale...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `click-8.3.2/src/click/decorators.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.146)
- **Top Global Matches:** file_cluster_5: 7.146, file_cluster_12: 8.715, file_cluster_0: 9.007
- **Magnitude:** 400.98 | **LOC:** 552 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **10**; blast radius 23.066; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.7%), Connectivity (formerly Api Exposure) (66.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `version_option` **(Many-Argument Workhorses)** (Impact: 47.5)
  * `command` **(Many-Argument Workhorses)** (Impact: 30.4)
  * `decorator` **(Defensive Guards)** (Impact: 15.8)
  * `callback` **(Defensive Guards)** (Impact: 15.6)
  * `make_pass_decorator` **(Generic / Templated Code)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 141
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 51`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 12`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 23.066
  * `Betweenness (structural):` 0.000652 | `Closeness (structural):` 0.297101
  * `Imports (Out-Degree: 3):` .core, .globals, .utils, __future__, functools, gettext, importlib.metadata, inspect...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `click-8.3.2/src/click/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.274)
- **Top Global Matches:** file_cluster_12: 7.274, file_cluster_5: 8.275, file_cluster_4: 8.676
- **Magnitude:** 398.46 | **LOC:** 628 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **28** in-repo importer(s); it depends on **14**; blast radius 60.356; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.0%), Connectivity (formerly Api Exposure) (52.3%)
- **Documentation Coverage:** 74.0741% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `echo` **(Many-Argument Workhorses)** (Impact: 54.0)
  * `make_default_short_help` **(Compute Cores)** (Impact: 23.2)
    * *Intent:* """Returns a condensed version of help string."""
  * `_detect_program_name` **(Many-Argument Workhorses)** (Impact: 18.2)
  * `_expand_args` **(Many-Argument Workhorses)** (Impact: 15.9)
  * `get_app_dir` **(Many-Argument Workhorses)** (Impact: 14.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 52 instances
* *State Mutation (weighted view):* 160
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 126`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 56`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 19`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 60.356
  * `Betweenness (structural):` 0.007543 | `Closeness (structural):` 0.372727
  * `Imports (Out-Degree: 3):` ._compat, .exceptions, .globals, __future__, collections.abc, errno, functools, glob...
  * `Imported By (In-Degree: 28):` (Excluded from Brief to save tokens)

### `click-8.3.2/src/click/testing.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.699)
- **Top Global Matches:** file_cluster_5: 6.699, file_cluster_12: 7.576, file_cluster_7: 9.224
- **Magnitude:** 368.4 | **LOC:** 575 | **CtrlFlow:** 10.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **17**; blast radius 7.451; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (73.1%), Connectivity (formerly Api Exposure) (53.0%), Complexity Load (formerly Cognitive Load) (52.9%)
- **Documentation Coverage:** 83.0508% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `isolation` **(Many-Argument Workhorses)** (Impact: 36.7)
  * `invoke` **(Many-Argument Workhorses)** (Impact: 29.6)
  * `make_input_stream` **(Defensive Guards)** (Impact: 9.6)
  * `__init__` **(Generic / Templated Code)** (Impact: 5.4)
  * `isolated_filesystem` **(Defensive Guards)** (Impact: 5.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 174
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 88`
* *Architecture:* File & Network I/O `io: 34`, Public / Exported Surface `api: 28`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.451
  * `Betweenness (structural):` 0.003021 | `Closeness (structural):` 0.060976
  * `Imports (Out-Degree: 5):` ._compat, .core, .formatting, .termui, .utils, __future__, _typeshed, collections.abc...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `click-8.3.2/tests/test_context.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.391)
- **Top Global Matches:** file_cluster_12: 7.391, file_cluster_13: 8.019, file_cluster_5: 9.04
- **Magnitude:** 359.66 | **LOC:** 783 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 3.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.2%), Connectivity (formerly Api Exposure) (12.5%), Complexity Load (formerly Cognitive Load) (12.0%)
- **Documentation Coverage:** 86.014% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_hiding_of_unset_sentinel_in_callbacks` **(Annotated & Test Methods)** (Impact: 6.4)
    * *Intent:* """Fix: https://github.com/pallets/click/issues/3136"""
  * `test_no_state_leaks` **(Defensive Guards)** (Impact: 5.6)
    * *Intent:* """Demonstrate state leaks with a specific case of the generic test above. Use a logger as a real-wo...
  * `test_with_resource_nested_exception` **(Defensive Guards)** (Impact: 5.5)
  * `__exit__` **(Generic / Templated Code)** (Impact: 5.1)
  * `__exit__` **(Generic / Templated Code)** (Impact: 5.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 103
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 227`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 95`, Duplicated Logic `duplicate_logic: 17`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Public / Exported Surface `api: 79`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 81`, Documentation Blocks `doc: 13`, Test Assertions `test: 38`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.208
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` click, click.core, click.decorators, contextlib, logging, pytest, types
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `click-8.3.2/src/click/shell_completion.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.268)
- **Top Global Matches:** file_cluster_0: 7.268, file_cluster_15: 7.96, file_cluster_16: 8.226
- **Magnitude:** 356.22 | **LOC:** 668 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **11**; blast radius 29.946; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.2%), Debt Markers (formerly Tech Debt) (59.5%)
- **Documentation Coverage:** 55.3191% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_resolve_context` **(Many-Argument Workhorses)** (Impact: 23.1)
  * `_resolve_incomplete` **(Many-Argument Workhorses)** (Impact: 22.2)
  * `_is_incomplete_option` **(Stateful Encapsulated Methods)** (Impact: 17.1)
    * *Intent:* """Determine if the given parameter is an option that needs a value. :param args: List of complete a...
  * `shell_complete` **(Many-Argument Workhorses)** (Impact: 11.6)
  * `_is_incomplete_argument` **(Stateful Encapsulated Methods)** (Impact: 11.5)
    * *Intent:* """Determine if the given parameter is an argument that can still accept values. :param ctx: Invocat...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 169
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 75`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 23`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 29.946
  * `Betweenness (structural):` 0.000226 | `Closeness (structural):` 0.244048
  * `Imports (Out-Degree: 2):` .core, .utils, __future__, collections.abc, gettext, os, re, shlex...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `click-8.3.2/tests/test_termui.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.751)
- **Top Global Matches:** file_cluster_13: 7.751, file_cluster_15: 8.041, file_cluster_10: 8.358
- **Magnitude:** 351.86 | **LOC:** 713 | **CtrlFlow:** 6.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 3.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.4%), Complexity Load (formerly Cognitive Load) (25.7%), Connectivity (formerly Api Exposure) (12.0%)
- **Documentation Coverage:** 97.6378% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_flag_value_prompt` **(Many-Argument Workhorses)** (Impact: 30.8)
  * `test_progressbar_item_show_func` **(Defensive Guards)** (Impact: 9.4)
    * *Intent:* """item_show_func should show the current item being yielded."""
  * `test_progressbar_length_hint` **(Defensive Guards)** (Impact: 8.3)
  * `test_progressbar_update` **(Defensive Guards)** (Impact: 8.0)
  * `test_progressbar_update_with_item_show_func` **(Defensive Guards)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 187`, Calls & Signatures With Arguments `args: 72`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 47`, Unreferenced Definitions `unreferenced_by_name: 35`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 54`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Documentation Blocks `doc: 4`, Test Assertions `test: 68`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.208
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` click._compat, click._termui_impl, click.exceptions, platform, pytest, tempfile, time
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `click-8.3.2/tests/test_basic.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.348)
- **Top Global Matches:** file_cluster_13: 6.348, file_cluster_15: 7.948, file_cluster_11: 8.623
- **Magnitude:** 326.6 | **LOC:** 742 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 3.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.2%), Connectivity (formerly Api Exposure) (13.1%), Complexity Load (formerly Cognitive Load) (9.7%)
- **Documentation Coverage:** 90.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_uuid_option` **(Defensive Guards)** (Impact: 6.8)
  * `test_string_option` **(Defensive Guards)** (Impact: 6.7)
  * `test_int_option` **(Defensive Guards)** (Impact: 6.7)
  * `test_float_option` **(Defensive Guards)** (Impact: 6.7)
  * `test_file_lazy_mode` **(Annotated & Test Methods)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 247`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 68`, Duplicated Logic `duplicate_logic: 11`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 76`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 115`, Documentation Blocks `doc: 7`, Test Assertions `test: 40`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.208
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` __future__, click, click._utils, enum, itertools, os, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `click-8.3.2/tests/test_arguments.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.539)
- **Top Global Matches:** file_cluster_13: 6.539, file_cluster_15: 8.227, file_cluster_11: 8.863
- **Magnitude:** 296.16 | **LOC:** 630 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 3.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (37.8%), Connectivity (formerly Api Exposure) (13.1%), Complexity Load (formerly Cognitive Load) (11.3%)
- **Documentation Coverage:** 95.4887% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_nargs_envvar` **(Defensive Guards)** (Impact: 12.1)
  * `test_required_argument` **(Defensive Guards)** (Impact: 6.7)
    * *Intent:* """Test how a required argument is processing the provided values."""
  * `inout` **(Annotated & Test Methods)** (Impact: 5.5)
  * `test_file_args` **(Defensive Guards)** (Impact: 5.3)
  * `test_deprecated_warning` **(Defensive Guards)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 178`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 42`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 67`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 69`, Documentation Blocks `doc: 4`, Test Assertions `test: 48`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.208
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` click, click._utils, pytest, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `click-8.3.2/tests/test_commands.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.602)
- **Top Global Matches:** file_cluster_13: 6.602, file_cluster_15: 7.873, file_cluster_12: 8.282
- **Magnitude:** 293.36 | **LOC:** 576 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 3.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.7%), Connectivity (formerly Api Exposure) (13.2%), Complexity Load (formerly Cognitive Load) (12.7%)
- **Documentation Coverage:** 93.8931% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_iter_params_for_processing` **(Defensive Guards)** (Impact: 8.9)
  * `test_help_param_priority` **(Defensive Guards)** (Impact: 7.6)
    * *Intent:* """Cover the edge-case in which the eagerness of help option was not respected, because it was inter...
  * `test_object_propagation` **(Annotated & Test Methods)** (Impact: 6.6)
  * `test_invoked_subcommand` **(Defensive Guards)** (Impact: 5.3)
  * `test_custom_parser` **(Defensive Guards)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 158`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 48`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 9`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* Public / Exported Surface `api: 66`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 4`, Test Assertions `test: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.208
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` click, optparse, pytest, re
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `click-8.3.2/tests/test_stream_lifecycle.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.923)
- **Top Global Matches:** file_cluster_13: 6.923, file_cluster_10: 8.157, file_cluster_15: 8.48
- **Magnitude:** 292.16 | **LOC:** 539 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 3.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (98.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.6%), Complexity Load (formerly Cognitive Load) (23.8%)
- **Documentation Coverage:** 43.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_invoke_with_threads_writing_to_streams` **(Annotated & Test Methods)** (Impact: 5.1)
    * *Intent:* """Threads writing to ``click.echo()`` during invocation."""
  * `cli` **(Annotated & Test Methods)** (Impact: 4.7)
  * `test_invoke_with_thread_pool` **(Annotated & Test Methods)** (Impact: 3.7)
    * *Intent:* # --------------------------------------------------------------------------- # Category 4: Multi-th...
  * `cli` **(Callbacks & Closures)** (Impact: 3.2)
  * `test_exception_does_not_corrupt_next_invoke` **(Defensive Guards)** (Impact: 3.2)
    * *Intent:* """A failed invoke must not break subsequent invocations."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 21 instances
* *Async & Concurrency (weighted view):* 28
* *State Mutation (weighted view):* 119
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 141`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 47`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 77`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* File & Network I/O `io: 20`, Public / Exported Surface `api: 47`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 67`, Documentation Blocks `doc: 27`, Test Assertions `test: 34`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.208
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` __future__, click, click.testing, concurrent.futures, gc, io, logging, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `click-8.3.2/tests/test_testing.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.047)
- **Top Global Matches:** file_cluster_13: 6.047, file_cluster_11: 7.933, file_cluster_15: 8.017
- **Magnitude:** 268.08 | **LOC:** 472 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 3.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.2%), Complexity Load (formerly Cognitive Load) (30.1%), Connectivity (formerly Api Exposure) (13.2%)
- **Documentation Coverage:** 94.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_exit_code_and_output_from_sys_exit` **(Annotated & Test Methods)** (Impact: 4.4)
    * *Intent:* # See issue #362 @click.command() def cli_string(): click.echo("hello world") sys.exit("error") @cli...
  * `test_runner_with_stream` **(Defensive Guards)** (Impact: 4.0)
  * `test_runner` **(Annotated & Test Methods)** (Impact: 3.8)
  * `test_echo_stdin_stream` **(Annotated & Test Methods)** (Impact: 3.8)
  * `test` **(Annotated & Test Methods)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 171`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 76`, Duplicated Logic `duplicate_logic: 7`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 57`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 86`, Documentation Blocks `doc: 3`, Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.208
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` click, click.exceptions, click.testing, io, os, pytest, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `click-8.3.2/tests/test_utils.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.788)
- **Top Global Matches:** file_cluster_13: 7.788, file_cluster_15: 8.018, file_cluster_10: 8.53
- **Magnitude:** 252.18 | **LOC:** 749 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 3.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (37.1%), Complexity Load (formerly Cognitive Load) (14.5%), Connectivity (formerly Api Exposure) (10.2%)
- **Documentation Coverage:** 92.3913% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_prompts` **(Defensive Guards)** (Impact: 9.0)
  * `test_echo_via_pager` **(Many-Argument Workhorses)** (Impact: 6.3)
  * `test_echo_writing_to_standard_error` **(Defensive Guards)** (Impact: 5.5)
  * `test_make_default_short_help` **(Defensive Guards)** (Impact: 4.9)
  * `test_unset_sentinel` **(Defensive Guards)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 11 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 219`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 68`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* File & Network I/O `io: 31`, Public / Exported Surface `api: 40`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 97`, Documentation Blocks `doc: 3`, Test Assertions `test: 56`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.208
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` click._compat, click._termui_impl, click._utils, click.utils, collections, contextlib, decimal, fractions...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `click-8.3.2/src/click/formatting.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.701)
- **Top Global Matches:** file_cluster_5: 6.701, file_cluster_12: 7.637, file_cluster_7: 9.753
- **Magnitude:** 247.58 | **LOC:** 302 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **8**; blast radius 16.303; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.2%), Connectivity (formerly Api Exposure) (61.0%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wrap_text` **(Many-Argument Workhorses)** (Impact: 37.8)
  * `write_dl` **(Many-Argument Workhorses)** (Impact: 22.3)
  * `write_usage` **(Many-Argument Workhorses)** (Impact: 10.8)
    * *Intent:* """Writes a usage line into the buffer. :param prog: the program name. :param args: whitespace separ...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 9.8)
  * `join_options` **(Generic / Templated Code)** (Impact: 6.6)
    * *Intent:* """Given a list of option strings this joins them in the most appropriate way and returns them in th...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 39`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 17`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.303
  * `Betweenness (structural):` 0.007478 | `Closeness (structural):` 0.25625
  * `Imports (Out-Degree: 3):` ._compat, ._textwrap, .parser, __future__, collections.abc, contextlib, gettext, shutil
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `click-8.3.2/src/click/exceptions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.284)
- **Top Global Matches:** file_cluster_4: 7.284, file_cluster_12: 8.156, file_cluster_15: 8.37
- **Magnitude:** 226.68 | **LOC:** 309 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **8**; blast radius 43.165; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.4%), Connectivity (formerly Api Exposure) (72.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `format_message` **(Compute Cores)** (Impact: 24.6)
  * `show` **(Compute Cores)** (Impact: 9.7)
  * `format_message` **(Compute Cores)** (Impact: 6.2)
  * `__str__` **(Compute Cores)** (Impact: 6.0)
  * `_join_param_hints` **(Encapsulated Accessors)** (Impact: 5.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 41`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 43.165
  * `Betweenness (structural):` 0.006195 | `Closeness (structural):` 0.284722
  * `Imports (Out-Degree: 4):` ._compat, .core, .globals, .utils, __future__, collections.abc, gettext, typing
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `click-8.3.2/tests/test_shell_completion.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.945)
- **Top Global Matches:** file_cluster_12: 6.945, file_cluster_5: 8.869, file_cluster_13: 9.485
- **Magnitude:** 175.36 | **LOC:** 562 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 3.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (31.6%), Connectivity (formerly Api Exposure) (10.7%), Complexity Load (formerly Cognitive Load) (9.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_words` **(Encapsulated Accessors)** (Impact: 4.1)
  * `test_zsh_full_complete_with_colons` **(Annotated & Test Methods)** (Impact: 3.0)
  * `test_nested_group` **(Generic / Templated Code)** (Impact: 2.9)
  * `test_full_complete` **(Annotated & Test Methods)** (Impact: 2.5)
  * `test_files_closed` **(Annotated & Test Methods)** (Impact: 2.4)
    * *Intent:* # Don't make the ResourceWarning give an error
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 202`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 53`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 40`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 99`, Documentation Blocks `doc: 3`, Test Assertions `test: 51`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.208
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` click.core, click.shell_completion, click.types, collections.abc, pytest, textwrap, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `click-8.3.2/tests/test_defaults.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.248)
- **Top Global Matches:** file_cluster_12: 7.248, file_cluster_13: 7.52, file_cluster_10: 9.349
- **Magnitude:** 173.04 | **LOC:** 357 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 3.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.3%), Complexity Load (formerly Cognitive Load) (18.0%), Connectivity (formerly Api Exposure) (10.7%)
- **Documentation Coverage:** 54.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lookup_default` **(Defensive Guards)** (Impact: 8.7)
  * `test_lookup_default_override_respected` **(Defensive Guards)** (Impact: 8.0)
    * *Intent:* """A subclass override of ``lookup_default()`` should be called by Click internals, not bypassed by ...
  * `test_default_map_source` **(Defensive Guards)** (Impact: 5.8)
    * *Intent:* """``get_parameter_source()`` reports the correct origin for a parameter value across the resolution...
  * `test_default_map_with_callable_flag_value` **(Defensive Guards)** (Impact: 5.4)
    * *Intent:* """``default_map`` entries should override the auto-aligned callable ``flag_value``, and callable en...
  * `test_lookup_default_returns_hides_sentinel` **(Defensive Guards)** (Impact: 4.5)
    * *Intent:* """``lookup_default()`` should return ``None`` for missing keys, not :attr:`UNSET`. Regression test ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 37`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 12`, Test Assertions `test: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.208
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` click, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `click-8.3.2/src/click/_winconsole.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.458)
- **Top Global Matches:** file_cluster_12: 6.458, file_cluster_5: 6.846, file_cluster_7: 8.993
- **Magnitude:** 171.12 | **LOC:** 297 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 164.31; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_windows_console_stream` **(Stateful Encapsulated Methods)** (Impact: 15.1)
  * `readinto` **(Compute Cores)** (Impact: 11.8)
  * `write` **(Compute Cores)** (Impact: 6.1)
  * `_get_error_message` **(Encapsulated Accessors)** (Impact: 4.5)
  * `get_buffer` **(Defensive Guards)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 79
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 49`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 15`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 164.31
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.195993
  * `Imports (Out-Degree: 1):` ._compat, __future__, collections.abc, ctypes, ctypes.wintypes, io, msvcrt, sys...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `click-8.3.2/tests/test_chain.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.451)
- **Top Global Matches:** file_cluster_13: 6.451, file_cluster_15: 8.057, file_cluster_11: 8.356
- **Magnitude:** 147.9 | **LOC:** 246 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 3.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.6%), Connectivity (formerly Api Exposure) (13.4%), Complexity Load (formerly Cognitive Load) (5.8%)
- **Documentation Coverage:** 90.2439% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_pipeline` **(Defensive Guards)** (Impact: 15.1)
  * `process_pipeline` **(Compute Cores)** (Impact: 7.2)
  * `test_chaining_help` **(Defensive Guards)** (Impact: 3.0)
  * `processor` **(Parameter Forwarders)** (Impact: 3.0)
  * `processor` **(Parameter Forwarders)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 43`
* *Risk/State:* State Mutation `state_mutation: 11`, Duplicated Logic `duplicate_logic: 14`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 4`, Test Assertions `test: 16`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.208
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` click, pytest, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `click-8.3.2/src/click/core.py` (PYTHON) | Magnitude: 2758.76 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1644), Structural Keywords (return/def/void/export) (structural_boundaries: 478), Variable Declarations (core_var_decl: 427), State Mutation (state_mutation: 387)
- `click-8.3.2/src/click/_utils.py` (PYTHON) | Magnitude: 9.74 | Delta: **0.153** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), State Mutation (state_mutation: 6), Variable Declarations (core_var_decl: 6), UPPER_CASE Names (design_upper_case: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `click-8.3.2/src/click/core.py` -> **Severity: 3.529** (Bridge: 0.0353 * Flux: 100.0%)
- `click-8.3.2/src/click/utils.py` -> **Severity: 0.754** (Bridge: 0.0075 * Flux: 100.0%)
- `click-8.3.2/src/click/formatting.py` -> **Severity: 0.748** (Bridge: 0.0075 * Flux: 100.0%)
- `click-8.3.2/src/click/termui.py` -> **Severity: 0.72** (Bridge: 0.0072 * Flux: 99.9995%)
- `click-8.3.2/src/click/_compat.py` -> **Severity: 0.662** (Bridge: 0.0066 * Flux: 99.998%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `click-8.3.2/src/click/core.py` -> **Severity: 31.545** (Embedded: 0.41 * Error Risk: 76.9386%)
- `click-8.3.2/src/click/utils.py` -> **Severity: 26.471** (Embedded: 0.3727 * Error Risk: 71.0197%)
- `click-8.3.2/src/click/decorators.py` -> **Severity: 21.313** (Embedded: 0.2971 * Error Risk: 71.7377%)
- `click-8.3.2/src/click/exceptions.py` -> **Severity: 21.193** (Embedded: 0.2847 * Error Risk: 74.4336%)
- `click-8.3.2/src/click/parser.py` -> **Severity: 20.41** (Embedded: 0.244 * Error Risk: 83.6311%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `click-8.3.2/src/click/_compat.py` -> **Severity: 16659.079** (Blast Radius: 189.497 * Doc Risk: 87.9121%)
- `click-8.3.2/src/click/_winconsole.py` -> **Severity: 16431.0** (Blast Radius: 164.31 * Doc Risk: 100.0%)
- `click-8.3.2/src/click/core.py` -> **Severity: 5625.909** (Blast Radius: 99.478 * Doc Risk: 56.5543%)
- `click-8.3.2/src/click/utils.py` -> **Severity: 4470.816** (Blast Radius: 60.356 * Doc Risk: 74.0741%)
- `click-8.3.2/src/click/exceptions.py` -> **Severity: 4316.5** (Blast Radius: 43.165 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 141 literal sites + 6 sites through wrappers = 147

- `f` (function, panics_and_aborts, primitive): 6 call sites in 4 files -- `click-8.3.2/tests/test_utils.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3659 call pairs -- scoped 49.2%, unique 0.0%, ambiguous 11.2%, external 39.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 3659 | 49.2% | 0.0% | 11.2% | 39.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 48 source files by call graph, 0 headers by include count, 35 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `click-8.3.2/src/click/decorators.py` | 20 | 169 | 6 |
| `click-8.3.2/src/click/core.py` | 19 (+13 possible) | 121 | 42 |
| `click-8.3.2/src/click/types.py` | 15 | 60 | 68 |
| `click-8.3.2/src/click/testing.py` | 11 (+1 possible) | 80 | 31 |
| `click-8.3.2/src/click/formatting.py` | 9 (+4 possible) | 24 | 14 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 17 | 17 | 0 |
| typing_extensions | 13 | 13 | 0 |
| _typeshed | 1 | 1 | 0 |
| colorama | 1 | 1 | 0 |
| pallets_sphinx_themes | 1 | 1 | 0 |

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
