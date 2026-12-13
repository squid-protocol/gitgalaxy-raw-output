# ARCHITECTURAL_BRIEF: poetry-core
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
- **Scope:** 415 analyzed artifact(s), 35076 LOC.
- **Load-bearing artifact:** `poetry_core-2.3.2/src/poetry/core/packages/dependency.py` -- 22 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `poetry_core-2.3.2/src/poetry/core/masonry/builders/wheel.py` -- pulls in 29 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `poetry_core-2.3.2/src/poetry/core/_vendor/lark/load_grammar.py` at magnitude 1596.7 (structural weight, not risk).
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
| Total Artifacts | 596 |
| Analyzed Artifacts (Scanned) | 415 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 181 |
| Total LOC | 35076 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 69.6% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6494 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0427 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 12.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.2453 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 20 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 345 | 33807 | 83.1% |
| PLAINTEXT | 43 | 0 | 10.4% |
| JSON | 9 | 1116 | 2.2% |
| SHELL | 6 | 6 | 1.4% |
| C | 5 | 147 | 1.2% |
| MARKDOWN | 4 | 0 | 1.0% |
| XML | 3 | 0 | 0.7% |

## 4.1 SOURCE ENCODINGS
All 415 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 59%, Large Core Modules (2) 11%, Large Core Modules (3) 10%, Parameter Forwarders Files 6%, Declarative / Non-Code 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 368 | 88.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 47 | 11.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 181*

