# ARCHITECTURAL_BRIEF: black
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/psf/black.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 335 analyzed artifact(s), 28897 LOC.
- **Load-bearing artifact:** `src/black/mode.py` -- 19 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/black/__init__.py` -- pulls in 38 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/black/trans.py` at magnitude 2070.96 (structural weight, not risk).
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
| Total Artifacts | 453 |
| Analyzed Artifacts (Scanned) | 335 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 118 |
| Total LOC | 28897 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 74.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3141 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2612 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.1876 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 9 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 300 | 27665 | 89.6% |
| YAML | 16 | 1059 | 4.8% |
| MARKDOWN | 11 | 0 | 3.3% |
| PLAINTEXT | 6 | 0 | 1.8% |
| DOCKERFILE | 1 | 18 | 0.3% |
| JSON | 1 | 155 | 0.3% |

## 4.1 SOURCE ENCODINGS
All 335 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 31%, Declarative / Non-Code 24%, Interface Declarations Files 12%, Parameter Forwarders Files 11%, Large Core Modules (3) 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 318 | 94.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 17 | 5.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 118*

**Composition by Extension & Reason:**
- `.md`: 27x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 14x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 8002 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 41441 LOC)
- `no_extension`: 19x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 9x Excluded (Unsupported Extension: '.toml'), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ipynb`: 6x Excluded (Unsupported Extension: '.ipynb')
- `.cfg`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yaml`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.diff`: 4x Excluded (Unsupported Extension: '.diff')
- `.pie`: 3x Excluded (Unsupported Extension: '.pie'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ini`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Unsupported Extension: '.ini')
- `.vim`: 2x Excluded (Unsupported Extension: '.vim')
- `.svg`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 2x Excluded (Explicitly Denied Extension: '.png')
- `.cff`: 1x Excluded (Unsupported Extension: '.cff')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.2 | 10.3 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.1 | 35.7 | 51.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 1.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.5 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 84.9 | 7.2 | 3.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 9.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 10.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 23.1 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.5 | 0.3 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 75.4 | 5.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 49.1 | 50.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 411 | 47 | 2 | `tests/test_black.py` |
| cleanup | 318 | 55 | 2 | `tests/test_black.py` |
| guards | 1139 | 98 | 6 | `tests/test_black.py` |
| danger | 712 | 87 | 5 | `tests/test_black.py` |
| concurrency | 842 | 57 | 3 | `tests/data/cases/remove_await_parens.py` |
| connectivity | 1932 | 166 | 14 | `tests/test_black.py` |
| io | 307 | 34 | 1 | `tests/test_black.py` |
| crypto | 2 | 2 | 0 | `src/black/cache.py` |
| ipc | 14 | 10 | 0 | `scripts/diff_shades_gha_helper.py` |
| time | 20 | 6 | 0 | `tests/data/cases/preview_long_dict_values.py` |
| serialization | 19 | 8 | 0 | `tests/data/cases/multiline_strings.py` |
| regex | 77 | 24 | 0 | `tests/test_black.py` |
| events | 25 | 8 | 0 | `scripts/release.py` |
| tests | 852 | 32 | 0 | `tests/test_black.py` |
| docs | 655 | 85 | 4 | `tests/data/cases/docstring.py` |
| debt | 1081 | 122 | 8 | `tests/data/cases/docstring.py` |
| mutation | 9816 | 194 | 67 | `tests/test_black.py` |
| dead_code | 337 | 48 | 1 | `tests/test_black.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 8 | 3 | 0 | `tests/data/cases/expression.py` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/test_black.py` (Hits: 120)
- `tests/data/cases/remove_with_brackets.py` (Hits: 30)
- `src/black/__init__.py` (Hits: 20)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **mode.py** (`src/black/mode.py`) — 19 inbound connections
2. **__init__.py** (`src/black/__init__.py`) — 14 inbound connections
3. **nodes.py** (`src/black/nodes.py`) — 11 inbound connections
4. **output.py** (`src/black/output.py`) — 10 inbound connections
5. **report.py** (`src/black/report.py`) — 6 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`src/black/__init__.py`) — 38 outbound dependencies
2. **test_black.py** (`tests/test_black.py`) — 36 outbound dependencies
3. **files.py** (`src/black/files.py`) — 21 outbound dependencies
4. **import_spacing.py** (`tests/data/cases/import_spacing.py`) — 21 outbound dependencies
5. **concurrency.py** (`src/black/concurrency.py`) — 20 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `main` **(Many-Argument Workhorses)** (@ `src/black/__init__.py`) -> Impact: **272.8** | LOC: 223
- `whitespace` **(Many-Argument Workhorses)** (@ `src/black/nodes.py`) -> Impact: **238.4** | LOC: 249
  * *Intent:* """Return whitespace prefix if needed for the given `leaf`. `complex_subscript` signals whether the given leaf is part of a subscription which has non...
- `get_features_used` **(Many-Argument Workhorses)** (@ `src/black/__init__.py`) -> Impact: **127.9** | LOC: 168
- `normalize_invisible_parens` **(Many-Argument Workhorses)** (@ `src/black/linegen.py`) -> Impact: **127.9** | LOC: 143
- `_maybe_empty_lines_for_class_or_def` **(Many-Argument Workhorses)** (@ `src/black/lines.py`) -> Impact: **91.2** | LOC: 79
- `maybe_make_parens_invisible_in_atom` **(Many-Argument Workhorses)** (@ `src/black/linegen.py`) -> Impact: **90.2** | LOC: 111
- `get_sources` **(Many-Argument Workhorses)** (@ `src/black/__init__.py`) -> Impact: **81.1** | LOC: 96
- `_maybe_empty_lines` **(Many-Argument Workhorses)** (@ `src/black/lines.py`) -> Impact: **80.8** | LOC: 92
- `_generate_ignored_nodes_from_fmt_skip` **(Many-Argument Workhorses)** (@ `src/black/comments.py`) -> Impact: **80.3** | LOC: 126
- `is_split_before_delimiter` **(Compute Cores)** (@ `src/black/brackets.py`) -> Impact: **77.4** | LOC: 94
  * *Intent:* """Return the priority of the `leaf` delimiter, given a line break before it. The delimiter priorities returned here are from those delimiters that wo...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/black` | 24 | 11051.76 | 33.02% | 3.92% |
| `tests` | 15 | 3315.04 | 13.05% | 0.0% |
| `scripts` | 10 | 640.12 | 38.89% | 19.84% |
| `src/blackd` | 4 | 468.66 | 69.18% | 0.0% |
| `.github/workflows` | 13 | 175.1 | 5.71% | 3.99% |
| `action` | 1 | 116.88 | 64.4% | 10.02% |
| `__monolith__` | 8 | 81.6 | 1.51% | 1.7% |
| `src/black/resources` | 2 | 28.62 | 0.0% | 0.0% |
| `profiling` | 1 | 19.04 | 0.0% | 0.0% |
| `.github` | 3 | 17.62 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `scripts/release_tests.py` -> **100.0%** Exposure
- `scripts/fuzz.py` -> **62.2459%** Exposure
- `.github/workflows/diff_shades.yml` -> **51.932%** Exposure
- `src/black/schema.py` -> **37.7541%** Exposure
- `scripts/diff_shades_gha_helper.py` -> **20.9092%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `scripts/check_pre_commit_rev_in_example.py` -> **100.0%** Exposure
- `scripts/check_version_in_basics_example.py` -> **100.0%** Exposure
- `scripts/diff_shades_gha_helper.py` -> **100.0%** Exposure
- `scripts/generate_schema.py` -> **100.0%** Exposure
- `scripts/make_width_table.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/test_black.py` -> **155** Orphaned Functions | **12** Duplicates
- `tests/data/cases/docstring.py` -> **0** Orphaned Functions | **68** Duplicates
- `tests/data/cases/dummy_implementations.py` -> **0** Orphaned Functions | **58** Duplicates
- `tests/data/cases/stub.py` -> **0** Orphaned Functions | **44** Duplicates
- `tests/test_ipynb.py` -> **40** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `554` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/black/trans.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.912)
- **Top Global Matches:** file_cluster_6: 5.912, file_cluster_4: 9.989, file_cluster_8: 15.633
- **Magnitude:** 2070.96 | **LOC:** 2561 | **CtrlFlow:** 29.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **15**; blast radius 4.939; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (45.1%)
- **Documentation Coverage:** 47.4747% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_transform` **(Many-Argument Workhorses)** (Impact: 73.5)
  * `do_match` **(Compute Cores)** (Impact: 55.5)
  * `_merge_one_string_group` **(Many-Argument Workhorses)** (Impact: 52.4)
  * `do_transform` **(Many-Argument Workhorses)** (Impact: 52.1)
  * `_get_max_string_length` **(Many-Argument Workhorses)** (Impact: 49.4)
    * *Intent:* """ Calculates the max string length used when attempting to determine whether or not the target str...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 325 instances
* *State Mutation (weighted view):* 1062
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 260`, Structural Keywords (return/def/void/export) `structural_boundaries: 330`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 412`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 53`, Immutability (const/readonly/final) `immutability_locks: 15`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.939
  * `Betweenness (structural):` 0.000438 | `Closeness (structural):` 0.019343
  * `Imports (Out-Degree: 8):` abc, black.comments, black.lines, black.mode, black.nodes, black.rusty, black.strings, blib2to3.pgen2...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/black/linegen.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.498)
- **Top Global Matches:** file_cluster_6: 6.498, file_cluster_4: 11.282, file_cluster_8: 14.917
- **Magnitude:** 1861.84 | **LOC:** 2049 | **CtrlFlow:** 33.1% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 3.417; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.9%), Complexity Load (formerly Cognitive Load) (54.4%)
- **Documentation Coverage:** 57.3913% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `normalize_invisible_parens` **(Many-Argument Workhorses)** (Impact: 127.9)
  * `maybe_make_parens_invisible_in_atom` **(Many-Argument Workhorses)** (Impact: 90.2)
  * `transform_line` **(Many-Argument Workhorses)** (Impact: 66.4)
  * `_prefer_split_rhs_oop_over_rhs` **(Many-Argument Workhorses)** (Impact: 55.6)
  * `_first_right_hand_split` **(Many-Argument Workhorses)** (Impact: 55.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 190 instances
* *State Mutation (weighted view):* 633
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 285`, Structural Keywords (return/def/void/export) `structural_boundaries: 348`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 253`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 52`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 44`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.417
  * `Betweenness (structural):` 0.000719 | `Closeness (structural):` 0.023881
  * `Imports (Out-Degree: 8):` black.brackets, black.comments, black.lines, black.mode, black.nodes, black.numerics, black.strings, black.trans...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/test_black.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.485)
- **Top Global Matches:** file_cluster_12: 7.485, file_cluster_15: 9.627, file_cluster_5: 10.239
- **Magnitude:** 1690.1 | **LOC:** 3302 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 42.9%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **36**; blast radius 2.474; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (63.1%), Guard Balance (formerly Safety Score) (54.8%), Complexity Load (formerly Cognitive Load) (33.0%), Concurrency Surface (formerly Concurrency) (25.9%)
- **Documentation Coverage:** 92.8375% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assert_collected_sources` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `test_cache_key` **(Defensive Guards)** (Impact: 15.6)
    * *Intent:* # Test that all members of the mode enum affect the cache key. for field in fields(Mode): values: li...
  * `tracefunc` **(Many-Argument Workhorses)** (Impact: 9.1)
  * `test_multi_file_force_pyi` **(Defensive Guards)** (Impact: 8.1)
  * `test_multi_file_force_py36` **(Defensive Guards)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 109 instances
* *Async & Concurrency (weighted view):* 33
* *State Mutation (weighted view):* 868
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 551`, Calls & Signatures With Arguments `args: 209`, Function Declarations `func_start: 183`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 650`, TODO / Stub Markers `planned_debt: 8`, Duplicated Logic `duplicate_logic: 12`, Unreferenced Definitions `unreferenced_by_name: 155`
* *Architecture:* File & Network I/O `io: 120`, Public / Exported Surface `api: 187`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 134`, Documentation Blocks `doc: 22`, Test Assertions `test: 503`, Resource Cleanup (close/free/dispose) `cleanup: 113`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.474
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` asyncio, black, black.cache, black.debug, black.files, black.mode, black.output, black.parsing...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/black/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.479)
- **Top Global Matches:** file_cluster_6: 6.479, file_cluster_4: 9.537, file_cluster_8: 16.576
- **Magnitude:** 1394.58 | **LOC:** 1704 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **38**; blast radius 16.647; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.2%), Connectivity (formerly Api Exposure) (60.1%)
- **Documentation Coverage:** 79.0323% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Many-Argument Workhorses)** (Impact: 272.8)
  * `get_features_used` **(Many-Argument Workhorses)** (Impact: 127.9)
  * `get_sources` **(Many-Argument Workhorses)** (Impact: 81.1)
  * `reformat_one` **(Many-Argument Workhorses)** (Impact: 62.3)
    * *Intent:* # diff-shades depends on being to monkeypatch this function to operate. I know it's # not ideal, but...
  * `read_pyproject_toml` **(Many-Argument Workhorses)** (Impact: 33.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 143 instances
* *State Mutation (weighted view):* 449
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 219`, Structural Keywords (return/def/void/export) `structural_boundaries: 262`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 163`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 20`, Public / Exported Surface `api: 29`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 23`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.647
  * `Betweenness (structural):` 0.002515 | `Closeness (structural):` 0.041978
  * `Imports (Out-Degree: 15):` _black_version, black.cache, black.comments, black.concurrency, black.const, black.files, black.handle_ipynb_magics, black.linegen...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `src/black/lines.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.44)
- **Top Global Matches:** file_cluster_4: 6.44, file_cluster_6: 10.004, file_cluster_9: 12.407
- **Magnitude:** 1133.9 | **LOC:** 1122 | **CtrlFlow:** 41.2% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 4.304; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.8%), Connectivity (formerly Api Exposure) (59.8%)
- **Documentation Coverage:** 28.3951% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_maybe_empty_lines_for_class_or_def` **(Many-Argument Workhorses)** (Impact: 91.2)
  * `_maybe_empty_lines` **(Many-Argument Workhorses)** (Impact: 80.8)
  * `can_omit_invisible_parens` **(Many-Argument Workhorses)** (Impact: 74.2)
  * `is_line_short_enough` **(Many-Argument Workhorses)** (Impact: 66.3)
    * *Intent:* """For non-multiline strings, return True if `line` is no longer than `line_length`. For multiline s...
  * `append` **(Many-Argument Workhorses)** (Impact: 35.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 128 instances
* *State Mutation (weighted view):* 404
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 190`, Structural Keywords (return/def/void/export) `structural_boundaries: 240`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 148`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 40`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.304
  * `Betweenness (structural):` 0.000165 | `Closeness (structural):` 0.029934
  * `Imports (Out-Degree: 4):` black.brackets, black.mode, black.nodes, black.strings, blib2to3.pgen2, blib2to3.pytree, collections.abc, dataclasses...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/black/nodes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.826)
- **Top Global Matches:** file_cluster_15: 7.826, file_cluster_4: 9.164, file_cluster_16: 9.497
- **Magnitude:** 912.44 | **LOC:** 1112 | **CtrlFlow:** 40.3% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **9**; blast radius 20.999; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Connectivity (formerly Api Exposure) (84.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.2%)
- **Documentation Coverage:** 22.6087% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `whitespace` **(Many-Argument Workhorses)** (Impact: 238.4)
    * *Intent:* """Return whitespace prefix if needed for the given `leaf`. `complex_subscript` signals whether the ...
  * `is_one_sequence_between` **(Many-Argument Workhorses)** (Impact: 26.3)
  * `is_simple_decorator_trailer` **(Compute Cores)** (Impact: 22.0)
    * *Intent:* """Return True iff `node` is a trailer valid in a simple decorator"""
  * `is_docstring` **(Compute Cores)** (Impact: 17.1)
  * `is_import` **(Compute Cores)** (Impact: 14.9)
    * *Intent:* """Return True if the given leaf starts an import statement."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 58 instances
* *State Mutation (weighted view):* 193
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 180`, Structural Keywords (return/def/void/export) `structural_boundaries: 408`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 77`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 58`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 47`, Immutability (const/readonly/final) `immutability_locks: 24`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.999
  * `Betweenness (structural):` 0.000603 | `Closeness (structural):` 0.049457
  * `Imports (Out-Degree: 3):` black.cache, black.mode, black.strings, blib2to3, blib2to3.pgen2, blib2to3.pytree, collections.abc, mypy_extensions...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `src/black/comments.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.036)
