# ARCHITECTURAL_BRIEF: pydantic-settings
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
- **Scope:** 46 analyzed artifact(s), 11091 LOC.
- **Load-bearing artifact:** `pydantic_settings-2.13.1/pydantic_settings/main.py` -- 23 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pydantic_settings-2.13.1/pydantic_settings/sources/providers/cli.py` -- pulls in 29 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pydantic_settings-2.13.1/pydantic_settings/sources/providers/cli.py` at magnitude 1993.56 (structural weight, not risk).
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
| Total Artifacts | 55 |
| Analyzed Artifacts (Scanned) | 46 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 9 |
| Total LOC | 11091 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 83.6% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.1962 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4124 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 31.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.057 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 36 | 10821 | 78.3% |
| YAML | 2 | 132 | 4.3% |
| MARKDOWN | 2 | 0 | 4.3% |
| CSS | 2 | 100 | 4.3% |
| MAKEFILE | 1 | 29 | 2.2% |
| XML | 1 | 0 | 2.2% |
| HTML | 1 | 8 | 2.2% |
| JSON | 1 | 1 | 2.2% |

## 4.1 SOURCE ENCODINGS
All 46 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 24%, Data / Markup / Trivial 22%, Large Core Modules (2) 15%, Declarative / Non-Code 9%, Generic / Templated Code Files 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 44 | 95.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 4.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 9*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')
- `.yml`: 1x Zero-Density Threshold (LOC: 61, Signals: 0)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 86.0 | 22.0 | 12.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 83.7 | 49.3 | 50.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 54.1 | 1.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 17.4 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 54.7 | 18.6 | 12.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 66.2 | 2.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 39.9 | 6.5 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 65.2 | 85.9 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 327 | 15 | 6 | `pydantic_settings-2.13.1/tests/test_settings.py` |
| cleanup | 199 | 14 | 5 | `pydantic_settings-2.13.1/tests/test_source_cli.py` |
| guards | 1139 | 32 | 33 | `pydantic_settings-2.13.1/tests/test_settings.py` |
| danger | 461 | 28 | 25 | `pydantic_settings-2.13.1/pydantic_settings/sources/providers/cli.py` |
| concurrency | 25 | 6 | 2 | `pydantic_settings-2.13.1/tests/conftest.py` |
| connectivity | 1188 | 38 | 30 | `pydantic_settings-2.13.1/tests/test_settings.py` |
| io | 165 | 16 | 9 | `pydantic_settings-2.13.1/tests/test_settings.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 5 | 2 | 0 | `pydantic_settings-2.13.1/tests/test_settings.py` |
| serialization | 26 | 8 | 1 | `pydantic_settings-2.13.1/pydantic_settings/sources/providers/cli.py` |
| regex | 7 | 4 | 0 | `pydantic_settings-2.13.1/pydantic_settings/sources/providers/cli.py` |
| events | 0 | 0 | 0 | - |
| tests | 696 | 16 | 24 | `pydantic_settings-2.13.1/tests/test_settings.py` |
| docs | 192 | 29 | 13 | `pydantic_settings-2.13.1/tests/test_source_yaml.py` |
| debt | 66 | 12 | 4 | `pydantic_settings-2.13.1/tests/test_source_yaml.py` |
| mutation | 4049 | 38 | 126 | `pydantic_settings-2.13.1/tests/test_settings.py` |
| dead_code | 371 | 14 | 12 | `pydantic_settings-2.13.1/tests/test_settings.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 8 | 1 | 0 | `pydantic_settings-2.13.1/docs/extra/tweaks.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.7925**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pydantic_settings-2.13.1/tests/test_settings.py` (Hits: 83)
- `pydantic_settings-2.13.1/tests/test_source_yaml.py` (Hits: 17)
- `pydantic_settings-2.13.1/tests/test_source_pyproject_toml.py` (Hits: 16)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **main.py** (`pydantic_settings-2.13.1/pydantic_settings/main.py`) — 23 inbound connections
2. **base.py** (`pydantic_settings-2.13.1/pydantic_settings/sources/base.py`) — 15 inbound connections
3. **types.py** (`pydantic_settings-2.13.1/pydantic_settings/sources/types.py`) — 12 inbound connections
4. **__init__.py** (`pydantic_settings-2.13.1/pydantic_settings/__init__.py`) — 11 inbound connections
5. **env.py** (`pydantic_settings-2.13.1/pydantic_settings/sources/providers/env.py`) — 10 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **cli.py** (`pydantic_settings-2.13.1/pydantic_settings/sources/providers/cli.py`) — 29 outbound dependencies
2. **main.py** (`pydantic_settings-2.13.1/pydantic_settings/main.py`) — 19 outbound dependencies
3. **test_settings.py** (`pydantic_settings-2.13.1/tests/test_settings.py`) — 19 outbound dependencies
4. **base.py** (`pydantic_settings-2.13.1/pydantic_settings/sources/base.py`) — 17 outbound dependencies
5. **utils.py** (`pydantic_settings-2.13.1/pydantic_settings/sources/utils.py`) — 17 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_settings_init_sources` **(Many-Argument Workhorses)** (@ `pydantic_settings-2.13.1/pydantic_settings/main.py`) -> Impact: **206.2** | LOC: 181
- `__init__` **(Many-Argument Workhorses)** (@ `pydantic_settings-2.13.1/pydantic_settings/sources/providers/cli.py`) -> Impact: **144.1** | LOC: 129
- `_add_parser_args` **(Many-Argument Workhorses)** (@ `pydantic_settings-2.13.1/pydantic_settings/sources/providers/cli.py`) -> Impact: **126.5** | LOC: 150
- `_add_parser_submodels` **(Many-Argument Workhorses)** (@ `pydantic_settings-2.13.1/pydantic_settings/sources/providers/cli.py`) -> Impact: **104.2** | LOC: 83
- `_serialized_args` **(Many-Argument Workhorses)** (@ `pydantic_settings-2.13.1/pydantic_settings/sources/providers/cli.py`) -> Impact: **70.0** | LOC: 77
- `explode_env_vars` **(Many-Argument Workhorses)** (@ `pydantic_settings-2.13.1/pydantic_settings/sources/providers/env.py`) -> Impact: **57.0** | LOC: 67
  * *Intent:* """ Process env_vars and extract the values of keys containing env_nested_delimiter into nested dictionaries. This is applied to a single field, hence...
- `__init__` **(Many-Argument Workhorses)** (@ `pydantic_settings-2.13.1/pydantic_settings/sources/providers/nested_secrets.py`) -> Impact: **54.0** | LOC: 111
- `_help_format` **(Stateful Encapsulated Methods)** (@ `pydantic_settings-2.13.1/pydantic_settings/sources/providers/cli.py`) -> Impact: **50.3** | LOC: 26
- `_annotation_contains_types` **(Many-Argument Workhorses)** (@ `pydantic_settings-2.13.1/pydantic_settings/sources/utils.py`) -> Impact: **49.8** | LOC: 43
- `test_docs_examples` **(Many-Argument Workhorses)** (@ `pydantic_settings-2.13.1/tests/test_docs.py`) -> Impact: **49.4** | LOC: 58

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pydantic_settings-2.13.1/tests` | 15 | 3967.5 | 11.46% | 0.0% |
| `pydantic_settings-2.13.1/pydantic_settings/sources/providers` | 13 | 3174.22 | 46.87% | 0.0% |
| `pydantic_settings-2.13.1/pydantic_settings/sources` | 4 | 873.08 | 26.62% | 13.51% |
| `pydantic_settings-2.13.1/pydantic_settings` | 5 | 798.14 | 13.77% | 3.65% |
| `pydantic_settings-2.13.1/docs` | 2 | 73.62 | 0.0% | 0.0% |
| `pydantic_settings-2.13.1/.github/workflows` | 1 | 23.22 | 5.49% | 0.0% |
| `pydantic_settings-2.13.1` | 2 | 22.08 | 0.0% | 0.0% |
| `pydantic_settings-2.13.1/docs/theme` | 1 | 14.16 | 0.0% | 0.0% |
| `pydantic_settings-2.13.1/.github` | 1 | 10.52 | 0.0% | 0.0% |
| `pydantic_settings-2.13.1/docs/extra` | 2 | 0.96 | 2.52% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pydantic_settings-2.13.1/pydantic_settings/sources/base.py` -> **54.0591%** Exposure
- `pydantic_settings-2.13.1/pydantic_settings/utils.py` -> **18.2426%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pydantic_settings-2.13.1/pydantic_settings/main.py` -> **100.0%** Exposure
- `pydantic_settings-2.13.1/pydantic_settings/sources/base.py` -> **100.0%** Exposure
- `pydantic_settings-2.13.1/pydantic_settings/sources/providers/cli.py` -> **100.0%** Exposure
- `pydantic_settings-2.13.1/pydantic_settings/sources/providers/env.py` -> **100.0%** Exposure
- `pydantic_settings-2.13.1/pydantic_settings/sources/providers/gcp.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pydantic_settings-2.13.1/tests/test_settings.py` -> **183** Orphaned Functions | **8** Duplicates
- `pydantic_settings-2.13.1/tests/test_source_cli.py` -> **76** Orphaned Functions | **5** Duplicates
- `pydantic_settings-2.13.1/tests/test_source_yaml.py` -> **17** Orphaned Functions | **17** Duplicates
- `pydantic_settings-2.13.1/tests/test_source_gcp_secret_manager.py` -> **24** Orphaned Functions | **8** Duplicates
- `pydantic_settings-2.13.1/tests/test_source_pyproject_toml.py` -> **12** Orphaned Functions | **7** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `284` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pydantic_settings-2.13.1/pydantic_settings/sources/providers/cli.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 12.858)
- **Top Global Matches:** file_cluster_6: 12.858, file_cluster_4: 15.36, file_cluster_5: 17.849
- **Magnitude:** 1993.56 | **LOC:** 1523 | **CtrlFlow:** 31.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **29**; blast radius 24.419; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.5%)
- **Documentation Coverage:** 90.4255% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 144.1)
  * `_add_parser_args` **(Many-Argument Workhorses)** (Impact: 126.5)
  * `_add_parser_submodels` **(Many-Argument Workhorses)** (Impact: 104.2)
  * `_serialized_args` **(Many-Argument Workhorses)** (Impact: 70.0)
  * `_help_format` **(Stateful Encapsulated Methods)** (Impact: 50.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 227 instances
* *State Mutation (weighted view):* 735
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 324`, Structural Keywords (return/def/void/export) `structural_boundaries: 254`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 122`, State Mutation `state_mutation: 281`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 24.419
  * `Betweenness (structural):` 0.002814 | `Closeness (structural):` 0.304766
  * `Imports (Out-Degree: 7):` ...exceptions, ...utils, ..types, ..utils, .env, __future__, argparse, collections...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pydantic_settings-2.13.1/tests/test_settings.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.877)