**Composition by Extension & Reason:**
- `.toml`: 92x Excluded (Unsupported Extension: '.toml')
- `.rst`: 42x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 17x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 9x Unsupported Format (.undeterminable)
- `.typed`: 7x Excluded (Unsupported Extension: '.typed')
- `.lark`: 6x Excluded (Unsupported Extension: '.lark')
- `.py`: 1x Excluded (Saturation: Line 33 exceeds 500 chars)
- `.apache`: 1x Excluded (Unsupported Extension: '.APACHE')
- `.bsd`: 1x Excluded (Unsupported Extension: '.BSD')
- `.json`: 1x Excluded (Massive Static Asset Blob: 3638 LOC)
- `.zip`: 1x Excluded (Explicitly Denied Extension: '.zip')
- `.whl`: 1x Excluded (Unsupported Extension: '.whl')
- `.gz`: 1x Excluded (Explicitly Denied Extension: '.gz')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 17.8 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.9 | 33.0 | 46.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 4.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 10.2 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 97.5 | 15.0 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.5 | 0.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 30.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 51.0 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 40.2 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 724 | 92 | 6 | `poetry_core-2.3.2/tests/version/test_markers.py` |
| cleanup | 265 | 61 | 1 | `poetry_core-2.3.2/tests/masonry/builders/test_wheel.py` |
| guards | 3213 | 144 | 21 | `poetry_core-2.3.2/tests/test_factory.py` |
| danger | 948 | 114 | 8 | `poetry_core-2.3.2/src/poetry/core/_vendor/tomli/_parser.py` |
| concurrency | 180 | 35 | 0 | `poetry_core-2.3.2/src/poetry/core/_vendor/packaging/tags.py` |
| connectivity | 2181 | 175 | 16 | `poetry_core-2.3.2/src/poetry/core/version/markers.py` |
| io | 251 | 46 | 1 | `poetry_core-2.3.2/tests/test_factory.py` |
| crypto | 4 | 4 | 0 | `poetry_core-2.3.2/src/poetry/core/_vendor/lark/load_grammar.py` |
| ipc | 41 | 7 | 0 | `poetry_core-2.3.2/src/poetry/core/masonry/builders/wheel.py` |
| time | 12 | 4 | 0 | `poetry_core-2.3.2/src/poetry/core/_vendor/tomli/_re.py` |
| serialization | 18 | 11 | 0 | `poetry_core-2.3.2/src/poetry/core/_vendor/lark/lark.py` |
| regex | 103 | 31 | 0 | `poetry_core-2.3.2/src/poetry/core/vcs/git.py` |
| events | 54 | 15 | 0 | `poetry_core-2.3.2/src/poetry/core/_vendor/lark/tools/nearley.py` |
| tests | 1088 | 52 | 4 | `poetry_core-2.3.2/tests/version/test_markers.py` |
| docs | 508 | 97 | 3 | `poetry_core-2.3.2/src/poetry/core/_vendor/packaging/metadata.py` |
| debt | 106 | 39 | 0 | `poetry_core-2.3.2/src/poetry/core/version/markers.py` |
| mutation | 11280 | 209 | 87 | `poetry_core-2.3.2/src/poetry/core/_vendor/lark/load_grammar.py` |
| dead_code | 622 | 63 | 3 | `poetry_core-2.3.2/tests/version/test_markers.py` |
| credential | 5 | 3 | 0 | `poetry_core-2.3.2/src/poetry/core/vcs/git.py` |
| threat | 8 | 1 | 0 | `poetry_core-2.3.2/tests/packages/test_package.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `poetry_core-2.3.2/tests/test_factory.py` (Hits: 37)
- `poetry_core-2.3.2/tests/masonry/builders/test_sdist.py` (Hits: 30)
- `poetry_core-2.3.2/src/poetry/core/masonry/builders/wheel.py` (Hits: 18)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **dependency.py** (`poetry_core-2.3.2/src/poetry/core/packages/dependency.py`) — 22 inbound connections
2. **utils.py** (`poetry_core-2.3.2/src/poetry/core/_vendor/packaging/utils.py`) — 21 inbound connections
3. **__init__.py** (`poetry_core-2.3.2/src/poetry/core/constraints/version/__init__.py`) — 21 inbound connections
4. **exceptions.py** (`poetry_core-2.3.2/src/poetry/core/_vendor/lark/exceptions.py`) — 19 inbound connections
5. **lexer.py** (`poetry_core-2.3.2/src/poetry/core/_vendor/lark/lexer.py`) — 19 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **wheel.py** (`poetry_core-2.3.2/src/poetry/core/masonry/builders/wheel.py`) — 29 outbound dependencies
2. **factory.py** (`poetry_core-2.3.2/src/poetry/core/factory.py`) — 25 outbound dependencies
3. **lark.py** (`poetry_core-2.3.2/src/poetry/core/_vendor/lark/lark.py`) — 23 outbound dependencies
4. **dependency.py** (`poetry_core-2.3.2/src/poetry/core/packages/dependency.py`) — 22 outbound dependencies
5. **package.py** (`poetry_core-2.3.2/src/poetry/core/packages/package.py`) — 22 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Many-Argument Workhorses)** (@ `poetry_core-2.3.2/src/poetry/core/_vendor/lark/lark.py`) -> Impact: **125.6** | LOC: 192
- `_configure_package_metadata` **(Many-Argument Workhorses)** (@ `poetry_core-2.3.2/src/poetry/core/factory.py`) -> Impact: **115.3** | LOC: 151
- `compile` **(Many-Argument Workhorses)** (@ `poetry_core-2.3.2/src/poetry/core/_vendor/lark/load_grammar.py`) -> Impact: **106.2** | LOC: 124
  * *Intent:* # We change the trees in-place (to support huge grammars) # So deepcopy allows calling compile more than once. term_defs = [(n, (nr_deepcopy_tree(t), ...
- `predict_and_complete` **(Many-Argument Workhorses)** (@ `poetry_core-2.3.2/src/poetry/core/_vendor/lark/parsers/earley.py`) -> Impact: **76.0** | LOC: 91
  * *Intent:* """The core Earley Predictor and Completer. At each stage of the input, we handling any completed items (things that matched on the last cycle) and us...
- `create_nested_marker` **(Many-Argument Workhorses)** (@ `poetry_core-2.3.2/src/poetry/core/packages/utils/utils.py`) -> Impact: **73.0** | LOC: 109
- `create_from_pep_508` **(Many-Argument Workhorses)** (@ `poetry_core-2.3.2/src/poetry/core/packages/dependency.py`) -> Impact: **71.8** | LOC: 140
- `_merge_single_markers` **(Many-Argument Workhorses)** (@ `poetry_core-2.3.2/src/poetry/core/version/markers.py`) -> Impact: **71.0** | LOC: 99
- `_parse` **(Many-Argument Workhorses)** (@ `poetry_core-2.3.2/src/poetry/core/_vendor/lark/parsers/xearley.py`) -> Impact: **70.1** | LOC: 128
- `union` **(Defensive Guards)** (@ `poetry_core-2.3.2/src/poetry/core/constraints/generic/union_constraint.py`) -> Impact: **59.3** | LOC: 77
- `_validate_legacy_vs_project` **(Many-Argument Workhorses)** (@ `poetry_core-2.3.2/src/poetry/core/factory.py`) -> Impact: **56.4** | LOC: 128

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `poetry_core-2.3.2/src/poetry/core/_vendor/lark` | 17 | 5623.64 | 59.69% | 32.24% |
| `poetry_core-2.3.2/src/poetry/core/_vendor/lark/parsers` | 11 | 2969.06 | 61.36% | 22.45% |
| `poetry_core-2.3.2/src/poetry/core/_vendor/packaging` | 14 | 2734.16 | 34.29% | 24.04% |
| `poetry_core-2.3.2/src/poetry/core/packages` | 11 | 1804.76 | 55.23% | 0.84% |
| `poetry_core-2.3.2/src/poetry/core/version` | 6 | 1596.14 | 37.4% | 16.39% |
| `poetry_core-2.3.2/src/poetry/core/constraints/version` | 11 | 1442.34 | 44.52% | 0.0% |
| `poetry_core-2.3.2/src/poetry/core` | 3 | 1280.76 | 58.32% | 0.0% |
| `poetry_core-2.3.2/src/poetry/core/masonry/builders` | 4 | 1164.78 | 52.48% | 0.0% |
| `poetry_core-2.3.2/tests/packages` | 10 | 1157.56 | 11.86% | 0.0% |
| `poetry_core-2.3.2/tests/masonry/builders` | 6 | 985.36 | 19.44% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `poetry_core-2.3.2/src/poetry/core/_vendor/packaging/_structures.py` -> **100.0%** Exposure
- `poetry_core-2.3.2/src/poetry/core/_vendor/lark/indenter.py` -> **99.9855%** Exposure
- `poetry_core-2.3.2/src/poetry/core/_vendor/lark/parsers/xearley.py` -> **99.917%** Exposure
- `poetry_core-2.3.2/src/poetry/core/_vendor/lark/tools/nearley.py` -> **99.7423%** Exposure
- `poetry_core-2.3.2/src/poetry/core/version/markers.py` -> **98.3465%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `poetry_core-2.3.2/src/poetry/core/_vendor/fastjsonschema/generator.py` -> **100.0%** Exposure
- `poetry_core-2.3.2/src/poetry/core/_vendor/fastjsonschema/ref_resolver.py` -> **100.0%** Exposure
- `poetry_core-2.3.2/src/poetry/core/_vendor/lark/exceptions.py` -> **100.0%** Exposure
- `poetry_core-2.3.2/src/poetry/core/_vendor/lark/lark.py` -> **100.0%** Exposure
- `poetry_core-2.3.2/src/poetry/core/_vendor/lark/lexer.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `poetry_core-2.3.2/tests/version/test_markers.py` -> **87** Orphaned Functions | **0** Duplicates
- `poetry_core-2.3.2/tests/test_factory.py` -> **61** Orphaned Functions | **0** Duplicates
- `poetry_core-2.3.2/tests/packages/test_package.py` -> **47** Orphaned Functions | **0** Duplicates
- `poetry_core-2.3.2/tests/packages/test_dependency.py` -> **27** Orphaned Functions | **0** Duplicates
- `poetry_core-2.3.2/src/poetry/core/version/markers.py` -> **0** Orphaned Functions | **26** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1120` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `poetry_core-2.3.2/src/poetry/core/_vendor/lark/load_grammar.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.279)
- **Top Global Matches:** file_cluster_4: 8.279, file_cluster_12: 8.571, file_cluster_16: 9.871
- **Magnitude:** 1596.7 | **LOC:** 1430 | **CtrlFlow:** 28.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 1.652; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.7%), Complexity Load (formerly Cognitive Load) (74.7%)
- **Documentation Coverage:** 94.7761% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compile` **(Many-Argument Workhorses)** (Impact: 106.2)
    * *Intent:* # We change the trees in-place (to support huge grammars) # So deepcopy allows calling compile more ...
  * `load_grammar` **(Many-Argument Workhorses)** (Impact: 42.8)
  * `_unpack_import` **(Stateful Encapsulated Methods)** (Impact: 31.9)
  * `pattern` **(Defensive Guards)** (Impact: 29.8)
  * `do_import` **(Many-Argument Workhorses)** (Impact: 26.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 222 instances
* *State Mutation (weighted view):* 742
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 262`, Structural Keywords (return/def/void/export) `structural_boundaries: 284`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 84`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 298`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 60`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 100`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.652
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.042622
  * `Imports (Out-Degree: 9):` .common, .exceptions, .grammar, .lexer, .parse_tree_builder, .parser_frontends, .tree, .utils...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/version/markers.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.854)