- **Top Global Matches:** file_cluster_6: 6.036, file_cluster_4: 9.45, file_cluster_8: 16.348
- **Magnitude:** 821.76 | **LOC:** 828 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 4.304; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.6%), Complexity Load (formerly Cognitive Load) (48.3%)
- **Documentation Coverage:** 53.125% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_generate_ignored_nodes_from_fmt_skip` **(Many-Argument Workhorses)** (Impact: 80.3)
  * `_handle_regular_fmt_block` **(Many-Argument Workhorses)** (Impact: 76.3)
  * `_handle_comment_only_fmt_block` **(Many-Argument Workhorses)** (Impact: 37.9)
  * `generate_ignored_nodes` **(Many-Argument Workhorses)** (Impact: 36.4)
  * `convert_one_fmt_off_pair` **(Many-Argument Workhorses)** (Impact: 24.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 119 instances
* *State Mutation (weighted view):* 370
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 132`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 20`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.029934
  * `Imports (Out-Degree: 2):` black.mode, black.nodes, blib2to3.pgen2, blib2to3.pytree, collections.abc, dataclasses, functools, re...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tests/test_blackd.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.402)
- **Top Global Matches:** file_cluster_15: 7.402, file_cluster_13: 8.028, file_cluster_11: 8.556
- **Magnitude:** 818.9 | **LOC:** 450 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 2.474; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (48.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (14.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_blackd_format_code_limits_executor_queue` **(Type Conversions)** (Impact: 6.9)
  * `test_preserves_line_endings` **(Parameter Forwarders)** (Impact: 3.2)
  * `test_blackd_main` **(Parameter Forwarders)** (Impact: 3.1)
  * `test_normalizes_line_endings` **(Parameter Forwarders)** (Impact: 3.1)
  * `test_blackd_python_variant` **(Parameter Forwarders)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 90 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 573
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 87`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 33`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 50`, Async & Concurrency `concurrency: 123`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 102`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.474
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` aiohttp, aiohttp.test_utils, asyncio, black, blackd, blackd.client, click.testing, concurrent.futures...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/black/ranges.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.06)
- **Top Global Matches:** file_cluster_4: 8.06, file_cluster_12: 10.62, file_cluster_5: 10.945
- **Magnitude:** 423.66 | **LOC:** 535 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 6.025; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.4%), Complexity Load (formerly Cognitive Load) (44.0%)
- **Documentation Coverage:** 70.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_convert_unchanged_line_by_line` **(Stateful Encapsulated Methods)** (Impact: 37.2)
    * *Intent:* """Converts unchanged to STANDALONE_COMMENT line by line."""
  * `adjusted_lines` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `_get_line_range` **(Stateful Encapsulated Methods)** (Impact: 18.2)
    * *Intent:* """Returns the line range of this node or list of nodes."""
  * `_calculate_lines_mappings` **(Many-Argument Workhorses)** (Impact: 16.0)
  * `_convert_nodes_to_standalone_comment` **(Stateful Encapsulated Methods)** (Impact: 15.3)
    * *Intent:* """Convert nodes to STANDALONE_COMMENT by modifying the tree inline."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 72 instances
* *State Mutation (weighted view):* 222
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 78`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.025
  * `Betweenness (structural):` 7.1e-05 | `Closeness (structural):` 0.026959
  * `Imports (Out-Degree: 1):` black.nodes, blib2to3.pgen2.token, collections.abc, dataclasses, difflib
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/black/strings.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.797)
- **Top Global Matches:** file_cluster_6: 6.797, file_cluster_4: 7.817, file_cluster_12: 15.048
- **Magnitude:** 414.06 | **LOC:** 392 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **6**; blast radius 10.413; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (57.5%)
- **Documentation Coverage:** 24.1379% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `normalize_fstring_quotes` **(Many-Argument Workhorses)** (Impact: 37.2)
  * `normalize_string_quotes` **(Compute Cores)** (Impact: 27.6)
    * *Intent:* """Prefer double quotes but only if it doesn't cause more escaping. Adds or removes backslashes as a...
  * `fix_multiline_docstring` **(Defensive Guards)** (Impact: 14.9)
    * *Intent:* # https://www.python.org/dev/peps/pep-0257/#handling-docstring-indentation assert docstring, "INTERN...
  * `normalize_unicode_escape_sequences` **(Compute Cores)** (Impact: 11.3)
    * *Intent:* """Replace hex codes in Unicode escape sequences with lowercase representation."""
  * `char_width` **(Compute Cores)** (Impact: 11.1)
    * *Intent:* """Return the width of a single character as it would be displayed in a terminal or editor (which re...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 78 instances
* *State Mutation (weighted view):* 242
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 86`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.413
  * `Betweenness (structural):` 0.00025 | `Closeness (structural):` 0.035459
  * `Imports (Out-Degree: 1):` black._width_table, blib2to3.pytree, functools, re, sys, typing
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/black/files.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.673)
- **Top Global Matches:** file_cluster_5: 8.673, file_cluster_12: 9.668, file_cluster_4: 10.274
- **Magnitude:** 325.22 | **LOC:** 427 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **21**; blast radius 3.608; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.3%), Connectivity (formerly Api Exposure) (44.9%)
- **Documentation Coverage:** 67.7419% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gen_python_files` **(Many-Argument Workhorses)** (Impact: 64.0)
  * `find_project_root` **(Compute Cores)** (Impact: 26.7)
  * `strip_specifier_set` **(Type Conversions)** (Impact: 12.5)
    * *Intent:* """Strip minor versions for some specifiers in the specifier set. For background on version specifie...
  * `_path_is_ignored` **(Stateful Encapsulated Methods)** (Impact: 8.9)
  * `parse_pyproject_toml` **(Generic / Templated Code)** (Impact: 7.8)
    * *Intent:* """Parse a pyproject toml file, pulling out relevant parts for Black. If parsing fails, will raise a...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 130
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 44`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 14`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.608
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.024651
  * `Imports (Out-Degree: 4):` black.handle_ipynb_magics, black.mode, black.output, black.report, collections.abc, colorama, colorama.initialise, functools...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/black/handle_ipynb_magics.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.8)
- **Top Global Matches:** file_cluster_12: 6.8, file_cluster_5: 7.22, file_cluster_0: 8.789
- **Magnitude:** 313.34 | **LOC:** 516 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **15**; blast radius 4.708; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.2%), Connectivity (formerly Api Exposure) (52.9%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_Expr` **(Many-Argument Workhorses)** (Impact: 21.1)
    * *Intent:* """Look for magics in body of cell. For examples, !ls !!ls ?ls ??ls
  * `visit_Assign` **(Compute Cores)** (Impact: 13.7)
    * *Intent:* """Look for system assign magics. For example, black_version = !black --version env = %env var would...
  * `validate_cell` **(Compute Cores)** (Impact: 10.0)
  * `remove_trailing_semicolon` **(Compute Cores)** (Impact: 10.0)
    * *Intent:* """Remove trailing semicolon from Jupyter notebook cell. For example, fig, ax = plt.subplots() ax.pl...
  * `put_trailing_semicolon_back` **(Compute Cores)** (Impact: 9.8)
    * *Intent:* """Put trailing semicolon back if cell originally had it. Mirrors the logic in `quiet` from `IPython...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 146
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 60`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 14`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.708
  * `Betweenness (structural):` 0.000159 | `Closeness (structural):` 0.026959
  * `Imports (Out-Degree: 4):` IPython.core.inputtransformer2, ast, black.mode, black.output, black.report, collections, collections.abc, dataclasses...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/black/brackets.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.175)
- **Top Global Matches:** file_cluster_4: 6.175, file_cluster_15: 10.214, file_cluster_12: 11.04
- **Magnitude:** 299.62 | **LOC:** 384 | **CtrlFlow:** 34.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 3.751; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.5%), Connectivity (formerly Api Exposure) (58.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `is_split_before_delimiter` **(Compute Cores)** (Impact: 77.4)
    * *Intent:* """Return the priority of the `leaf` delimiter, given a line break before it. The delimiter prioriti...
  * `mark` **(Many-Argument Workhorses)** (Impact: 27.2)
    * *Intent:* """Mark `leaf` with bracket-related metadata. Keep track of delimiters. All leaves receive an int `b...
  * `get_leaves_inside_matching_brackets` **(Defensive Guards)** (Impact: 15.5)
    * *Intent:* """Return leaves that are inside matching brackets. The input `leaves` can have non-matching bracket...
  * `max_delimiter_priority_in_atom` **(Defensive Guards)** (Impact: 12.6)
    * *Intent:* """Return maximum delimiter priority inside `node`. This is specific to atoms with contents containe...
  * `maybe_decrement_after_for_loop_variable` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* """See `maybe_increment_for_loop_variable` above for explanation."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 107`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 37`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.751
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.02171
  * `Imports (Out-Degree: 1):` black.nodes, blib2to3.pgen2, blib2to3.pytree, collections.abc, dataclasses, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/black/concurrency.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.338)