- **Top Global Matches:** file_cluster_12: 8.877, file_cluster_0: 9.184, file_cluster_5: 9.847
- **Magnitude:** 1410.94 | **LOC:** 3443 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 9.333; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.7%), Connectivity (formerly Api Exposure) (15.0%), Complexity Load (formerly Cognitive Load) (12.5%)
- **Documentation Coverage:** 94.3182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_discriminated_union_with_callable_discriminator` **(Defensive Guards)** (Impact: 10.3)
  * `get_discriminator_value` **(Defensive Guards)** (Impact: 9.1)
  * `check_for_deprecated_attributes` **(Defensive Guards)** (Impact: 7.2)
  * `test_alias_resolution_init_source` **(Defensive Guards)** (Impact: 7.1)
  * `test_nested_env_max_split` **(Type Conversions)** (Impact: 6.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 374
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 940`, Calls & Signatures With Arguments `args: 219`, Function Declarations `func_start: 217`, Class / Struct Declarations `class_start: 256`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 346`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 183`
* *Architecture:* File & Network I/O `io: 83`, Public / Exported Surface `api: 458`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 348`, Documentation Blocks `doc: 15`, Test Assertions `test: 255`, Resource Cleanup (close/free/dispose) `cleanup: 56`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.333
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` annotated_types, collections.abc, dataclasses, datetime, dotenv, enum, json, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pydantic_settings-2.13.1/tests/test_source_cli.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.626)
- **Top Global Matches:** file_cluster_12: 7.626, file_cluster_5: 8.535, file_cluster_0: 10.563
- **Magnitude:** 1054.04 | **LOC:** 3207 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 9.333; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.4%), Concurrency Surface (formerly Concurrency) (21.6%), Complexity Load (formerly Cognitive Load) (16.7%)
- **Documentation Coverage:** 98.2979% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_cli_metavar_format` **(Defensive Guards)** (Impact: 22.8)
  * `test_cli_bool_flags` **(Many-Argument Workhorses)** (Impact: 13.9)
  * `test_cli_user_settings_source` **(Defensive Guards)** (Impact: 13.4)
  * `test_cli_list_arg` **(Many-Argument Workhorses)** (Impact: 11.7)
  * `test_cli_subcommand_union` **(Defensive Guards)** (Impact: 11.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 48 instances
* *Async & Concurrency (weighted view):* 20
* *State Mutation (weighted view):* 343
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 682`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 104`, Class / Struct Declarations `class_start: 175`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 247`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 76`
* *Architecture:* Public / Exported Surface `api: 278`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 289`, Documentation Blocks `doc: 13`, Test Assertions `test: 183`, Resource Cleanup (close/free/dispose) `cleanup: 106`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.333
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` argparse, asyncio, enum, pathlib, pydantic, pydantic._internal._repr, pydantic_settings, pydantic_settings.sources...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pydantic_settings-2.13.1/pydantic_settings/main.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.305)
- **Top Global Matches:** file_cluster_5: 10.305, file_cluster_4: 11.556, file_cluster_12: 11.709
- **Magnitude:** 738.38 | **LOC:** 902 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **19**; blast radius 100.91; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.1%), Concurrency Surface (formerly Concurrency) (66.2%)
- **Documentation Coverage:** 96.2963% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_settings_init_sources` **(Many-Argument Workhorses)** (Impact: 206.2)
  * `run` **(Many-Argument Workhorses)** (Impact: 37.9)
  * `_settings_restore_init_kwarg_names` **(Many-Argument Workhorses)** (Impact: 28.1)
  * `_settings_build_values` **(Stateful Encapsulated Methods)** (Impact: 21.5)
  * `run_subcommand` **(Many-Argument Workhorses)** (Impact: 20.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 91 instances
* *Async & Concurrency (weighted view):* 21
* *State Mutation (weighted view):* 292
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, State Mutation `state_mutation: 110`
* *Architecture:* Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 100.91
  * `Betweenness (structural):` 0.110382 | `Closeness (structural):` 0.51122
  * `Imports (Out-Degree: 8):` .exceptions, .sources, .sources.utils, __future__, argparse, asyncio, collections.abc, inspect...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `pydantic_settings-2.13.1/pydantic_settings/sources/base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.603)
- **Top Global Matches:** file_cluster_5: 10.603, file_cluster_7: 12.884, file_cluster_12: 13.445
- **Magnitude:** 526.16 | **LOC:** 580 | **CtrlFlow:** 32.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **17**; blast radius 70.874; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.7%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (54.1%)
- **Documentation Coverage:** 56.5217% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_replace_field_names_case_insensitively` **(Many-Argument Workhorses)** (Impact: 41.9)
    * *Intent:* """ Replace field names in values dict by looking in models fields insensitively. By having the foll...
  * `_extract_field_info` **(Many-Argument Workhorses)** (Impact: 40.6)
    * *Intent:* """ Extracts field info. This info is used to get the value of field from environment variables. It ...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 33.4)
  * `get_subcommand` **(Many-Argument Workhorses)** (Impact: 29.5)
  * `_read_files` **(Stateful Encapsulated Methods)** (Impact: 23.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 65 instances
* *State Mutation (weighted view):* 205
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, State Mutation `state_mutation: 75`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 70.874
  * `Betweenness (structural):` 0.00978 | `Closeness (structural):` 0.396196
  * `Imports (Out-Degree: 5):` ..exceptions, ..utils, .types, .utils, __future__, abc, collections.abc, dataclasses...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `pydantic_settings-2.13.1/tests/test_source_gcp_secret_manager.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.475)
- **Top Global Matches:** file_cluster_0: 7.475, file_cluster_12: 8.104, file_cluster_5: 8.616
- **Magnitude:** 410.28 | **LOC:** 748 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 9.333; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (22.2%), Connectivity (formerly Api Exposure) (11.9%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mock_secret_client_factory` **(Stateful Encapsulated Methods)** (Impact: 12.8)
  * `_create_client` **(Stateful Encapsulated Methods)** (Impact: 12.6)
  * `test_secret_version_annotation` **(Many-Argument Workhorses)** (Impact: 11.3)
  * `test_secret_version_no_fallback` **(Many-Argument Workhorses)** (Impact: 10.0)
    * *Intent:* """ Test that we do NOT fallback to 'latest' if a specific version is requested but missing. """
  * `test_secret_manager_mapping_retrieval_cases` **(Many-Argument Workhorses)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 155
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 95`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* Public / Exported Surface `api: 57`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 13`, Test Assertions `test: 90`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.333
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` google.cloud.secretmanager, pydantic, pydantic_core._pydantic_core, pydantic_settings, pydantic_settings.sources, pydantic_settings.sources.providers.gcp, pydantic_settings.sources.types, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pydantic_settings-2.13.1/pydantic_settings/sources/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 14.974)
- **Top Global Matches:** file_cluster_5: 14.974, file_cluster_6: 15.213, file_cluster_4: 15.279
- **Magnitude:** 303.82 | **LOC:** 284 | **CtrlFlow:** 35.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **17**; blast radius 52.675; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (52.2%)
- **Documentation Coverage:** 68.4211% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_annotation_contains_types` **(Many-Argument Workhorses)** (Impact: 49.8)
  * `_get_alias_names` **(Many-Argument Workhorses)** (Impact: 46.9)
  * `_annotation_is_complex` **(Stateful Encapsulated Methods)** (Impact: 22.3)
    * *Intent:* # If the model is a root model, the root annotation should be used to # evaluate the complexity. ann...
  * `_substitute_typevars` **(Stateful Encapsulated Methods)** (Impact: 13.2)
    * *Intent:* """Substitute TypeVars in a type annotation with concrete types from param_map."""
  * `parse_env_vars` **(Generic / Templated Code)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 34`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 8`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 52.675
  * `Betweenness (structural):` 0.002488 | `Closeness (structural):` 0.34087
  * `Imports (Out-Degree: 3):` ..exceptions, ..utils, .types, __future__, collections, collections.abc, dataclasses, enum...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `pydantic_settings-2.13.1/pydantic_settings/sources/providers/env.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 12.036)
- **Top Global Matches:** file_cluster_6: 12.036, file_cluster_8: 13.906, file_cluster_4: 18.102
- **Magnitude:** 288.64 | **LOC:** 311 | **CtrlFlow:** 35.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **14**; blast radius 44.448; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 46.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `explode_env_vars` **(Many-Argument Workhorses)** (Impact: 57.0)
    * *Intent:* """ Process env_vars and extract the values of keys containing env_nested_delimiter into nested dict...
  * `next_field` **(Many-Argument Workhorses)** (Impact: 38.5)
    * *Intent:* # Default value of `case_sensitive` is `None`, because we don't want to break existing behavior. # W...
  * `prepare_field_value` **(Many-Argument Workhorses)** (Impact: 34.1)
    * *Intent:* """ Prepare value for the field. * Extract value for nested field. * Deserialize value to python obj...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 14.8)
  * `_coerce_env_val_strict` **(Stateful Encapsulated Methods)** (Impact: 13.1)
    * *Intent:* """ Coerce environment string values based on field annotation if model config is `strict=True`. Arg...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 36`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 44.448
  * `Betweenness (structural):` 0.005101 | `Closeness (structural):` 0.360178
  * `Imports (Out-Degree: 5):` ...utils, ..base, ..types, ..utils, __future__, collections.abc, os, pydantic...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `pydantic_settings-2.13.1/tests/test_source_yaml.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.273)
- **Top Global Matches:** file_cluster_0: 7.273, file_cluster_13: 9.045, file_cluster_5: 10.052
- **Magnitude:** 228.3 | **LOC:** 614 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 9.333; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.4%), Connectivity (formerly Api Exposure) (12.6%), Complexity Load (formerly Cognitive Load) (4.8%)
- **Documentation Coverage:** 86.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multiple_file_yaml_deep_merge` **(Defensive Guards)** (Impact: 5.5)
  * `test_yaml_config_section_unusual_literal_keys` **(Generic / Templated Code)** (Impact: 5.0)
    * *Intent:* """Test that keys with leading/trailing/consecutive dots can be accessed as literal keys."""
  * `test_yaml_config_section_with_literal_dots` **(Defensive Guards)** (Impact: 4.3)
    * *Intent:* """Test that keys containing literal dots can be accessed using greedy matching."""
  * `settings_customise_sources` **(Generic / Templated Code)** (Impact: 3.1)
  * `test_yaml_file` **(Defensive Guards)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 129`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 50`, Duplicated Logic `duplicate_logic: 17`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 57`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 22`, Test Assertions `test: 40`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.333
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` pathlib, pydantic, pydantic_settings, pytest, yaml
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pydantic_settings-2.13.1/pydantic_settings/sources/providers/gcp.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.527)
- **Top Global Matches:** file_cluster_5: 6.527, file_cluster_12: 7.826, file_cluster_7: 9.876
- **Magnitude:** 205.0 | **LOC:** 242 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 13.698; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.3%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 40.3)
  * `get_field_value` **(Many-Argument Workhorses)** (Impact: 28.2)
    * *Intent:* """Override get_field_value to get the secret value from GCP Secret Manager. Look for a SecretVersio...
  * `__getitem__` **(Compute Cores)** (Impact: 11.1)
  * `_secret_name_map` **(Stateful Encapsulated Methods)** (Impact: 9.5)
  * `_select_case_insensitive_secret` **(Stateful Encapsulated Methods)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.698
  * `Betweenness (structural):` 0.00068 | `Closeness (structural):` 0.226398
  * `Imports (Out-Degree: 4):` ..types, .env, __future__, collections.abc, functools, google.auth, google.auth.credentials, google.cloud.secretmanager...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pydantic_settings-2.13.1/tests/test_docs.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.56)
- **Top Global Matches:** file_cluster_6: 9.56, file_cluster_4: 12.659, file_cluster_8: 17.102
- **Magnitude:** 144.92 | **LOC:** 118 | **CtrlFlow:** 30.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 9.333; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (77.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (38.5%), Connectivity (formerly Api Exposure) (8.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_docs_examples` **(Many-Argument Workhorses)** (Impact: 49.4)
  * `set` **(Type Conversions)** (Impact: 6.3)
  * `get` **(Compute Cores)** (Impact: 5.3)
  * `skip_docs_tests` **(Interface Declarations)** (Impact: 3.3)
  * `print_callback` **(Parameter Forwarders)** (Impact: 3.3)
    * *Intent:* # make error display uniform s = re.sub(r'(https://errors.pydantic.dev)/.+?/', r'\1/2/', print_state...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 24`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 9`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.333
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, pathlib, platform, pytest, pytest_examples, pytest_examples.config, pytest_examples.lint, re...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pydantic_settings-2.13.1/tests/test_source_nested_secrets.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.498)
- **Top Global Matches:** file_cluster_15: 6.498, file_cluster_13: 8.241, file_cluster_11: 8.313
- **Magnitude:** 133.76 | **LOC:** 429 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 9.333; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.5%), Connectivity (formerly Api Exposure) (11.3%), Complexity Load (formerly Cognitive Load) (8.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multiple_secrets_dirs` **(Defensive Guards)** (Impact: 26.5)
  * `test_env_ignore_empty` **(Many-Argument Workhorses)** (Impact: 5.8)
  * `settings_customise_sources` **(Many-Argument Workhorses)** (Impact: 3.3)
  * `settings_customise_sources` **(Parameter Forwarders)** (Impact: 3.1)
  * `settings_customise_sources` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* State Mutation `state_mutation: 20`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 30`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Test Assertions `test: 18`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.333
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` enum, os, pydantic, pydantic_settings, pydantic_settings.sources.providers.nested_secrets, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pydantic_settings-2.13.1/pydantic_settings/sources/providers/azure.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.963)
- **Top Global Matches:** file_cluster_5: 7.963, file_cluster_12: 8.0, file_cluster_0: 8.876
- **Magnitude:** 130.8 | **LOC:** 160 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 16.078; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.7%), Complexity Load (formerly Cognitive Load) (64.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_load_remote` **(Stateful Encapsulated Methods)** (Impact: 16.5)
  * `__getitem__` **(Compute Cores)** (Impact: 14.8)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 11.2)
  * `_extract_field_info` **(Stateful Encapsulated Methods)** (Impact: 10.4)
  * `__init__` **(Encapsulated Accessors)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.078
  * `Betweenness (structural):` 0.003076 | `Closeness (structural):` 0.229679
  * `Imports (Out-Degree: 3):` .env, __future__, azure.core.credentials, azure.core.exceptions, azure.keyvault.secrets, collections.abc, pydantic.alias_generators, pydantic.fields...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pydantic_settings-2.13.1/pydantic_settings/sources/providers/nested_secrets.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.945)