- **Top Global Matches:** file_cluster_4: 8.854, file_cluster_12: 9.017, file_cluster_5: 9.123
- **Magnitude:** 1406.74 | **LOC:** 1396 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **18**; blast radius 4.621; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.3%), Complexity Load (formerly Cognitive Load) (93.6%), Connectivity (formerly Api Exposure) (80.3%)
- **Documentation Coverage:** 93.9698% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_merge_single_markers` **(Many-Argument Workhorses)** (Impact: 71.0)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 55.5)
  * `intersect_simplify` **(Defensive Guards)** (Impact: 39.5)
    * *Intent:* """ Finds a couple of easy simplifications for intersection on MarkerUnions: - intersection with any...
  * `union_simplify` **(Defensive Guards)** (Impact: 39.4)
    * *Intent:* """ Finds a couple of easy simplifications for union on MultiMarkers: - union with any marker that a...
  * `of` **(Defensive Guards)** (Impact: 38.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 183 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 567
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 237`, Structural Keywords (return/def/void/export) `structural_boundaries: 409`, Calls & Signatures With Arguments `args: 120`, Function Declarations `func_start: 118`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 201`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 26`
* *Architecture:* Public / Exported Surface `api: 93`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 79`, Documentation Blocks `doc: 10`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.621
  * `Betweenness (structural):` 0.004992 | `Closeness (structural):` 0.053751
  * `Imports (Out-Degree: 11):` __future__, abc, collections, collections.abc, functools, itertools, lark, packaging.utils...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/factory.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.351)
- **Top Global Matches:** file_cluster_8: 8.351, file_cluster_6: 13.307, file_cluster_4: 21.629
- **Magnitude:** 1192.5 | **LOC:** 1087 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **25**; blast radius 3.303; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_configure_package_metadata` **(Many-Argument Workhorses)** (Impact: 115.3)
  * `_validate_legacy_vs_project` **(Many-Argument Workhorses)** (Impact: 56.4)
  * `create_dependency` **(Many-Argument Workhorses)** (Impact: 53.8)
  * `_configure_package_dependencies` **(Many-Argument Workhorses)** (Impact: 52.1)
  * `_validate_strict` **(Many-Argument Workhorses)** (Impact: 51.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 194 instances
* *State Mutation (weighted view):* 618
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 182`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 230`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 7`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.303
  * `Betweenness (structural):` 0.003319 | `Closeness (structural):` 0.019565
  * `Imports (Out-Degree: 20):` __future__, collections, collections.abc, itertools, logging, packaging.licenses, packaging.utils, pathlib...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/_vendor/tomli/_parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.071)
- **Top Global Matches:** file_cluster_5: 8.071, file_cluster_12: 8.182, file_cluster_7: 10.437
- **Magnitude:** 828.84 | **LOC:** 783 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 12.273; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.0%), Complexity Load (formerly Cognitive Load) (67.4%)
- **Documentation Coverage:** 91.1765% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_value` **(Many-Argument Workhorses)** (Impact: 41.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 31.8)
  * `parse_inline_table` **(Many-Argument Workhorses)** (Impact: 21.8)
  * `parse_basic_str` **(Defensive Guards)** (Impact: 19.5)
  * `loads` **(Defensive Guards)** (Impact: 19.0)
    * *Intent:* """Parse TOML from a string."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 138 instances
* *State Mutation (weighted view):* 433
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 157`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 37`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.273
  * `Betweenness (structural):` 0.000538 | `Closeness (structural):` 0.025945
  * `Imports (Out-Degree: 2):` ._re, ._types, __future__, collections.abc, sys, types, typing, warnings
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/_vendor/lark/parsers/earley_forest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.476)
- **Top Global Matches:** file_cluster_12: 6.476, file_cluster_15: 8.309, file_cluster_16: 8.516
- **Magnitude:** 783.98 | **LOC:** 803 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 1.559; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.3%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (54.4%)
- **Documentation Coverage:** 72.7941% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit` **(Many-Argument Workhorses)** (Impact: 37.4)
    * *Intent:* # Visiting is a list of IDs of all symbol/intermediate nodes currently in # the stack. It serves two...
  * `transform_packed_node` **(Defensive Guards)** (Impact: 27.1)
  * `_call_rule_func` **(Stateful Encapsulated Methods)** (Impact: 12.4)
  * `transform_intermediate_node` **(Compute Cores)** (Impact: 10.6)
  * `__init__` **(Compute Cores)** (Impact: 10.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 100 instances
* *State Mutation (weighted view):* 369
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 185`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 169`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 59`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 31`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.559
  * `Betweenness (structural):` 4.4e-05 | `Closeness (structural):` 0.030216
  * `Imports (Out-Degree: 4):` ..parse_tree_builder, ..tree, ..utils, ..visitors, collections, functools, importlib, operator...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/tests/test_factory.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.629)
- **Top Global Matches:** file_cluster_12: 7.629, file_cluster_5: 9.722, file_cluster_15: 9.79
- **Magnitude:** 736.92 | **LOC:** 2109 | **CtrlFlow:** 5.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 1.218; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.7%), Complexity Load (formerly Cognitive Load) (26.9%), Connectivity (formerly Api Exposure) (10.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_create_poetry_with_license_type` **(Many-Argument Workhorses)** (Impact: 39.1)
  * `test_create_poetry` **(Defensive Guards)** (Impact: 31.2)
  * `test_validate_with_license_type` **(Many-Argument Workhorses)** (Impact: 13.8)
  * `test_create_poetry_with_nested_dependency_groups` **(Many-Argument Workhorses)** (Impact: 12.4)
  * `test_create_poetry_python_version` **(Defensive Guards)** (Impact: 10.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 78 instances
* *State Mutation (weighted view):* 362
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 343`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 64`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 206`, Unreferenced Definitions `unreferenced_by_name: 61`
* *Architecture:* File & Network I/O `io: 37`, Public / Exported Surface `api: 64`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 190`, Documentation Blocks `doc: 9`, Test Assertions `test: 102`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.218
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` __future__, collections, packaging.utils, pathlib, poetry.core.constraints.version, poetry.core.factory, poetry.core.packages.dependency, poetry.core.packages.dependency_group...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `poetry_core-2.3.2/src/poetry/core/_vendor/lark/lexer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 5.975)
- **Top Global Matches:** file_cluster_5: 5.975, file_cluster_12: 8.467, file_cluster_7: 10.341
- **Magnitude:** 673.44 | **LOC:** 703 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **13**; blast radius 19.986; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.7%)
- **Documentation Coverage:** 98.0392% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 28.1)
  * `next_token` **(Many-Argument Workhorses)** (Impact: 23.6)
  * `_create_unless` **(Stateful Encapsulated Methods)** (Impact: 21.1)
  * `_check_regex_collisions` **(Stateful Encapsulated Methods)** (Impact: 19.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 19.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 77 instances
* *State Mutation (weighted view):* 291
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 196`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 137`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.986
  * `Betweenness (structural):` 0.001452 | `Closeness (structural):` 0.060717
  * `Imports (Out-Degree: 5):` .common, .exceptions, .grammar, .parsers.lalr_parser_state, .utils, abc, contextlib, copy...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/_vendor/packaging/tags.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.422)
- **Top Global Matches:** file_cluster_12: 8.422, file_cluster_5: 9.111, file_cluster_4: 9.128
- **Magnitude:** 634.94 | **LOC:** 657 | **CtrlFlow:** 32.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 7.649; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.5%), Guard Balance (formerly Safety Score) (81.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 72.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mac_platforms` **(Many-Argument Workhorses)** (Impact: 36.8)
  * `cpython_tags` **(Many-Argument Workhorses)** (Impact: 36.4)
  * `_cpython_abis` **(Stateful Encapsulated Methods)** (Impact: 27.5)
  * `_mac_binary_formats` **(Stateful Encapsulated Methods)** (Impact: 22.3)
  * `generic_tags` **(Many-Argument Workhorses)** (Impact: 19.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 88 instances
* *Async & Concurrency (weighted view):* 38
* *State Mutation (weighted view):* 279
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 103`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 16`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.649
  * `Betweenness (structural):` 0.001018 | `Closeness (structural):` 0.051428
  * `Imports (Out-Degree: 2):` ._manylinux, ._musllinux, __future__, importlib.machinery, logging, platform, re, struct...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/packages/dependency.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.786)
- **Top Global Matches:** file_cluster_4: 6.786, file_cluster_12: 10.992, file_cluster_6: 11.435
- **Magnitude:** 571.18 | **LOC:** 546 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **22**; blast radius 10.768; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.7%), Guard Balance (formerly Safety Score) (79.6%), Connectivity (formerly Api Exposure) (52.7%)
- **Documentation Coverage:** 91.3043% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_from_pep_508` **(Many-Argument Workhorses)** (Impact: 71.8)
  * `to_pep_508` **(Many-Argument Workhorses)** (Impact: 34.2)
  * `marker` **(Stateful Encapsulated Methods)** (Impact: 29.8)
  * `_make_file_or_dir_dep` **(Many-Argument Workhorses)** (Impact: 17.8)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 13.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 91 instances
* *State Mutation (weighted view):* 281
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 161`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 99`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.768
  * `Betweenness (structural):` 0.007688 | `Closeness (structural):` 0.058018
  * `Imports (Out-Degree: 18):` __future__, collections.abc, contextlib, os, packaging.utils, pathlib, poetry.core.constraints.generic, poetry.core.constraints.version...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/_vendor/lark/lark.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.866)
- **Top Global Matches:** file_cluster_5: 7.866, file_cluster_12: 9.279, file_cluster_4: 10.712
- **Magnitude:** 557.12 | **LOC:** 681 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **23**; blast radius 6.122; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.0%), Guard Balance (formerly Safety Score) (79.0%)
- **Documentation Coverage:** 60.4651% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 125.6)
  * `__init__` **(Defensive Guards)** (Impact: 22.3)
  * `_load` **(Stateful Encapsulated Methods)** (Impact: 15.7)
  * `lex` **(Defensive Guards)** (Impact: 10.8)
    * *Intent:* """Only lex (and postlex) the text, without parsing it. Only relevant when lexer='basic' When dont_i...
  * `save` **(Generic / Templated Code)** (Impact: 10.6)
    * *Intent:* """Saves the instance into the given file object Useful for caching and multiprocessing. """
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 90 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 290
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 84`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 110`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 18`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.122
  * `Betweenness (structural):` 0.005115 | `Closeness (structural):` 0.055723
  * `Imports (Out-Degree: 12):` .__version__, .common, .exceptions, .grammar, .lexer, .load_grammar, .parse_tree_builder, .parser_frontends...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/tests/version/test_markers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.659)
- **Top Global Matches:** file_cluster_15: 7.659, file_cluster_13: 7.945, file_cluster_2: 8.114
- **Magnitude:** 506.1 | **LOC:** 2764 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.218; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.4%), Connectivity (formerly Api Exposure) (11.3%), Complexity Load (formerly Cognitive Load) (5.6%)
- **Documentation Coverage:** 93.1818% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_merging_python_version_and_python_full_version` **(Many-Argument Workhorses)** (Impact: 12.7)
  * `get_expected_marker` **(Compute Cores)** (Impact: 9.3)
  * `test_exclude` **(Defensive Guards)** (Impact: 6.3)
  * `test_parse_marker_non_python_versions` **(Annotated & Test Methods)** (Impact: 5.5)
  * `test_complex_union` **(I/O & Config Routines)** (Impact: 3.5)
    * *Intent:* """ real world example on the way to get mutually exclusive markers for numpy(>=1.21.2) of https://p...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 192
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 256`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 88`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 174`, Unreferenced Definitions `unreferenced_by_name: 87`
* *Architecture:* Public / Exported Surface `api: 88`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 131`, Documentation Blocks `doc: 6`, Test Assertions `test: 113`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.218
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, os, poetry.core.constraints.generic, poetry.core.constraints.version, poetry.core.version.markers, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `poetry_core-2.3.2/src/poetry/core/_vendor/lark/parsers/earley.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 16.996)
- **Top Global Matches:** file_cluster_3: 16.996, file_cluster_1: 34.116, file_cluster_8: 37.559
- **Magnitude:** 497.68 | **LOC:** 313 | **CtrlFlow:** 42.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 1.869; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.8%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `predict_and_complete` **(Many-Argument Workhorses)** (Impact: 76.0)
    * *Intent:* """The core Earley Predictor and Completer. At each stage of the input, we handling any completed it...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 56.2)
  * `_parse` **(Many-Argument Workhorses)** (Impact: 51.1)
  * `parse` **(Many-Argument Workhorses)** (Impact: 36.5)
  * `scan` **(Many-Argument Workhorses)** (Impact: 24.1)
    * *Intent:* # def create_leo_transitives(origin, start): # ... # removed at commit 4c1cfb2faf24e8f8bff7112627a00...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 77 instances