- **Top Global Matches:** file_cluster_6: 9.338, file_cluster_8: 13.747, file_cluster_4: 15.129
- **Magnitude:** 292.64 | **LOC:** 222 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **20**; blast radius 4.791; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.8%)
- **Documentation Coverage:** 45.4545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `schedule_formatting` **(Many-Argument Workhorses)** (Impact: 73.0)
  * `reformat_many` **(Many-Argument Workhorses)** (Impact: 28.5)
    * *Intent:* # diff-shades depends on being to monkeypatch this function to operate. I know it's # not ideal, but...
  * `shutdown` **(Defensive Guards)** (Impact: 8.0)
    * *Intent:* """Cancel all pending tasks on `loop`, wait for them, and close the loop."""
  * `maybe_use_uvloop` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* """If our environment has uvloop or winloop installed we use it otherwise a normal asyncio eventloop...
  * `cancel` **(Generic / Templated Code)** (Impact: 3.1)
    * *Intent:* """asyncio signal handler that cancels all `tasks` and reports to stderr."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 25 instances
* *Async & Concurrency (weighted view):* 92
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 26`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 22`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 6`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.791
  * `Betweenness (structural):` 3.4e-05 | `Closeness (structural):` 0.024876
  * `Imports (Out-Degree: 5):` __future__, asyncio, black, black.cache, black.mode, black.output, black.report, collections.abc...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/blackd/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.603)
- **Top Global Matches:** file_cluster_12: 7.603, file_cluster_15: 8.407, file_cluster_11: 8.592
- **Magnitude:** 261.86 | **LOC:** 335 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **14**; blast radius 4.997; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.4%), Guard Balance (formerly Safety Score) (64.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_python_variant_header` **(Defensive Guards)** (Impact: 22.8)
  * `handle` **(Many-Argument Workhorses)** (Impact: 13.0)
  * `parse_mode` **(Defensive Guards)** (Impact: 9.5)
  * `format_code` **(Many-Argument Workhorses)** (Impact: 7.0)
  * `main` **(Many-Argument Workhorses)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 29 instances