- **Top Global Matches:** file_cluster_5: 7.945, file_cluster_12: 8.433, file_cluster_7: 10.049
- **Magnitude:** 121.22 | **LOC:** 167 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **14**; blast radius 13.373; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 54.0)
  * `validate_secrets_path` **(Compute Cores)** (Impact: 19.9)
  * `load_secrets` **(Generic / Templated Code)** (Impact: 4.5)
  * `__repr__` **(Parameter Forwarders)** (Impact: 1.5)
  * `first_not_none` **(Callbacks & Closures)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 11`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 6`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.373
  * `Betweenness (structural):` 0.002718 | `Closeness (structural):` 0.217094
  * `Imports (Out-Degree: 8):` ...exceptions, ...main, ...sources, ...utils, ..base, ..utils, .env, .secrets...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pydantic_settings-2.13.1/tests/test_source_pyproject_toml.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.371)
- **Top Global Matches:** file_cluster_0: 7.371, file_cluster_13: 8.654, file_cluster_12: 9.954
- **Magnitude:** 119.8 | **LOC:** 320 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 9.333; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (35.4%), Connectivity (formerly Api Exposure) (12.2%), Complexity Load (formerly Cognitive Load) (4.9%)
- **Documentation Coverage:** 73.6842% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_pyproject_toml_file_parent` **(Defensive Guards)** (Impact: 3.7)
  * `test_pyproject_toml_no_file_too_shallow` **(Defensive Guards)** (Impact: 3.5)
  * `test_pyproject_toml_file_explicit` **(Defensive Guards)** (Impact: 3.4)
  * `test_pyproject_toml_file` **(Defensive Guards)** (Impact: 2.9)
  * `test___init___no_file` **(Defensive Guards)** (Impact: 2.8)
    * *Intent:* """Test __init__ no file."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 34`, Duplicated Logic `duplicate_logic: 7`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 33`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 15`, Test Assertions `test: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.333
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` pathlib, pydantic, pydantic_settings, pytest, pytest_mock, sys, tomli
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pydantic_settings-2.13.1/tests/test_source_json.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.546)
- **Top Global Matches:** file_cluster_0: 7.546, file_cluster_13: 8.965, file_cluster_12: 9.058
- **Magnitude:** 116.82 | **LOC:** 223 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 9.333; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.6%), Complexity Load (formerly Cognitive Load) (13.0%), Connectivity (formerly Api Exposure) (12.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `json_config_path` **(C Struct Operations)** (Impact: 8.4)
  * `test_multiple_file_json_merge` **(Defensive Guards)** (Impact: 5.0)
  * `settings_customise_sources` **(Generic / Templated Code)** (Impact: 3.1)
  * `settings_customise_sources` **(Generic / Templated Code)** (Impact: 3.1)
  * `settings_customise_sources` **(Generic / Templated Code)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 19`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 29`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 2`, Test Assertions `test: 9`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.333
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` importlib.abc, importlib.resources, importlib.resources.abc, json, pathlib, pydantic, pydantic_settings, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pydantic_settings-2.13.1/tests/test_source_azure_key_vault.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.562)
- **Top Global Matches:** file_cluster_0: 7.562, file_cluster_12: 7.851, file_cluster_13: 8.487
- **Magnitude:** 109.2 | **LOC:** 315 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 9.333; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.6%), Complexity Load (formerly Cognitive Load) (14.3%), Connectivity (formerly Api Exposure) (10.4%)
- **Documentation Coverage:** 41.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_snake_case_conversion` **(Defensive Guards)** (Impact: 13.2)
    * *Intent:* """Test that secret names are mapped to snake case in field names."""
  * `test_azure_key_vault_settings_source` **(Defensive Guards)** (Impact: 4.1)
    * *Intent:* """Test AzureKeyVaultSettingsSource."""
  * `_raise_resource_not_found_when_getting_parent_secret_name` **(Stateful Encapsulated Methods)** (Impact: 3.9)
  * `test_dash_to_underscore_translation` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* """Test that dashes in secret names are mapped to underscores in field names."""
  * `test_snake_case_conversion_missing_alias` **(Annotated & Test Methods)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 23`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 11`, Test Assertions `test: 24`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.333
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` azure.core.exceptions, azure.identity, azure.keyvault.secrets, pydantic, pydantic_settings, pydantic_settings.sources.providers.azure, pytest, pytest_mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pydantic_settings-2.13.1/pydantic_settings/sources/providers/dotenv.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.996)
- **Top Global Matches:** file_cluster_4: 9.996, file_cluster_6: 10.407, file_cluster_5: 14.137
- **Magnitude:** 108.42 | **LOC:** 171 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **13**; blast radius 23.966; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.0%), Guard Balance (formerly Safety Score) (64.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Compute Cores)** (Impact: 27.2)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 12.3)
  * `_read_env_files` **(Stateful Encapsulated Methods)** (Impact: 7.8)
  * `_static_read_env_file` **(Stateful Encapsulated Methods)** (Impact: 5.4)
  * `read_env_file` **(Many-Argument Workhorses)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 23.966
  * `Betweenness (structural):` 0.000874 | `Closeness (structural):` 0.304766
  * `Imports (Out-Degree: 5):` ..types, ..utils, .env, __future__, collections.abc, dotenv, os, pathlib...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pydantic_settings-2.13.1/pydantic_settings/sources/providers/yaml.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.512)