* *State Mutation (weighted view):* 235
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 81`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.869
  * `Betweenness (structural):` 0.000829 | `Closeness (structural):` 0.035756
  * `Imports (Out-Degree: 9):` ..common, ..exceptions, ..grammar, ..lexer, ..tree, ..utils, .earley_common, .earley_forest...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/packages/utils/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.994)
- **Top Global Matches:** file_cluster_6: 8.994, file_cluster_8: 12.342, file_cluster_4: 15.519
- **Magnitude:** 485.86 | **LOC:** 434 | **CtrlFlow:** 32.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **16**; blast radius 7.753; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.8%), Connectivity (formerly Api Exposure) (74.6%), Complexity Load (formerly Cognitive Load) (66.1%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_nested_marker` **(Many-Argument Workhorses)** (Impact: 73.0)
  * `normalize_python_version_markers` **(Compute Cores)** (Impact: 36.1)
  * `convert_markers` **(Defensive Guards)** (Impact: 24.9)
  * `url_to_path` **(Compute Cores)** (Impact: 17.6)
    * *Intent:* """ Convert an RFC8089 file URI to path. The logic used here is borrowed from pip https://github.com...
  * `add_constraint` **(Generic / Templated Code)** (Impact: 8.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 85 instances
* *State Mutation (weighted view):* 271
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 101`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 6`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.753
  * `Betweenness (structural):` 0.001614 | `Closeness (structural):` 0.051959
  * `Imports (Out-Degree: 7):` __future__, bz2, contextlib, dataclasses, functools, lzma, pathlib, poetry.core.constraints.generic...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/_vendor/lark/parse_tree_builder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.109)
- **Top Global Matches:** file_cluster_12: 8.109, file_cluster_4: 9.157, file_cluster_5: 10.343
- **Magnitude:** 476.58 | **LOC:** 392 | **CtrlFlow:** 37.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 2.139; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.4%), Guard Balance (formerly Safety Score) (82.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 98.2759% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `maybe_create_child_filter` **(Many-Argument Workhorses)** (Impact: 41.5)
    * *Intent:* # Prepare empty_indices as: How many Nones to insert at each index? if _empty_indices: assert _empty...
  * `__call__` **(Stateful Encapsulated Methods)** (Impact: 19.0)
  * `create_callback` **(Defensive Guards)** (Impact: 18.9)
  * `__call__` **(Stateful Encapsulated Methods)** (Impact: 16.6)
  * `__call__` **(Compute Cores)** (Impact: 14.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 210
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 90`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.139
  * `Betweenness (structural):` 3.7e-05 | `Closeness (structural):` 0.044082
  * `Imports (Out-Degree: 4):` .exceptions, .lexer, .tree, .visitors, functools, itertools, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/packages/package.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.737)
- **Top Global Matches:** file_cluster_5: 6.737, file_cluster_12: 6.96, file_cluster_0: 9.609
- **Magnitude:** 470.84 | **LOC:** 681 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **22**; blast radius 1.917; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.4%), Complexity Load (formerly Cognitive Load) (61.4%)
- **Documentation Coverage:** 88.764% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `all_classifiers` **(Compute Cores)** (Impact: 21.0)
  * `to_dependency` **(Defensive Guards)** (Impact: 16.2)
  * `with_dependency_groups` **(Many-Argument Workhorses)** (Impact: 13.1)
  * `__repr__` **(Compute Cores)** (Impact: 12.7)
  * `full_pretty_version` **(Compute Cores)** (Impact: 12.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 186
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 189`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 74`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.917
  * `Betweenness (structural):` 0.000635 | `Closeness (structural):` 0.020531
  * `Imports (Out-Degree: 19):` __future__, collections.abc, packaging.licenses, packaging.utils, pathlib, poetry.core.constraints.version, poetry.core.constraints.version.exceptions, poetry.core.packages.dependency...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/_vendor/packaging/specifiers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.402)
- **Top Global Matches:** file_cluster_5: 7.402, file_cluster_12: 7.569, file_cluster_0: 9.328
- **Magnitude:** 464.94 | **LOC:** 1020 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 4.763; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.2%), Debt Markers (formerly Tech Debt) (51.6%)
- **Documentation Coverage:** 55.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `filter` **(Many-Argument Workhorses)** (Impact: 29.9)
  * `filter` **(Many-Argument Workhorses)** (Impact: 25.0)
  * `contains` **(Many-Argument Workhorses)** (Impact: 20.7)
  * `__and__` **(Defensive Guards)** (Impact: 17.1)
    * *Intent:* """Return a SpecifierSet which is a combination of the two sets. :param other: The other object to c...
  * `_compare_greater_than` **(Stateful Encapsulated Methods)** (Impact: 15.4)
    * *Intent:* # Convert our spec to a Version instance, since we'll want to work with # it as a version. spec = Ve...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 165
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 71`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 32`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.763
  * `Betweenness (structural):` 0.000287 | `Closeness (structural):` 0.010064
  * `Imports (Out-Degree: 2):` .utils, .version, __future__, abc, itertools, re, typing
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/masonry/builders/sdist.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.166)
- **Top Global Matches:** file_cluster_6: 7.166, file_cluster_4: 12.42, file_cluster_8: 14.367
- **Magnitude:** 451.9 | **LOC:** 433 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **21**; blast radius 2.258; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.3%)
- **Documentation Coverage:** 90.4762% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_packages` **(Compute Cores)** (Impact: 43.6)
  * `build_setup` **(Compute Cores)** (Impact: 43.3)
  * `convert_dependencies` **(Many-Argument Workhorses)** (Impact: 26.8)
  * `build` **(Many-Argument Workhorses)** (Impact: 14.5)
  * `find_files_to_add` **(Compute Cores)** (Impact: 8.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 85 instances
* *State Mutation (weighted view):* 277
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 107`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 11`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.258
  * `Betweenness (structural):` 0.000325 | `Closeness (structural):` 0.01087
  * `Imports (Out-Degree: 5):` __future__, collections, collections.abc, contextlib, copy, functools, gzip, io...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/_vendor/lark/parsers/lalr_analysis.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.177)
- **Top Global Matches:** file_cluster_4: 10.177, file_cluster_5: 10.346, file_cluster_12: 10.435
- **Magnitude:** 428.3 | **LOC:** 335 | **CtrlFlow:** 33.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 2.81; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compute_lalr1_states` **(Compute Cores)** (Impact: 44.1)
  * `traverse` **(Many-Argument Workhorses)** (Impact: 23.8)
    * *Intent:* # x: single node # S: stack # N: weights # X: nodes # R: relation (see above) # G: set valued functi...
  * `compute_includes_lookback` **(Compute Cores)** (Impact: 21.2)
  * `compute_reads_relations` **(Defensive Guards)** (Impact: 18.7)
    * *Intent:* # handle start state for root in self.lr0_start_states.values(): assert(len(root.kernel) == 1) for r...
  * `from_ParseTable` **(Type Conversions)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 68 instances