* *Async & Concurrency (weighted view):* 64
* *State Mutation (weighted view):* 119
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 61`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.997
  * `Betweenness (structural):` 0.000244 | `Closeness (structural):` 0.00597
  * `Imports (Out-Degree: 5):` .middlewares, _black_version, aiohttp, asyncio, black, black.concurrency, click, concurrent.futures...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tests/util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.36)
- **Top Global Matches:** file_cluster_5: 6.36, file_cluster_12: 6.975, file_cluster_7: 9.603
- **Magnitude:** 230.78 | **LOC:** 357 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **18**; blast radius 5.363; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (67.3%), Connectivity (formerly Api Exposure) (56.8%), Complexity Load (formerly Cognitive Load) (32.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.1%)
- **Documentation Coverage:** 87.0968% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assert_format` **(Many-Argument Workhorses)** (Impact: 26.0)
  * `_assert_format_equal` **(Stateful Encapsulated Methods)** (Impact: 17.3)
  * `_assert_format_inner` **(Stateful Encapsulated Methods)** (Impact: 17.0)
  * `read_data_from_file` **(Generic / Templated Code)** (Impact: 12.7)
  * `parse_mode` **(Type Conversions)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 46`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 17`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 6`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.363
  * `Betweenness (structural):` 0.000192 | `Closeness (structural):` 0.014925
  * `Imports (Out-Degree: 9):` .conftest, argparse, black, black.const, black.debug, black.mode, black.output, black.ranges...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `scripts/diff_shades_gha_helper.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.529)