- **Top Global Matches:** file_cluster_5: 7.512, file_cluster_12: 8.027, file_cluster_7: 8.88
- **Magnitude:** 80.0 | **LOC:** 131 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 14.756; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (42.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_traverse_nested_section` **(Many-Argument Workhorses)** (Impact: 16.2)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 14.5)
  * `_read_file` **(Encapsulated Accessors)** (Impact: 3.7)
  * `import_yaml` **(Defensive Guards)** (Impact: 2.4)
  * `__repr__` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 12`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 6`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.756
  * `Betweenness (structural):` 0.001083 | `Closeness (structural):` 0.229679
  * `Imports (Out-Degree: 3):` ..base, ..types, __future__, pathlib, pydantic_settings.main, typing, yaml
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pydantic_settings-2.13.1/pydantic_settings/sources/providers/secrets.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.198)
- **Top Global Matches:** file_cluster_5: 8.198, file_cluster_12: 8.874, file_cluster_7: 9.425
- **Magnitude:** 75.58 | **LOC:** 133 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **11**; blast radius 27.37; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (64.7%), Connectivity (formerly Api Exposure) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Defensive Guards)** (Impact: 15.5)
    * *Intent:* """ Build fields from "secrets" files. """
  * `get_field_value` **(Many-Argument Workhorses)** (Impact: 13.5)
    * *Intent:* """ Gets the value for field from secret file and a flag to determine whether value is complex. Args...
  * `find_case_path` **(Many-Argument Workhorses)** (Impact: 12.1)
    * *Intent:* """ Find a file within path's directory matching filename, optionally ignoring case. Args: dir_path:...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 7.4)
  * `__repr__` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 6`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 6`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.37
  * `Betweenness (structural):` 0.003249 | `Closeness (structural):` 0.316957
  * `Imports (Out-Degree: 5):` ...exceptions, ..base, ..types, __future__, os, pathlib, pydantic.fields, pydantic_settings.main...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `pydantic_settings-2.13.1/docs/index.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 63.1 | **LOC:** 3155 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 9.333; role: Isolated/Orphan
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.333
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` pydantic_settings.md, alias.md, fields.md
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pydantic_settings-2.13.1/tests/test_source_toml.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.404)
- **Top Global Matches:** file_cluster_0: 7.404, file_cluster_13: 8.83, file_cluster_5: 8.838
- **Magnitude:** 59.14 | **LOC:** 161 | **CtrlFlow:** 4.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 9.333; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.7%), Connectivity (formerly Api Exposure) (10.9%), Complexity Load (formerly Cognitive Load) (6.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multiple_file_toml_merge` **(Defensive Guards)** (Impact: 5.5)
  * `test_toml_file` **(Defensive Guards)** (Impact: 3.1)
  * `settings_customise_sources` **(Generic / Templated Code)** (Impact: 3.1)
  * `settings_customise_sources` **(Generic / Templated Code)** (Impact: 3.1)
  * `settings_customise_sources` **(Generic / Templated Code)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 13`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 15`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 6`, Test Assertions `test: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.333
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` pathlib, pydantic, pydantic_settings, pytest, sys, tomli
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pydantic_settings-2.13.1/tests/test_source_aws_secrets_manager.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.112)
- **Top Global Matches:** file_cluster_5: 8.112, file_cluster_12: 8.292, file_cluster_0: 9.046
- **Magnitude:** 58.66 | **LOC:** 161 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 9.333; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.5%), Connectivity (formerly Api Exposure) (10.9%), Complexity Load (formerly Cognitive Load) (6.8%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_secret_manager_case_insensitive_success` **(Defensive Guards)** (Impact: 3.2)
    * *Intent:* """Test secret manager getitem case insensitive success."""
  * `settings_customise_sources` **(Generic / Templated Code)** (Impact: 3.1)
  * `settings_customise_sources` **(Generic / Templated Code)** (Impact: 3.1)
  * `test_aws_secrets_manager_settings_source` **(Defensive Guards)** (Impact: 3.0)
    * *Intent:* """Test AWSSecretsManagerSettingsSource."""
  * `test___call__` **(Defensive Guards)** (Impact: 2.6)
    * *Intent:* """Test __call__."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 19`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 15`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 10`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.333
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` boto3, json, moto, os, pydantic, pydantic_settings, pydantic_settings.sources.providers.aws, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pydantic_settings-2.13.1/tests/test_precedence_and_merging.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.885)
- **Top Global Matches:** file_cluster_0: 7.885, file_cluster_13: 8.44, file_cluster_15: 8.617
- **Magnitude:** 54.16 | **LOC:** 137 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 9.333; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.6%), Connectivity (formerly Api Exposure) (11.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_merging_preserves_earlier_values` **(Defensive Guards)** (Impact: 3.6)
    * *Intent:* # Prove that merging preserves earlier source values: init -> env -> dotenv -> secrets -> defaults #...
  * `settings_customise_sources` **(Generic / Templated Code)** (Impact: 3.1)
  * `test_precedence_env_over_dotenv` **(Type Conversions)** (Impact: 2.3)
  * `test_precedence_dotenv_over_secrets` **(Defensive Guards)** (Impact: 2.3)
    * *Intent:* # create dotenv env_file = tmp_path / '.env' env_file.write_text('FOO=from-dotenv\n') # create secre...
  * `test_init_kwargs_override_env_with_alias_and_extra_forbid` **(Type Conversions)** (Impact: 2.2)
    * *Intent:* # Reproduction for https://github.com/pydantic/pydantic-settings/issues/744 class Settings(BaseSetti...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 15`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Test Assertions `test: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.333
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, pathlib, pydantic, pydantic_settings, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pydantic_settings-2.13.1/tests/conftest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.076)
- **Top Global Matches:** file_cluster_13: 8.076, file_cluster_0: 8.398, file_cluster_15: 8.723
- **Magnitude:** 53.28 | **LOC:** 125 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 9.333; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (23.4%), Connectivity (formerly Api Exposure) (10.3%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write` **(Generic / Templated Code)** (Impact: 3.7)
  * `clear` **(Parameter Forwarders)** (Impact: 3.0)
  * `cd_tmp_path` **(I/O & Config Routines)** (Impact: 2.7)
    * *Intent:* """Change directory into the value of the ``tmp_path`` fixture. .. rubric:: Example .. code-block:: ...
  * `set` **(Type Conversions)** (Impact: 2.1)
  * `docs_test_env` **(Type Conversions)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 11`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.333
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, collections.abc, os, pathlib, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `pydantic_settings-2.13.1/tests/test_utils.py` (PYTHON) | Magnitude: 3.68 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `pydantic_settings-2.13.1/pydantic_settings/sources/providers/__init__.py` (PYTHON) | Magnitude: 17.84 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Imports & Includes (import: 11), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `pydantic_settings-2.13.1/pydantic_settings/sources/__init__.py` (PYTHON) | Magnitude: 18.62 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Imports & Includes (import: 14), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `pydantic_settings-2.13.1/pydantic_settings/sources/providers/azure.py` (PYTHON) | Magnitude: 130.8 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 113), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Variable Declarations (core_var_decl: 26), Branches & Conditionals (branch: 25)
- `pydantic_settings-2.13.1/pydantic_settings/sources/utils.py` (PYTHON) | Magnitude: 303.82 | Delta: **0.239** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 186), Structural Keywords (return/def/void/export) (structural_boundaries: 95), Branches & Conditionals (branch: 62), Variable Declarations (core_var_decl: 40)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `pydantic_settings-2.13.1/docs/extra/tweaks.css` (CSS) | Magnitude: 0.17 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Class / Struct Declarations (class_start: 12), UI Components (ui_framework: 8), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 2)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pydantic_settings-2.13.1/pydantic_settings/main.py` -> **Severity: 11.038** (Bridge: 0.1104 * Flux: 100.0%)
- `pydantic_settings-2.13.1/pydantic_settings/sources/__init__.py` -> **Severity: 1.279** (Bridge: 0.0989 * Flux: 12.9411%)
- `pydantic_settings-2.13.1/pydantic_settings/sources/base.py` -> **Severity: 0.978** (Bridge: 0.0098 * Flux: 100.0%)
- `pydantic_settings-2.13.1/pydantic_settings/__init__.py` -> **Severity: 0.691** (Bridge: 0.03 * Flux: 23.0415%)
- `pydantic_settings-2.13.1/pydantic_settings/sources/providers/env.py` -> **Severity: 0.51** (Bridge: 0.0051 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pydantic_settings-2.13.1/pydantic_settings/main.py` -> **Severity: 38.905** (Embedded: 0.5112 * Error Risk: 76.103%)
- `pydantic_settings-2.13.1/pydantic_settings/sources/base.py` -> **Severity: 33.154** (Embedded: 0.3962 * Error Risk: 83.6804%)
- `pydantic_settings-2.13.1/pydantic_settings/sources/utils.py` -> **Severity: 27.27** (Embedded: 0.3409 * Error Risk: 80.0%)
- `pydantic_settings-2.13.1/pydantic_settings/sources/providers/env.py` -> **Severity: 26.719** (Embedded: 0.3602 * Error Risk: 74.1819%)
- `pydantic_settings-2.13.1/pydantic_settings/utils.py` -> **Severity: 25.245** (Embedded: 0.3156 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pydantic_settings-2.13.1/pydantic_settings/main.py` -> **Severity: 9717.26** (Blast Radius: 100.91 * Doc Risk: 96.2963%)
- `pydantic_settings-2.13.1/pydantic_settings/sources/types.py` -> **Severity: 7583.6** (Blast Radius: 75.836 * Doc Risk: 100.0%)
- `pydantic_settings-2.13.1/pydantic_settings/sources/base.py` -> **Severity: 4005.919** (Blast Radius: 70.874 * Doc Risk: 56.5217%)
- `pydantic_settings-2.13.1/pydantic_settings/sources/utils.py` -> **Severity: 3604.081** (Blast Radius: 52.675 * Doc Risk: 68.4211%)
- `pydantic_settings-2.13.1/pydantic_settings/utils.py` -> **Severity: 3041.75** (Blast Radius: 60.835 * Doc Risk: 50.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2519 call pairs -- scoped 38.9%, unique 0.0%, ambiguous 7.5%, external 53.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 2519 | 38.9% | 0.0% | 7.5% | 53.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 34 source files by call graph, 0 headers by include count, 12 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pydantic_settings-2.13.1/pydantic_settings/sources/base.py` | 8 (+5 possible) | 15 | 51 |
| `pydantic_settings-2.13.1/pydantic_settings/sources/utils.py` | 7 | 30 | 45 |
| `pydantic_settings-2.13.1/pydantic_settings/utils.py` | 7 | 13 | 11 |
| `pydantic_settings-2.13.1/pydantic_settings/main.py` | 3 | 69 | 76 |
| `pydantic_settings-2.13.1/pydantic_settings/sources/providers/secrets.py` | 3 | 3 | 2 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pydantic | 21 | 43 | 0 |
| pytest | 12 | 12 | 0 |
| typing_inspection | 5 | 6 | 0 |
| pytest_mock | 3 | 3 | 0 |
| tomli | 3 | 3 | 0 |
| boto3 | 2 | 2 | 0 |
| google | 2 | 4 | 0 |
| pydantic_core | 2 | 2 | 0 |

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