* *State Mutation (weighted view):* 220
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 78`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 84`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.81
  * `Betweenness (structural):` 0.000281 | `Closeness (structural):` 0.037528
  * `Imports (Out-Degree: 5):` ..common, ..exceptions, ..grammar, ..utils, .grammar_analysis, collections, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/constraints/version/version_range.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.061)
- **Top Global Matches:** file_cluster_6: 6.061, file_cluster_4: 9.089, file_cluster_8: 16.328
- **Magnitude:** 426.46 | **LOC:** 473 | **CtrlFlow:** 37.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **9**; blast radius 9.537; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `difference` **(Many-Argument Workhorses)** (Impact: 53.1)
  * `intersect` **(Defensive Guards)** (Impact: 36.2)
  * `allows` **(Compute Cores)** (Impact: 33.5)
  * `union` **(Compute Cores)** (Impact: 32.0)
  * `allows_any` **(Defensive Guards)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 121
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 149`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 43`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.537
  * `Betweenness (structural):` 0.000197 | `Closeness (structural):` 0.070913
  * `Imports (Out-Degree: 5):` __future__, contextlib, functools, poetry.core.constraints.version.empty_constraint, poetry.core.constraints.version.version, poetry.core.constraints.version.version_constraint, poetry.core.constraints.version.version_range_constraint, poetry.core.constraints.version.version_union...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/_vendor/lark/visitors.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.232)