- **Top Global Matches:** file_cluster_12: 7.529, file_cluster_5: 9.178, file_cluster_7: 9.404
- **Magnitude:** 221.62 | **LOC:** 232 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 2.474; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.5%), Complexity Load (formerly Cognitive Load) (60.5%), Debt Markers (formerly Tech Debt) (20.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `comment_body` **(Many-Argument Workhorses)** (Impact: 17.1)
  * `http_get` **(Many-Argument Workhorses)** (Impact: 15.1)
  * `set_output` **(Compute Cores)** (Impact: 11.2)
  * `config` **(I/O & Config Routines)** (Impact: 7.1)
  * `comment_details` **(Many-Argument Workhorses)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 145
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 57`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 9`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.474
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` base64, click, diff_shades, json, os, os.path, packaging.version, pathlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_ipynb.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.041)
- **Top Global Matches:** file_cluster_13: 7.041, file_cluster_10: 7.751, file_cluster_11: 8.019
- **Magnitude:** 186.42 | **LOC:** 566 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 2.474; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (43.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (14.5%), Connectivity (formerly Api Exposure) (11.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_cache_isnt_written_if_no_jupyter_deps_single` **(Defensive Guards)** (Impact: 2.7)
  * `test_cache_isnt_written_if_no_jupyter_deps_dir` **(Defensive Guards)** (Impact: 2.7)
  * `test_cell_magic_with_custom_python_magic` **(Annotated & Test Methods)** (Impact: 2.5)
  * `test_entire_notebook_empty_metadata` **(I/O & Config Routines)** (Impact: 2.5)
  * `test_entire_notebook_trailing_newline` **(I/O & Config Routines)** (Impact: 2.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 107`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 40`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 74`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 40`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Test Assertions `test: 93`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.474
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` IPython, black, black.handle_ipynb_magics, click.testing, contextlib, dataclasses, pathlib, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/black/parsing.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.787)
- **Top Global Matches:** file_cluster_4: 8.787, file_cluster_6: 10.271, file_cluster_12: 13.587
- **Magnitude:** 180.86 | **LOC:** 245 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **12**; blast radius 6.563; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (59.2%), Complexity Load (formerly Cognitive Load) (52.7%), Connectivity (formerly Api Exposure) (24.6%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_stringify_ast` **(Defensive Guards)** (Impact: 43.4)
  * `lib2to3_parse` **(Defensive Guards)** (Impact: 14.5)
  * `get_grammars` **(Compute Cores)** (Impact: 11.3)
  * `parse_ast` **(Defensive Guards)** (Impact: 8.1)
    * *Intent:* # TODO: support Python 4+ ;) versions = [(3, minor) for minor in range(3, sys.version_info[1] + 1)] ...
  * `_unwrap_tuples` **(Encapsulated Accessors)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 32`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.563
  * `Betweenness (structural):` 2.4e-05 | `Closeness (structural):` 0.030224
  * `Imports (Out-Degree: 2):` ast, black.mode, black.nodes, blib2to3, blib2to3.pgen2, blib2to3.pgen2.grammar, blib2to3.pgen2.parse, blib2to3.pgen2.tokenize...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/black/output.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.004)
- **Top Global Matches:** file_cluster_7: 8.004, file_cluster_12: 8.361, file_cluster_5: 8.502
- **Magnitude:** 126.44 | **LOC:** 123 | **CtrlFlow:** 25.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **7**; blast radius 17.405; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (36.8%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `color_diff` **(Compute Cores)** (Impact: 10.6)
    * *Intent:* """Inject the ANSI color codes to the diff."""
  * `diff` **(Many-Argument Workhorses)** (Impact: 9.9)
    * *Intent:* """Return a unified diff string between strings `a` and `b`."""
  * `dump_to_file` **(Compute Cores)** (Impact: 9.2)
    * *Intent:* """Dump `output` to a temporary file. Return path to the file."""
  * `ipynb_diff` **(Many-Argument Workhorses)** (Impact: 7.5)
    * *Intent:* """Return a unified diff string between each cell in notebooks `a` and `b`."""
  * `_out` **(Stateful Encapsulated Methods)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 22`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 6`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 17.405
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.047026
  * `Imports (Out-Degree: 0):` click, difflib, json, mypy_extensions, re, tempfile, typing
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `action/main.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.402)
- **Top Global Matches:** file_cluster_9: 8.402, file_cluster_12: 9.614, file_cluster_15: 11.42
- **Magnitude:** 116.88 | **LOC:** 202 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 2.474; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.0%), Guard Balance (formerly Safety Score) (75.8%), Complexity Load (formerly Cognitive Load) (64.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (13.1%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_version_specifier_from_pyproject` **(I/O & Config Routines)** (Impact: 10.4)
  * `find_black_version_in_array` **(Defensive Guards)** (Impact: 8.2)
  * `determine_version_specifier` **(I/O & Config Routines)** (Impact: 8.0)
    * *Intent:* """Determine the version of Black to install. The version can be specified either via the `with.vers...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Cascading Flux:* 26 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 84
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 32`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 3`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.474
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` os, pathlib, re, shlex, shutil, subprocess, sys, tomllib
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/black/report.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.297)
- **Top Global Matches:** file_cluster_12: 7.297, file_cluster_15: 7.814, file_cluster_9: 8.42
- **Magnitude:** 116.58 | **LOC:** 108 | **CtrlFlow:** 31.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **5**; blast radius 6.714; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (79.2%), Connectivity (formerly Api Exposure) (65.1%), Complexity Load (formerly Cognitive Load) (39.1%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `done` **(Compute Cores)** (Impact: 20.8)
    * *Intent:* """Increment the counter for successful reformatting. Write out a message."""
  * `__str__` **(Compute Cores)** (Impact: 15.5)
    * *Intent:* """Render a color report of the current state. Use `click.unstyle` to remove colors. """
  * `return_code` **(Compute Cores)** (Impact: 6.5)
    * *Intent:* """Return the exit code that the app should use. This considers the current state of changed files a...
  * `path_ignored` **(Parameter Forwarders)** (Impact: 4.2)
  * `failed` **(Parameter Forwarders)** (Impact: 2.2)
    * *Intent:* """Increment the counter for failed reformatting. Write out a message."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 22`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.714
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.031199
  * `Imports (Out-Degree: 1):` black.output, click, dataclasses, enum, pathlib
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/blackd/client.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.459)
- **Top Global Matches:** file_cluster_9: 6.459, file_cluster_15: 12.577, file_cluster_16: 12.678
- **Magnitude:** 114.24 | **LOC:** 93 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 2.894; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.1%), Guard Balance (formerly Safety Score) (73.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 37.5)
  * `format_code` **(Compute Cores)** (Impact: 11.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 21
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 14`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.894
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.002985
  * `Imports (Out-Degree: 2):` aiohttp, aiohttp.typedefs, black
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/optional.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.987)
- **Top Global Matches:** file_cluster_5: 7.987, file_cluster_12: 8.729, file_cluster_7: 9.887
- **Magnitude:** 110.98 | **LOC:** 134 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 2.474; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (79.5%), Complexity Load (formerly Cognitive Load) (28.9%), Connectivity (formerly Api Exposure) (7.3%)
- **Documentation Coverage:** 72.7273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pytest_configure` **(Defensive Guards)** (Impact: 22.4)
    * *Intent:* """Optional tests are markers. Use the syntax in https://docs.pytest.org/en/stable/mark.html#registe...
  * `pytest_collection_modifyitems` **(Compute Cores)** (Impact: 9.4)
  * `no` **(Annotated & Test Methods)** (Impact: 3.0)
  * `pytest_addoption` **(Parameter Forwarders)** (Impact: 1.9)
  * `skip_mark` **(Annotated & Test Methods)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 26`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.474
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` _pytest.config, _pytest.config.argparsing, _pytest.mark.structures, _pytest.nodes, functools, itertools, logging, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scripts/release.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.296)
- **Top Global Matches:** file_cluster_15: 7.296, file_cluster_11: 8.018, file_cluster_0: 8.686
- **Magnitude:** 109.26 | **LOC:** 249 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 2.474; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (67.3%), Connectivity (formerly Api Exposure) (52.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (42.1%)
- **Documentation Coverage:** 48.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_next_version` **(Type Conversions)** (Impact: 7.7)
    * *Intent:* """Workout the year and month + version number we need to move to"""
  * `get_git_tags` **(Generic / Templated Code)** (Impact: 7.6)
    * *Intent:* # TODO: Do better with alpha + beta releases # Maybe we vendor packaging library """Pull out all tag...
  * `add_template_to_changes` **(Compute Cores)** (Impact: 3.9)
    * *Intent:* """Add the template to CHANGES.md if it does not exist"""
  * `update_version_in_docs` **(Compute Cores)** (Impact: 3.7)
  * `_handle_debug` **(Encapsulated Accessors)** (Impact: 3.2)
    * *Intent:* """Turn on debugging if asked otherwise INFO default"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 29`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 14`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.474
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, argparse, datetime, logging, pathlib, re, subprocess, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/data/cases/preview_long_dict_values.py` (PYTHON) | Magnitude: 0.09 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 209), Variable Declarations (core_var_decl: 52), snake_case Names (design_snake_case: 52), State Mutation (state_mutation: 40)
- `tests/data/cases/expression.py` (PYTHON) | Magnitude: 0.09 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 177), Short-Circuit Boolean Operators (short_circuit: 128), Branches & Conditionals (branch: 104), Bitwise Operations (bitwise_ops: 76)
- `tests/data/cases/comments9.py` (PYTHON) | Magnitude: 0.12 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 86), Space Indentation (indent_spaces: 58), Public / Exported Surface (api: 46), Calls & Signatures With Arguments (args: 36)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `scripts/release_tests.py` (PYTHON) | Magnitude: 31.08 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Test Assertions (test: 18), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/data/cases/preview_hug_parens_with_braces_and_square_brackets.py` (PYTHON) | Magnitude: 0.04 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 177), Branches & Conditionals (branch: 22), Comprehensions & Collection Pipelines (comprehensions: 14), State Mutation (state_mutation: 10)
- `.github/workflows/zizmor.yml` (YAML) | Magnitude: 16.42 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Documentation Blocks (doc: 2), Imports & Includes (import: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `tests/test_concurrency_manager_shutdown.py` (PYTHON) | Magnitude: 51.72 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tests/data/cases/pep_701.py` (PYTHON) | Magnitude: 0.04 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 27), Short Names (design_short_vars: 27), State Mutation (state_mutation: 22)
- `tests/data/cases/pep_654.py` (PYTHON) | Magnitude: 0.02 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Defensive Checks (assert/try/guards) (safety: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Error Exits (raise/throw/abort) (panics_and_aborts: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/diff_shades.yml` -> Churn: **75.4%** | Cog Load: 9.2282% | Debt: 51.932%
- `src/black/__init__.py` -> Churn: **55.64%** | Cog Load: 52.3595% | Debt: 9.2994%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/black/comments.py` -> **cobalt** (100.0% isolated ownership) | Magnitude: 821.76
- `tests/test_blackd.py` -> **Jelle Zijlstra** (100.0% isolated ownership) | Magnitude: 818.9
- `src/black/strings.py` -> **Kadir Can Ozden** (100.0% isolated ownership) | Magnitude: 414.06
- `src/black/files.py` -> **cobalt** (100.0% isolated ownership) | Magnitude: 325.22
- `src/black/handle_ipynb_magics.py` -> **Jelle Zijlstra** (100.0% isolated ownership) | Magnitude: 313.34

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/black/__init__.py` -> **Severity: 0.251** (Bridge: 0.0025 * Flux: 99.9982%)
- `src/black/linegen.py` -> **Severity: 0.072** (Bridge: 0.0007 * Flux: 100.0%)
- `src/black/nodes.py` -> **Severity: 0.06** (Bridge: 0.0006 * Flux: 99.9363%)
- `src/black/trans.py` -> **Severity: 0.044** (Bridge: 0.0004 * Flux: 100.0%)
- `src/black/strings.py` -> **Severity: 0.025** (Bridge: 0.0003 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/black/mode.py` -> **Severity: 3.858** (Embedded: 0.065 * Error Risk: 59.327%)
- `src/black/output.py` -> **Severity: 3.849** (Embedded: 0.047 * Error Risk: 81.845%)
- `src/black/strings.py` -> **Severity: 3.033** (Embedded: 0.0355 * Error Risk: 85.5255%)
- `src/black/nodes.py` -> **Severity: 2.927** (Embedded: 0.0495 * Error Risk: 59.1858%)
- `src/black/__init__.py` -> **Severity: 2.736** (Embedded: 0.042 * Error Risk: 65.1881%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/black/mode.py` -> **Severity: 2185.92** (Blast Radius: 27.324 * Doc Risk: 80.0%)
- `src/black/__init__.py` -> **Severity: 1315.651** (Blast Radius: 16.647 * Doc Risk: 79.0323%)
- `src/black/output.py` -> **Severity: 696.2** (Blast Radius: 17.405 * Doc Risk: 40.0%)
- `src/black/parsing.py` -> **Severity: 562.543** (Blast Radius: 6.563 * Doc Risk: 85.7143%)
- `src/blackd/__init__.py` -> **Severity: 499.7** (Blast Radius: 4.997 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 4372 call pairs -- scoped 29.9%, unique 0.0%, ambiguous 4.0%, external 66.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 4372 | 29.9% | 0.0% | 4.0% | 66.1% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 178 source files by call graph, 0 headers by include count, 157 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/black/cache.py` | 17 | 42 | 64 |
| `src/black/nodes.py` | 12 | 77 | 87 |
| `src/black/strings.py` | 9 | 35 | 42 |
| `src/black/__init__.py` | 5 (+1 possible) | 73 | 111 |
| `src/black/mode.py` | 5 | 8 | 10 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| blib2to3 | 13 | 27 | 0 |
| click | 10 | 12 | 0 |
| pytest | 10 | 10 | 0 |
| mypy_extensions | 6 | 6 | 0 |
| aiohttp | 4 | 10 | 0 |
| com | 3 | 3 | 0 |
| packaging | 3 | 4 | 0 |
| pathspec | 3 | 5 | 0 |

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