- **Top Global Matches:** file_cluster_12: 7.232, file_cluster_5: 7.352, file_cluster_7: 9.445
- **Magnitude:** 418.72 | **LOC:** 597 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **8**; blast radius 4.62; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (81.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.1%)
- **Documentation Coverage:** 88.2353% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `v_args` **(Many-Argument Workhorses)** (Impact: 27.5)
    * *Intent:* """A convenience decorator factory for modifying the behavior of user-supplied callback methods of `...
  * `transform` **(Defensive Guards)** (Impact: 22.6)
    * *Intent:* # Tree to postfix rev_postfix = [] q: List[Branch[_Leaf_T]] = [tree] while q: t = q.pop() rev_postfi...
  * `_apply_v_args` **(Stateful Encapsulated Methods)** (Impact: 16.5)
  * `merge_transformers` **(Many-Argument Workhorses)** (Impact: 16.4)
    * *Intent:* """Merge a collection of transformers into the base_transformer, each into its own 'namespace'. When...
  * `_transform_children` **(Stateful Encapsulated Methods)** (Impact: 12.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 150
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 60`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.62
  * `Betweenness (structural):` 8.2e-05 | `Closeness (structural):` 0.054542
  * `Imports (Out-Degree: 4):` .exceptions, .lexer, .tree, .utils, abc, functools, inspect, typing
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/_vendor/packaging/metadata.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.87)
- **Top Global Matches:** file_cluster_5: 7.87, file_cluster_12: 9.301, file_cluster_4: 10.931
- **Magnitude:** 416.84 | **LOC:** 863 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 1.218; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (90.7%), Guard Balance (formerly Safety Score) (67.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 61.2903% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_email` **(Many-Argument Workhorses)** (Impact: 42.6)
    * *Intent:* """Parse a distribution's metadata stored as email headers (e.g. from ``METADATA``). This function r...
  * `from_raw` **(Many-Argument Workhorses)** (Impact: 14.8)
    * *Intent:* """Create an instance from :class:`RawMetadata`. If *validate* is true, all metadata will be validat...
  * `_process_license_files` **(Stateful Encapsulated Methods)** (Impact: 13.4)
  * `from_email` **(Defensive Guards)** (Impact: 13.3)
    * *Intent:* """Parse metadata from email headers. If *validate* is true, the metadata will be validated. All exc...
  * `_process_description_content_type` **(Stateful Encapsulated Methods)** (Impact: 11.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 67 instances
* *State Mutation (weighted view):* 225
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 91`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 7`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 43`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.218
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` .licenses, .requirements, .specifiers, .utils, .version, __future__, email.feedparser, email.header...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `poetry_core-2.3.2/tests/masonry/builders/test_sdist.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.62)
- **Top Global Matches:** file_cluster_12: 6.62, file_cluster_5: 8.842, file_cluster_7: 9.109
- **Magnitude:** 416.52 | **LOC:** 883 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **20**; blast radius 1.622; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (61.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.6%), Complexity Load (formerly Cognitive Load) (26.3%)
- **Documentation Coverage:** 94.8718% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_sdist_members_mtime_default` **(Defensive Guards)** (Impact: 8.0)
  * `test_default_with_excluded_data` **(Defensive Guards)** (Impact: 6.2)
  * `test_make_setup` **(Defensive Guards)** (Impact: 5.9)
  * `test_package_target_dir` **(Defensive Guards)** (Impact: 5.9)
  * `test_split_source` **(Defensive Guards)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Cascading Flux:* 37 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 248
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 246`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 174`
* *Architecture:* File & Network I/O `io: 30`, Public / Exported Surface `api: 39`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 136`, Documentation Blocks `doc: 2`, Test Assertions `test: 52`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.622
  * `Betweenness (structural):` 4.3e-05 | `Closeness (structural):` 0.003221
  * `Imports (Out-Degree: 7):` __future__, ast, collections.abc, email.parser, gzip, hashlib, logging, packaging.utils...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/_vendor/lark/parsers/cyk.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.39)
- **Top Global Matches:** file_cluster_12: 6.39, file_cluster_15: 9.342, file_cluster_7: 9.43
- **Magnitude:** 392.04 | **LOC:** 341 | **CtrlFlow:** 36.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 1.358; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (75.1%), Guard Balance (formerly Safety Score) (73.8%)
- **Documentation Coverage:** 61.9048% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse` **(Stateful Encapsulated Methods)** (Impact: 26.0)
    * *Intent:* """Parses sentence 's' using CNF grammar 'g'."""
  * `_term` **(Stateful Encapsulated Methods)** (Impact: 20.4)
    * *Intent:* """Applies the TERM rule on 'g' (see top comment)."""
  * `__init__` **(Defensive Guards)** (Impact: 16.4)
  * `revert_cnf` **(Defensive Guards)** (Impact: 15.2)
    * *Intent:* """Reverts a parse tree (RuleNode) to its original non-CNF form (Node)."""
  * `_remove_unit_rule` **(Stateful Encapsulated Methods)** (Impact: 10.7)
    * *Intent:* """Removes 'rule' from 'g' without changing the language produced by 'g'."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 173
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 63`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 19`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.358
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.034883
  * `Imports (Out-Degree: 5):` ..exceptions, ..grammar, ..lexer, ..tree, collections, itertools
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/masonry/builders/builder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.926)
- **Top Global Matches:** file_cluster_4: 6.926, file_cluster_6: 10.415, file_cluster_12: 11.865
- **Magnitude:** 371.74 | **LOC:** 391 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 2.14; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.9%), Guard Balance (formerly Safety Score) (73.8%)
- **Documentation Coverage:** 92.1053% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_files_to_add` **(Many-Argument Workhorses)** (Impact: 40.4)
    * *Intent:* """ Finds all files to add to the tarball """
  * `find_excluded_files` **(Stateful Encapsulated Methods)** (Impact: 26.0)
  * `get_metadata_content` **(Compute Cores)** (Impact: 25.8)
  * `is_excluded` **(Compute Cores)** (Impact: 12.9)
  * `convert_script_files` **(Defensive Guards)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 157
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 59`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 19`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.14
  * `Betweenness (structural):` 0.000286 | `Closeness (structural):` 0.011042
  * `Imports (Out-Degree: 6):` __future__, functools, logging, pathlib, poetry.core.masonry.metadata, poetry.core.masonry.utils.module, poetry.core.masonry.utils.package_include, poetry.core.poetry...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `poetry_core-2.3.2/src/poetry/core/_vendor/lark/parser_frontends.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.826)
- **Top Global Matches:** file_cluster_12: 6.826, file_cluster_5: 7.342, file_cluster_7: 9.675
- **Magnitude:** 368.28 | **LOC:** 285 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 1.808; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.4%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (78.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 21.4)
  * `create_earley_parser` **(Compute Cores)** (Impact: 14.8)
  * `_wrap_lexer` **(C Struct Operations)** (Impact: 14.1)
    * *Intent:* ###{standalone
  * `parse` **(Defensive Guards)** (Impact: 11.6)
  * `create_contextual_lexer` **(Generic / Templated Code)** (Impact: 11.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 154
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 66`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.808
  * `Betweenness (structural):` 0.00329 | `Closeness (structural):` 0.042907
  * `Imports (Out-Degree: 11):` .common, .exceptions, .lexer, .parsers, .parsers.lalr_analysis, .parsers.lalr_parser, .tree, .utils...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `poetry_core-2.3.2/tests/masonry/builders/fixtures/excluded_subpackage/example/test/excluded.py` (PYTHON) | Magnitude: 0.0 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Defensive Checks (assert/try/guards) (safety: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `poetry_core-2.3.2/tests/masonry/test_api.py` (PYTHON) | Magnitude: 134.22 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 264), Structural Keywords (return/def/void/export) (structural_boundaries: 148), Variable Declarations (core_var_decl: 90), snake_case Names (design_snake_case: 90)
- `poetry_core-2.3.2/src/poetry/core/_vendor/lark/parsers/lalr_parser_state.py` (PYTHON) | Magnitude: 119.26 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 37), State Mutation (state_mutation: 30), Variable Declarations (core_var_decl: 20)
- `poetry_core-2.3.2/src/poetry/core/_vendor/lark/visitors.py` (PYTHON) | Magnitude: 418.72 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 262), Structural Keywords (return/def/void/export) (structural_boundaries: 147), Branches & Conditionals (branch: 60), State Mutation (state_mutation: 60)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `poetry_core-2.3.2/tests/test_core_version.py` (PYTHON) | Magnitude: 3.24 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 4), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `poetry_core-2.3.2/src/poetry/core/masonry/builders/wheel.py` (PYTHON) | Magnitude: 330.62 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 376), Structural Keywords (return/def/void/export) (structural_boundaries: 130), Variable Declarations (core_var_decl: 102), snake_case Names (design_snake_case: 90)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `poetry_core-2.3.2/src/poetry/core/spdx/license.py` (PYTHON) | Magnitude: 28.96 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 144), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 5), State Mutation (state_mutation: 4)
- `poetry_core-2.3.2/src/poetry/core/constraints/version/__init__.py` (PYTHON) | Magnitude: 17.46 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 20), Imports & Includes (import: 10), Space Indentation (indent_spaces: 10), Public / Exported Surface (api: 1)
- `poetry_core-2.3.2/src/poetry/core/constraints/generic/__init__.py` (PYTHON) | Magnitude: 17.38 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Imports & Includes (import: 9), Space Indentation (indent_spaces: 8), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `poetry_core-2.3.2/src/poetry/core/version/markers.py` (PYTHON) | Magnitude: 1406.74 | Delta: **0.163** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 921), Structural Keywords (return/def/void/export) (structural_boundaries: 409), Branches & Conditionals (branch: 237), State Mutation (state_mutation: 201)
- `poetry_core-2.3.2/src/poetry/core/_vendor/lark/parsers/lalr_analysis.py` (PYTHON) | Magnitude: 428.3 | Delta: **0.169** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 233), State Mutation (state_mutation: 84), Branches & Conditionals (branch: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 58)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `poetry_core-2.3.2/src/poetry/core/_vendor/packaging/markers.py` (PYTHON) | Magnitude: 209.38 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 159), Structural Keywords (return/def/void/export) (structural_boundaries: 68), State Mutation (state_mutation: 36), Branches & Conditionals (branch: 34)
- `poetry_core-2.3.2/src/poetry/core/_vendor/tomli/_parser.py` (PYTHON) | Magnitude: 828.84 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 529), State Mutation (state_mutation: 157), Variable Declarations (core_var_decl: 157), Structural Keywords (return/def/void/export) (structural_boundaries: 137)
- `poetry_core-2.3.2/src/poetry/core/constraints/generic/parser.py` (PYTHON) | Magnitude: 90.1 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 31), State Mutation (state_mutation: 19), Branches & Conditionals (branch: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `poetry_core-2.3.2/src/poetry/core/_vendor/lark/ast_utils.py` (PYTHON) | Magnitude: 29.24 | Delta: **0.174** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 13), Public / Exported Surface (api: 5), Documentation Blocks (doc: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `poetry_core-2.3.2/src/poetry/core/packages/dependency.py` -> **Severity: 0.769** (Bridge: 0.0077 * Flux: 100.0%)
- `poetry_core-2.3.2/src/poetry/core/_vendor/lark/lark.py` -> **Severity: 0.511** (Bridge: 0.0051 * Flux: 100.0%)
- `poetry_core-2.3.2/src/poetry/core/version/markers.py` -> **Severity: 0.499** (Bridge: 0.005 * Flux: 100.0%)
- `poetry_core-2.3.2/src/poetry/core/factory.py` -> **Severity: 0.332** (Bridge: 0.0033 * Flux: 100.0%)
- `poetry_core-2.3.2/src/poetry/core/_vendor/lark/parser_frontends.py` -> **Severity: 0.329** (Bridge: 0.0033 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `poetry_core-2.3.2/src/poetry/core/_vendor/packaging/version.py` -> **Severity: 5.42** (Embedded: 0.0797 * Error Risk: 68.0226%)
- `poetry_core-2.3.2/src/poetry/core/_vendor/packaging/utils.py` -> **Severity: 5.269** (Embedded: 0.0747 * Error Risk: 70.4911%)
- `poetry_core-2.3.2/src/poetry/core/_vendor/lark/utils.py` -> **Severity: 4.986** (Embedded: 0.0623 * Error Risk: 80.0%)
- `poetry_core-2.3.2/src/poetry/core/_vendor/lark/exceptions.py` -> **Severity: 4.967** (Embedded: 0.0688 * Error Risk: 72.1655%)
- `poetry_core-2.3.2/src/poetry/core/constraints/generic/parser.py` -> **Severity: 4.807** (Embedded: 0.0595 * Error Risk: 80.7725%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `poetry_core-2.3.2/src/poetry/core/constraints/version/version.py` -> **Severity: 2549.3** (Blast Radius: 25.493 * Doc Risk: 100.0%)
- `poetry_core-2.3.2/src/poetry/core/_vendor/lark/lexer.py` -> **Severity: 1959.411** (Blast Radius: 19.986 * Doc Risk: 98.0392%)
- `poetry_core-2.3.2/src/poetry/core/_vendor/lark/utils.py` -> **Severity: 1869.551** (Blast Radius: 21.405 * Doc Risk: 87.3418%)
- `poetry_core-2.3.2/src/poetry/core/constraints/version/version_constraint.py` -> **Severity: 1828.3** (Blast Radius: 18.283 * Doc Risk: 100.0%)
- `poetry_core-2.3.2/src/poetry/core/_vendor/packaging/utils.py` -> **Severity: 1467.3** (Blast Radius: 14.673 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 7460 call pairs -- scoped 43.2%, unique 0.0%, ambiguous 9.0%, external 47.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 7448 | 43.3% | 0.0% | 9.0% | 47.7% |
| c | 12 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 166 source files by call graph, 1 headers by include count, 248 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `poetry_core-2.3.2/src/poetry/core/version/pep440/version.py` | 35 (+2 possible) | 67 | 90 |
| `poetry_core-2.3.2/src/poetry/core/_vendor/lark/utils.py` | 34 (+6 possible) | 74 | 81 |
| `poetry_core-2.3.2/src/poetry/core/_vendor/lark/lexer.py` | 23 (+4 possible) | 41 | 74 |
| `poetry_core-2.3.2/src/poetry/core/vcs/git.py` | 19 (+13 possible) | 37 | 69 |
| `poetry_core-2.3.2/src/poetry/core/_vendor/packaging/utils.py` | 18 | 34 | 66 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 44 | 44 | 0 |
| pytest_mock | 9 | 9 | 0 |
| setuptools | 8 | 9 | 0 |
| interegular | 2 | 2 | 0 |
| regex | 2 | 2 | 0 |
| PyInstaller | 1 | 1 | 0 |
| atomicwrites | 1 | 1 | 0 |
| js2py | 1 | 1 | 0 |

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
