# ARCHITECTURAL_BRIEF: jedi
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/davidhalter/jedi.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 342 analyzed artifact(s), 27883 LOC.
- **Load-bearing artifact:** `jedi/inference/base_value.py` -- 47 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `test/completion/imports.py` -- pulls in 30 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `jedi/inference/syntax_tree.py` at magnitude 1174.98 (structural weight, not risk).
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
| Total Artifacts | 387 |
| Analyzed Artifacts (Scanned) | 342 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 45 |
| Total LOC | 27883 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 88.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3718 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1372 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 16.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.736 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 21 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 325 | 27635 | 95.0% |
| PLAINTEXT | 5 | 0 | 1.5% |
| MARKDOWN | 3 | 0 | 0.9% |
| YAML | 2 | 63 | 0.6% |
| SHELL | 2 | 33 | 0.6% |
| HTML | 2 | 7 | 0.6% |
| MAKEFILE | 1 | 124 | 0.3% |
| CSS | 1 | 8 | 0.3% |
| C | 1 | 13 | 0.3% |

## 4.1 SOURCE ENCODINGS
All 342 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 37%, Large Core Modules (2) 17%, Parameter Forwarders Files 15%, Large Core Modules (3) 12%, Declarative / Non-Code 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 334 | 97.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 8 | 2.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 45*

**Composition by Extension & Reason:**
- `.rst`: 10x Excluded (ignored directory: docs), 5x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: third_party), 2x Unsupported Format (.undeterminable)
- `.py`: 4x Excluded (ignored directory: thirdparty), 1x Excluded (Machine-Generated Source Code Signature: 295 LOC)
- `.png`: 4x Excluded (Explicitly Denied Extension: '.png')
- `.cfg`: 2x Excluded (Unsupported Extension: '.cfg')
- `.egg-link`: 2x Excluded (Unsupported Extension: '.egg-link')
- `.pth`: 2x Excluded (Unsupported Extension: '.pth')
- `.zip`: 2x Excluded (Explicitly Denied Extension: '.zip')
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 1x Excluded (ignored directory: third_party)
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')
- `.so`: 1x Excluded (Explicitly Denied Extension: '.so')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 92.7 | 19.7 | 4.3 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 86.9 | 43.4 | 50.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 4.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 12.3 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 15.7 | 7.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 24.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 20.9 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.1 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 2.7 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 57.8 | 80.7 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 523 | 112 | 5 | `test/completion/arrays.py` |
| cleanup | 130 | 65 | 1 | `test/completion/basic.py` |
| guards | 2518 | 156 | 23 | `test/test_api/test_classes.py` |
| danger | 532 | 115 | 5 | `test/test_api/test_interpreter.py` |
| concurrency | 407 | 73 | 4 | `test/completion/generators.py` |
| connectivity | 2893 | 226 | 22 | `test/test_api/test_interpreter.py` |
| io | 115 | 37 | 1 | `sith.py` |
| crypto | 2 | 2 | 0 | `jedi/api/environment.py` |
| ipc | 20 | 7 | 0 | `jedi/inference/compiled/subprocess/__init__.py` |
| time | 29 | 10 | 0 | `test/completion/precedence.py` |
| serialization | 8 | 4 | 0 | `jedi/_compatibility.py` |
| regex | 54 | 21 | 0 | `jedi/inference/docstrings.py` |
| events | 6 | 3 | 0 | `jedi/utils.py` |
| tests | 791 | 73 | 6 | `test/test_api/test_interpreter.py` |
| docs | 590 | 155 | 5 | `jedi/api/classes.py` |
| debt | 355 | 90 | 3 | `docs/Makefile` |
| mutation | 11559 | 250 | 113 | `jedi/inference/syntax_tree.py` |
| dead_code | 678 | 110 | 6 | `test/test_api/test_interpreter.py` |
| credential | 0 | 0 | 0 | - |
| threat | 3 | 2 | 0 | `test/completion/on_import.py` |
| ml_ai | 1 | 1 | 0 | `test/test_inference/test_docstring.py` |
| ui | 2 | 1 | 0 | `jedi/__init__.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `sith.py` (Hits: 11)
- `test/test_inference/test_imports.py` (Hits: 6)
- `test/test_inference/test_pyc.py` (Hits: 6)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **base_value.py** (`jedi/inference/base_value.py`) — 47 inbound connections
2. **__init__.py** (`jedi/api/__init__.py`) — 41 inbound connections
3. **debug.py** (`jedi/debug.py`) — 37 inbound connections
4. **__init__.py** (`jedi/__init__.py`) — 35 inbound connections
5. **names.py** (`jedi/inference/names.py`) — 28 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **imports.py** (`test/completion/imports.py`) — 30 outbound dependencies
2. **__init__.py** (`jedi/api/__init__.py`) — 27 outbound dependencies
3. **klass.py** (`jedi/inference/value/klass.py`) — 24 outbound dependencies
4. **on_import.py** (`test/completion/on_import.py`) — 24 outbound dependencies
5. **run.py** (`test/run.py`) — 22 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_infer_comparison_part` **(Many-Argument Workhorses)** (@ `jedi/inference/syntax_tree.py`) -> Impact: **107.4** | LOC: 91
- `process_params` **(Many-Argument Workhorses)** (@ `jedi/inference/star_args.py`) -> Impact: **83.5** | LOC: 112
- `test_infer_and_goto` **(Many-Argument Workhorses)** (@ `test/test_inference/test_gradual/test_stubs.py`) -> Impact: **81.9** | LOC: 47
- `_check_for_exception_catch` **(Many-Argument Workhorses)** (@ `jedi/inference/analysis.py`) -> Impact: **69.2** | LOC: 88
  * *Intent:* """ Checks if a jedi object (e.g. `Statement`) sits inside a try/catch and doesn't count as an error (if equal to `exception`). Also checks `hasattr` ...
- `search_in_module` **(Many-Argument Workhorses)** (@ `jedi/api/completion.py`) -> Impact: **68.4** | LOC: 40
- `extract_function` **(Many-Argument Workhorses)** (@ `jedi/api/refactoring/extract.py`) -> Impact: **67.7** | LOC: 85
- `get_executed_param_names_and_issues` **(Many-Argument Workhorses)** (@ `jedi/inference/param.py`) -> Impact: **65.8** | LOC: 173
  * *Intent:* """ Return a tuple of: - a list of `ExecutedParamName`s corresponding to the arguments of the function execution `function_value`, containing the infe...
- `tree_name_to_values` **(Many-Argument Workhorses)** (@ `jedi/inference/syntax_tree.py`) -> Impact: **65.0** | LOC: 101
- `_complete_python` **(Many-Argument Workhorses)** (@ `jedi/api/completion.py`) -> Impact: **62.5** | LOC: 142
  * *Intent:* """ Analyzes the current context of a completion and decides what to return. Technically this works by generating a parser stack and analysing the cur...
- `_try_to_load_stub` **(Many-Argument Workhorses)** (@ `jedi/inference/gradual/typeshed.py`) -> Impact: **60.8** | LOC: 90

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `jedi/inference` | 25 | 7224.6 | 57.68% | 14.38% |
| `test/completion` | 54 | 4000.6 | 13.8% | 0.0% |
| `jedi/api` | 14 | 3792.0 | 35.51% | 5.62% |
| `test/test_api` | 22 | 2637.48 | 19.36% | 0.0% |
| `jedi/inference/value` | 9 | 2518.56 | 44.18% | 25.51% |
| `jedi/inference/gradual` | 10 | 2024.16 | 56.59% | 26.55% |
| `test/test_inference` | 19 | 1555.28 | 15.18% | 0.0% |
| `jedi/plugins` | 6 | 1467.64 | 48.55% | 30.44% |
| `jedi/inference/compiled` | 5 | 1389.88 | 70.61% | 20.06% |
| `test` | 11 | 1102.86 | 18.91% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `conftest.py` -> **99.9996%** Exposure
- `jedi/inference/context.py` -> **99.9987%** Exposure
- `jedi/inference/gradual/base.py` -> **99.9527%** Exposure
- `jedi/file_io.py` -> **99.7464%** Exposure
- `jedi/inference/value/instance.py` -> **99.1205%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `jedi/api/__init__.py` -> **100.0%** Exposure
- `jedi/api/completion.py` -> **100.0%** Exposure
- `jedi/api/environment.py` -> **100.0%** Exposure
- `jedi/api/file_name.py` -> **100.0%** Exposure
- `jedi/api/helpers.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/test_api/test_interpreter.py` -> **56** Orphaned Functions | **2** Duplicates
- `test/test_api/test_call_signatures.py` -> **42** Orphaned Functions | **0** Duplicates
- `test/test_inference/test_imports.py` -> **37** Orphaned Functions | **2** Duplicates
- `test/test_api/test_classes.py` -> **37** Orphaned Functions | **0** Duplicates
- `test/test_inference/test_docstring.py` -> **33** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1187` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `jedi/inference/syntax_tree.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.625)
- **Top Global Matches:** file_cluster_8: 7.625, file_cluster_6: 9.198, file_cluster_4: 17.697
- **Magnitude:** 1174.98 | **LOC:** 906 | **CtrlFlow:** 36.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **18**; blast radius 7.699; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.3%)
- **Documentation Coverage:** 68.2927% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_infer_comparison_part` **(Many-Argument Workhorses)** (Impact: 107.4)
  * `tree_name_to_values` **(Many-Argument Workhorses)** (Impact: 65.0)
  * `infer_atom` **(Defensive Guards)** (Impact: 52.6)
    * *Intent:* """ Basically to process ``atom`` nodes. The parser sometimes doesn't generate the node (because it ...
  * `_infer_node` **(Compute Cores)** (Impact: 48.9)
  * `infer_node` **(Many-Argument Workhorses)** (Impact: 48.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 185 instances
* *State Mutation (weighted view):* 568
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 204`, Structural Keywords (return/def/void/export) `structural_boundaries: 230`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 198`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.699
  * `Betweenness (structural):` 0.00459 | `Closeness (structural):` 0.153239
  * `Imports (Out-Degree: 24):` copy, itertools, jedi, jedi.inference, jedi.inference.base_value, jedi.inference.cache, jedi.inference.compiled.access, jedi.inference.context...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `jedi/api/completion.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.202)
- **Top Global Matches:** file_cluster_6: 7.202, file_cluster_4: 8.855, file_cluster_12: 15.665
- **Magnitude:** 874.2 | **LOC:** 697 | **CtrlFlow:** 35.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **21**; blast radius 3.003; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.3%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `search_in_module` **(Many-Argument Workhorses)** (Impact: 68.4)
  * `_complete_python` **(Many-Argument Workhorses)** (Impact: 62.5)
    * *Intent:* """ Analyzes the current context of a completion and decides what to return. Technically this works ...
  * `_extract_string_while_in_string` **(Stateful Encapsulated Methods)** (Impact: 38.7)
  * `filter_names` **(Many-Argument Workhorses)** (Impact: 32.6)
  * `_complete_getattr` **(Many-Argument Workhorses)** (Impact: 30.8)
    * *Intent:* """ A heuristic to make completion for proxy objects work. This is not intended to work in all cases...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 126 instances
* *State Mutation (weighted view):* 408
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 135`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 156`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.003
  * `Betweenness (structural):` 0.003025 | `Closeness (structural):` 0.080271
  * `Imports (Out-Degree: 19):` inspect, jedi, jedi.api, jedi.api.file_name, jedi.api.strings, jedi.inference, jedi.inference.base_value, jedi.inference.context...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `jedi/plugins/stdlib.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.45)
- **Top Global Matches:** file_cluster_16: 6.45, file_cluster_15: 6.668, file_cluster_12: 7.141
- **Magnitude:** 775.7 | **LOC:** 917 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 2.14; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.3%), Complexity Load (formerly Cognitive Load) (66.3%)
- **Documentation Coverage:** 95.3846% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `collections_namedtuple` **(Many-Argument Workhorses)** (Impact: 26.8)
    * *Intent:* """ Implementation of the namedtuple function. This has to be done by processing the namedtuple clas...
  * `builtins_isinstance` **(Many-Argument Workhorses)** (Impact: 26.5)
  * `_dataclass_transform` **(Many-Argument Workhorses)** (Impact: 23.1)
    * *Intent:* """ Decorator entry points for dataclass_transform. 1. dataclass-like decorator instantiation from a...
  * `wrapper` **(Defensive Guards)** (Impact: 18.8)
  * `argument_clinic` **(Many-Argument Workhorses)** (Impact: 17.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 78 instances
* *Api Near Db Sink:* 3 instances
* *State Mutation (weighted view):* 261
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 105`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 60`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.14
  * `Betweenness (structural):` 0.000435 | `Closeness (structural):` 0.052915
  * `Imports (Out-Degree: 19):` jedi, jedi.inference, jedi.inference.arguments, jedi.inference.base_value, jedi.inference.filters, jedi.inference.helpers, jedi.inference.lazy_value, jedi.inference.names...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `jedi/inference/names.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.206)
- **Top Global Matches:** file_cluster_15: 7.206, file_cluster_16: 7.656, file_cluster_12: 7.687
- **Magnitude:** 679.98 | **LOC:** 674 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **28** in-repo importer(s); it depends on **19**; blast radius 15.58; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (93.7%), Complexity Load (formerly Cognitive Load) (84.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 95.6522% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `goto` **(Compute Cores)** (Impact: 45.9)
  * `get_kind` **(Compute Cores)** (Impact: 18.3)
  * `assignment_indexes` **(Compute Cores)** (Impact: 14.7)
    * *Intent:* """ Returns an array of tuple(int, node) of the indexes that are used in tuple assignments. For exam...
  * `get_qualified_names` **(Compute Cores)** (Impact: 14.6)
  * `py__doc__` **(Compute Cores)** (Impact: 12.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 88 instances
* *State Mutation (weighted view):* 292
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 273`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 116`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 75`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.58
  * `Betweenness (structural):` 0.008826 | `Closeness (structural):` 0.15101
  * `Imports (Out-Degree: 17):` abc, inspect, jedi.cache, jedi.inference, jedi.inference.base_value, jedi.inference.cache, jedi.inference.dynamic_params, jedi.inference.gradual.annotation...
  * `Imported By (In-Degree: 28):` (Excluded from Brief to save tokens)

### `jedi/api/helpers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.594)
- **Top Global Matches:** file_cluster_4: 5.594, file_cluster_6: 9.239, file_cluster_16: 12.065
- **Magnitude:** 654.54 | **LOC:** 523 | **CtrlFlow:** 40.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **14**; blast radius 4.536; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.7%), Complexity Load (formerly Cognitive Load) (72.2%)
- **Documentation Coverage:** 87.2727% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_iter_arguments` **(Compute Cores)** (Impact: 56.9)
  * `calculate_index` **(Compute Cores)** (Impact: 51.0)
  * `get_signature_details` **(Compute Cores)** (Impact: 32.1)
  * `_get_code_for_stack` **(Stateful Encapsulated Methods)** (Impact: 27.9)
    * *Intent:* # It might happen that we're on whitespace or on a comment. This means # that we would not get the r...
  * `get_module_names` **(Many-Argument Workhorses)** (Impact: 21.4)
    * *Intent:* """ Returns a dictionary with name parts as keys and their call paths as values. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 76 instances
* *State Mutation (weighted view):* 242
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 90`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.536
  * `Betweenness (structural):` 0.000631 | `Closeness (structural):` 0.124708
  * `Imports (Out-Degree: 7):` collections, functools, inspect, itertools, jedi.cache, jedi.inference.base_value, jedi.inference.compiled, jedi.inference.helpers...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `jedi/api/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.647)
- **Top Global Matches:** file_cluster_16: 7.647, file_cluster_15: 7.823, file_cluster_9: 8.088
- **Magnitude:** 632.38 | **LOC:** 799 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **41** in-repo importer(s); it depends on **27**; blast radius 22.611; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (58.7%)
- **Documentation Coverage:** 37.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `help` **(Compute Cores)** (Impact: 28.1)
    * *Intent:* """ Used to display a help window to users. Uses :meth:`.Script.goto` and returns additional definit...
  * `goto` **(Many-Argument Workhorses)** (Impact: 28.0)
  * `infer` **(Many-Argument Workhorses)** (Impact: 24.2)
    * *Intent:* """ Return the definitions of under the cursor. It is basically a wrapper around Jedi's type inferen...
  * `get_context` **(Many-Argument Workhorses)** (Impact: 23.9)
    * *Intent:* """ Returns the scope context under the cursor. This basically means the function, class or module w...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 21.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 93 instances
* *State Mutation (weighted view):* 296
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 110`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 22`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 20`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.611
  * `Betweenness (structural):` 0.025315 | `Closeness (structural):` 0.121212
  * `Imports (Out-Degree: 30):` jedi, jedi.api, jedi.api.completion, jedi.api.environment, jedi.api.errors, jedi.api.helpers, jedi.api.keywords, jedi.api.project...
  * `Imported By (In-Degree: 41):` (Excluded from Brief to save tokens)

### `test/test_api/test_interpreter.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.806)
- **Top Global Matches:** file_cluster_12: 6.806, file_cluster_7: 8.249, file_cluster_5: 8.59
- **Magnitude:** 630.4 | **LOC:** 862 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 1.397; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (61.2%), Complexity Load (formerly Cognitive Load) (41.4%), Concurrency Surface (formerly Concurrency) (22.6%), Connectivity (formerly Api Exposure) (13.3%)
- **Documentation Coverage:** 93.2961% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_dict_completion` **(Defensive Guards)** (Impact: 16.9)
  * `test__getattr__completions` **(Compute Cores)** (Impact: 13.6)
  * `test_dir_magic_method` **(Defensive Guards)** (Impact: 12.7)
  * `_assert_interpreter_complete` **(Stateful Encapsulated Methods)** (Impact: 10.2)
  * `test_custom__getitem__` **(Annotated & Test Methods)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 61 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 267
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 251`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 89`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 145`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 56`
* *Architecture:* Public / Exported Surface `api: 98`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Documentation Blocks `doc: 6`, Test Assertions `test: 67`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.397
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` collections, datetime, functools, importlib, jedi, jedi.inference.compiled, jedi.settings, keyword...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jedi/inference/imports.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.617)
- **Top Global Matches:** file_cluster_4: 6.617, file_cluster_16: 8.697, file_cluster_12: 8.929
- **Magnitude:** 589.38 | **LOC:** 592 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **17**; blast radius 6.643; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (58.7%)
- **Documentation Coverage:** 70.5882% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `completion_names` **(Many-Argument Workhorses)** (Impact: 36.4)
    * *Intent:* """ :param only_modules: Indicates wheter it's possible to import a definition that is not defined i...
  * `import_module` **(Many-Argument Workhorses)** (Impact: 34.3)
    * *Intent:* """ This method is very similar to importlib's `_gcd_import`. """
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 32.8)
    * *Intent:* """ An implementation similar to ``__import__``. Use `follow` to actually follow the imports. *level...
  * `import_module_by_names` **(Many-Argument Workhorses)** (Impact: 23.4)
  * `load_module_from_path` **(Many-Argument Workhorses)** (Impact: 20.1)
    * *Intent:* """ This should pretty much only be used for get_modules_containing_name. It's here to ensure that a...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 91 instances
* *State Mutation (weighted view):* 288
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 106`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.643
  * `Betweenness (structural):` 0.004409 | `Closeness (structural):` 0.156709
  * `Imports (Out-Degree: 20):` jedi, jedi.file_io, jedi.inference, jedi.inference.base_value, jedi.inference.cache, jedi.inference.compiled.subprocess.functions, jedi.inference.gradual.conversion, jedi.inference.gradual.typeshed...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `jedi/inference/compiled/value.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.622)
- **Top Global Matches:** file_cluster_12: 6.622, file_cluster_15: 7.091, file_cluster_16: 7.446
- **Magnitude:** 568.02 | **LOC:** 627 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **20**; blast radius 16.236; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.4%), Connectivity (formerly Api Exposure) (71.6%)
- **Documentation Coverage:** 97.1223% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get` **(Stateful Encapsulated Methods)** (Impact: 28.2)
    * *Intent:* """ To remove quite a few access calls we introduced the callback here. """
  * `_parse_function_doc` **(Stateful Encapsulated Methods)** (Impact: 21.3)
    * *Intent:* """ Takes a function and returns the params and return value as a tuple. This is nothing more than a...
  * `execute_annotation` **(Compute Cores)** (Impact: 10.9)
  * `get_param_names` **(Defensive Guards)** (Impact: 10.7)
  * `py__call__` **(Defensive Guards)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 59 instances
* *State Mutation (weighted view):* 209
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 227`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 78`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 91`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 65`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.236
  * `Betweenness (structural):` 0.003805 | `Closeness (structural):` 0.139824
  * `Imports (Out-Degree: 17):` functools, inspect, jedi, jedi.cache, jedi.inference, jedi.inference.base_value, jedi.inference.cache, jedi.inference.compiled...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `jedi/api/refactoring/extract.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.745)
- **Top Global Matches:** file_cluster_4: 6.745, file_cluster_6: 8.935, file_cluster_16: 12.509
- **Magnitude:** 548.84 | **LOC:** 387 | **CtrlFlow:** 37.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 2.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.7%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `extract_function` **(Many-Argument Workhorses)** (Impact: 67.7)
  * `_find_nodes` **(Many-Argument Workhorses)** (Impact: 36.6)
    * *Intent:* """ Looks up a module and tries to find the appropriate amount of nodes that are in there. """
  * `_remove_unwanted_expression_nodes` **(Stateful Encapsulated Methods)** (Impact: 27.7)
    * *Intent:* """ This function makes it so for `1 * 2 + 3` you can extract `2 + 3`, even though it is not part of...
  * `_replace` **(Many-Argument Workhorses)** (Impact: 25.4)
  * `_find_inputs_and_outputs` **(Stateful Encapsulated Methods)** (Impact: 16.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 88 instances
* *State Mutation (weighted view):* 275
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 99`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.017
  * `Betweenness (structural):` 0.000492 | `Closeness (structural):` 0.074611
  * `Imports (Out-Degree: 5):` jedi, jedi.api.exceptions, jedi.api.refactoring, jedi.common, jedi.parser_utils, parso, textwrap
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/run.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.167)
- **Top Global Matches:** file_cluster_12: 7.167, file_cluster_4: 8.303, file_cluster_15: 9.438
- **Magnitude:** 545.7 | **LOC:** 545 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **22**; blast radius 1.753; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (85.5%), Connectivity (formerly Api Exposure) (52.2%), Complexity Load (formerly Cognitive Load) (34.3%), Dead Code Surface (formerly Dead Code) (5.5%)
- **Documentation Coverage:** 95.9184% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `collect_file_tests` **(Many-Argument Workhorses)** (Impact: 40.5)
  * `run_get_references` **(Many-Argument Workhorses)** (Impact: 21.4)
  * `collect_dir_tests` **(Defensive Guards)** (Impact: 21.3)
  * `run_inference` **(Type Conversions)** (Impact: 17.9)
  * `definition` **(Type Conversions)** (Impact: 11.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 97 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 318
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 74`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 124`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 24`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 3`, Test Assertions `test: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.753
  * `Betweenness (structural):` 0.000736 | `Closeness (structural):` 0.005865
  * `Imports (Out-Degree: 10):` _pytest.outcomes, ast, docopt, functools, io, jedi, jedi.api.classes, jedi.api.completion...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `jedi/inference/value/instance.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.007)
- **Top Global Matches:** file_cluster_15: 6.007, file_cluster_16: 6.153, file_cluster_13: 7.523
- **Magnitude:** 544.62 | **LOC:** 609 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **16**; blast radius 6.177; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.5%)
- **Documentation Coverage:** 97.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_filters` **(Defensive Guards)** (Impact: 17.1)
  * `py__simple_getitem__` **(Compute Cores)** (Impact: 16.7)
  * `_filter_self_names` **(Stateful Encapsulated Methods)** (Impact: 14.4)
  * `py__get__` **(Compute Cores)** (Impact: 12.9)
    * *Intent:* """ obj may be None. """
  * `get_key_values` **(Compute Cores)** (Impact: 12.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 216`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* State Mutation `state_mutation: 70`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 73`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.177
  * `Betweenness (structural):` 0.000785 | `Closeness (structural):` 0.129775
  * `Imports (Out-Degree: 17):` abc, jedi, jedi.inference, jedi.inference.arguments, jedi.inference.base_value, jedi.inference.cache, jedi.inference.compiled.value, jedi.inference.filters...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `jedi/inference/value/iterable.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.85)
- **Top Global Matches:** file_cluster_16: 6.85, file_cluster_15: 7.228, file_cluster_12: 7.369
- **Magnitude:** 540.92 | **LOC:** 648 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **12**; blast radius 7.566; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (78.3%), Complexity Load (formerly Cognitive Load) (68.2%)
- **Documentation Coverage:** 87.1795% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_tree_entries` **(Compute Cores)** (Impact: 27.7)
  * `unpack_tuple_to_dict` **(Many-Argument Workhorses)** (Impact: 25.8)
    * *Intent:* """ Unpacking tuple assignments in for statements and expr_stmts. """
  * `comprehension_from_atom` **(Many-Argument Workhorses)** (Impact: 17.7)
  * `_nested` **(Stateful Encapsulated Methods)** (Impact: 11.4)
  * `py__iter__` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* """ While values returns the possible values for any array field, this function returns the value fo...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 77`, Structural Keywords (return/def/void/export) `structural_boundaries: 238`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 94`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 57`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.566
  * `Betweenness (structural):` 0.002258 | `Closeness (structural):` 0.151562
  * `Imports (Out-Degree: 14):` jedi.inference, jedi.inference.base_value, jedi.inference.cache, jedi.inference.context, jedi.inference.filters, jedi.inference.gradual.base, jedi.inference.gradual.generics, jedi.inference.helpers...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `jedi/inference/value/function.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.538)
- **Top Global Matches:** file_cluster_15: 6.538, file_cluster_16: 6.89, file_cluster_12: 7.38
- **Magnitude:** 510.32 | **LOC:** 460 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **16**; blast radius 4.943; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Complexity Load (formerly Cognitive Load) (90.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 97.6744% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_yield_lazy_values` **(Compute Cores)** (Impact: 33.4)
    * *Intent:* # TODO: if is_async, wrap yield statements in Awaitable/async_generator_asend for_parents = [(y, y.s...
  * `_find_overload_functions` **(Stateful Encapsulated Methods)** (Impact: 28.0)
  * `get_return_values` **(Compute Cores)** (Impact: 24.5)
  * `infer` **(Compute Cores)** (Impact: 15.8)
    * *Intent:* """ Created to be used by inheritance. """
  * `from_context` **(Many-Argument Workhorses)** (Impact: 15.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 62 instances
* *State Mutation (weighted view):* 204
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 80`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 48`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.943
  * `Betweenness (structural):` 0.002457 | `Closeness (structural):` 0.125842
  * `Imports (Out-Degree: 20):` jedi, jedi.inference, jedi.inference.base_value, jedi.inference.cache, jedi.inference.context, jedi.inference.filters, jedi.inference.gradual.annotation, jedi.inference.gradual.base...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `jedi/inference/value/klass.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.782)
- **Top Global Matches:** file_cluster_12: 6.782, file_cluster_16: 7.967, file_cluster_15: 8.038
- **Magnitude:** 498.2 | **LOC:** 695 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **24**; blast radius 6.486; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.5%), Connectivity (formerly Api Exposure) (60.6%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_filters` **(Many-Argument Workhorses)** (Impact: 26.1)
  * `_get_dataclass_transform_signatures` **(Stateful Encapsulated Methods)** (Impact: 22.5)
    * *Intent:* """ Returns: A non-empty list if the class has dataclass semantics else an empty list. The dataclass...
  * `get_metaclasses` **(Compute Cores)** (Impact: 17.8)
  * `get_dataclass_param_names` **(Compute Cores)** (Impact: 13.1)
    * *Intent:* """ ``cls`` is a :class:`ClassMixin`. The type is only documented as mypy would complain that some f...
  * `is_typeddict` **(Defensive Guards)** (Impact: 12.7)
    * *Intent:* # TODO Do a proper mro resolution. Currently we are just listing # classes. However, it's a complica...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 169
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 195`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 63`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 43`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.486
  * `Betweenness (structural):` 0.004039 | `Closeness (structural):` 0.150463
  * `Imports (Out-Degree: 22):` __future__, inspect, jedi, jedi.inference, jedi.inference.arguments, jedi.inference.base_value, jedi.inference.cache, jedi.inference.compiled...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `jedi/inference/context.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.972)
- **Top Global Matches:** file_cluster_12: 6.972, file_cluster_15: 7.886, file_cluster_4: 8.579
- **Magnitude:** 488.36 | **LOC:** 499 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **14**; blast radius 6.895; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Connectivity (formerly Api Exposure) (99.7%), Mutation Surface (formerly State Flux) (85.0%), Complexity Load (formerly Cognitive Load) (80.9%)
- **Documentation Coverage:** 96.748% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `py__getattribute__` **(Many-Argument Workhorses)** (Impact: 51.5)
  * `create_context` **(Compute Cores)** (Impact: 29.6)
  * `_check_for_additional_knowledge` **(Stateful Encapsulated Methods)** (Impact: 21.1)
  * `_get_global_filters_for_name` **(Stateful Encapsulated Methods)** (Impact: 16.9)
    * *Intent:* # For functions and classes the defaults don't belong to the # function and get inferred in the valu...
  * `parent_scope` **(Compute Cores)** (Impact: 12.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 146
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 197`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 56`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* Public / Exported Surface `api: 68`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.895
  * `Betweenness (structural):` 0.001652 | `Closeness (structural):` 0.13353
  * `Imports (Out-Degree: 13):` abc, contextlib, jedi, jedi.inference, jedi.inference.base_value, jedi.inference.filters, jedi.inference.finder, jedi.inference.names...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `jedi/inference/base_value.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.123)
- **Top Global Matches:** file_cluster_12: 6.123, file_cluster_15: 6.59, file_cluster_16: 7.501
- **Magnitude:** 480.5 | **LOC:** 559 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **47** in-repo importer(s); it depends on **17**; blast radius 34.328; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.1%)
- **Documentation Coverage:** 94.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `py__getattribute__` **(Many-Argument Workhorses)** (Impact: 23.0)
  * `get_type_hint` **(Compute Cores)** (Impact: 14.8)
  * `_getitem` **(Stateful Encapsulated Methods)** (Impact: 11.2)
    * *Intent:* # The actual getitem call. result = NO_VALUES unused_values = set() for index_value in index_values:...
  * `iterate` **(Compute Cores)** (Impact: 10.3)
  * `from_sets` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* """ Used to work with an iterable of set. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *Api Near Db Sink:* 3 instances
* *State Mutation (weighted view):* 113
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 240`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 47`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 79`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 8`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 34.328
  * `Betweenness (structural):` 0.007528 | `Closeness (structural):` 0.189625
  * `Imports (Out-Degree: 15):` functools, itertools, jedi, jedi.cache, jedi.inference, jedi.inference.arguments, jedi.inference.cache, jedi.inference.compiled...
  * `Imported By (In-Degree: 47):` (Excluded from Brief to save tokens)

### `jedi/api/classes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.926)
- **Top Global Matches:** file_cluster_15: 6.926, file_cluster_16: 6.997, file_cluster_12: 7.195
- **Magnitude:** 467.8 | **LOC:** 894 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **14**; blast radius 5.711; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (58.7%)
- **Documentation Coverage:** 27.8351% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `docstring` **(Many-Argument Workhorses)** (Impact: 16.1)
  * `infer` **(Many-Argument Workhorses)** (Impact: 15.7)
    * *Intent:* """ Like :meth:`.Script.infer`, it can be useful to understand which type the current name has. Retu...
  * `type` **(Compute Cores)** (Impact: 14.8)
    * *Intent:* """ The type of the definition. Here is an example of the value of this attribute. Let's consider th...
  * `_get_signatures` **(Stateful Encapsulated Methods)** (Impact: 14.7)
  * `goto` **(Many-Argument Workhorses)** (Impact: 13.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 151
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 196`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 61`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 43`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.711
  * `Betweenness (structural):` 0.003333 | `Closeness (structural):` 0.146225
  * `Imports (Out-Degree: 12):` jedi, jedi.api, jedi.api.helpers, jedi.api.keywords, jedi.cache, jedi.inference.base_value, jedi.inference.compiled.mixed, jedi.inference.gradual.conversion...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `jedi/inference/gradual/annotation.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.933)
- **Top Global Matches:** file_cluster_12: 5.933, file_cluster_15: 8.562, file_cluster_16: 8.869
- **Magnitude:** 433.86 | **LOC:** 475 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **12**; blast radius 5.994; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.7%), Complexity Load (formerly Cognitive Load) (52.9%)
- **Documentation Coverage:** 71.0526% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_infer_param` **(Stateful Encapsulated Methods)** (Impact: 19.7)
    * *Intent:* """ Infers the type of a function parameter, using type annotations. """
  * `_find_type_from_comment_hint` **(Stateful Encapsulated Methods)** (Impact: 19.0)
  * `infer_return_types` **(Compute Cores)** (Impact: 14.1)
    * *Intent:* """ Infers the type of a function's return value, according to type annotations. """
  * `infer_type_vars_for_execution` **(Many-Argument Workhorses)** (Impact: 11.8)
    * *Intent:* """ Some functions use type vars that are not defined by the class, but rather only defined in the f...
  * `infer_param` **(Compute Cores)** (Impact: 11.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 68 instances
* *State Mutation (weighted view):* 212
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 76`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.994
  * `Betweenness (structural):` 0.001221 | `Closeness (structural):` 0.129775
  * `Imports (Out-Degree: 11):` inspect, jedi, jedi.inference.base_value, jedi.inference.cache, jedi.inference.compiled, jedi.inference.gradual.base, jedi.inference.gradual.generics, jedi.inference.gradual.type_var...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `jedi/inference/compiled/access.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.903)
- **Top Global Matches:** file_cluster_12: 5.903, file_cluster_5: 8.666, file_cluster_7: 8.709
- **Magnitude:** 427.7 | **LOC:** 563 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **12**; blast radius 3.974; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.5%), Connectivity (formerly Api Exposure) (69.4%), Guard Balance (formerly Safety Score) (58.6%)
- **Documentation Coverage:** 96.1538% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getattr_paths` **(Defensive Guards)** (Impact: 20.2)
  * `is_allowed_getattr` **(Defensive Guards)** (Impact: 15.6)
    * *Intent:* # TODO this API is ugly. try: attr, is_get_descriptor = getattr_static(self._obj, name) except Attri...
  * `py__getitem__all_values` **(Defensive Guards)** (Impact: 12.3)
  * `get_api_type` **(Compute Cores)** (Impact: 10.4)
  * `_get_objects_path` **(Defensive Guards)** (Impact: 10.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 138
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 187`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 62`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.974
  * `Betweenness (structural):` 0.002087 | `Closeness (structural):` 0.121287
  * `Imports (Out-Degree: 2):` builtins, collections, inspect, jedi.inference.compiled.getattr_static, operator, pathlib, re, sys...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `jedi/inference/references.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.182)
- **Top Global Matches:** file_cluster_4: 6.182, file_cluster_16: 9.525, file_cluster_12: 10.17
- **Magnitude:** 384.08 | **LOC:** 320 | **CtrlFlow:** 34.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 3.077; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.6%), Complexity Load (formerly Cognitive Load) (69.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_references` **(Many-Argument Workhorses)** (Impact: 46.6)
  * `recurse_find_python_folders_and_files` **(Compute Cores)** (Impact: 20.7)
  * `_find_python_files_in_sys_path` **(Stateful Encapsulated Methods)** (Impact: 18.3)
  * `search_in_file_ios` **(Many-Argument Workhorses)** (Impact: 15.7)
  * `gitignored_paths` **(Type Conversions)** (Impact: 14.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 68`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 8`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.077
  * `Betweenness (structural):` 0.000441 | `Closeness (structural):` 0.121072
  * `Imports (Out-Degree: 6):` jedi.debug, jedi.file_io, jedi.inference.filters, jedi.inference.gradual.conversion, jedi.inference.imports, jedi.inference.names, os, parso...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `jedi/parser_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.552)
- **Top Global Matches:** file_cluster_4: 6.552, file_cluster_12: 8.027, file_cluster_15: 8.869
- **Magnitude:** 369.1 | **LOC:** 346 | **CtrlFlow:** 34.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **8**; blast radius 15.226; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.1%), Connectivity (formerly Api Exposure) (66.3%)
- **Documentation Coverage:** 43.5897% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_parent_scope` **(Compute Cores)** (Impact: 29.2)
    * *Intent:* """ Returns the underlying scope. """
  * `get_executable_nodes` **(Defensive Guards)** (Impact: 27.7)
    * *Intent:* """ For static analysis. """
  * `get_signature` **(Many-Argument Workhorses)** (Impact: 23.6)
  * `get_following_comment_same_line` **(Defensive Guards)** (Impact: 12.8)
    * *Intent:* """ returns (as string) any comment that appears on the same line, after the node, including the # "...
  * `expr_is_dotted` **(Compute Cores)** (Impact: 12.2)
    * *Intent:* """ Checks if a path looks like `name` or `name.foo.bar` and not `name()`. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 170
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 60`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 15.226
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.176689
  * `Imports (Out-Degree: 0):` ast, inspect, parso, parso.cache, parso.python, re, textwrap, weakref
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `jedi/api/project.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.665)
- **Top Global Matches:** file_cluster_12: 6.665, file_cluster_5: 9.193, file_cluster_7: 9.464
- **Magnitude:** 368.92 | **LOC:** 449 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **13**; blast radius 12.788; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.8%), Complexity Load (formerly Cognitive Load) (35.5%)
- **Documentation Coverage:** 43.2432% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_search_func` **(Many-Argument Workhorses)** (Impact: 33.2)
    * *Intent:* # Using a Script is they easiest way to get an empty module context. from jedi import Script s = Scr...
  * `_get_sys_path` **(Many-Argument Workhorses)** (Impact: 29.1)
    * *Intent:* """ Keep this method private for all users of jedi. However internally this one is used like a publi...
  * `get_default_project` **(Defensive Guards)** (Impact: 20.9)
    * *Intent:* """ If a project is not defined by the user, Jedi tries to define a project by itself as well as pos...
  * `wrapper` **(Compute Cores)** (Impact: 12.8)
  * `_try_to_skip_duplicates` **(Stateful Encapsulated Methods)** (Impact: 10.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 72`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 13`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.788
  * `Betweenness (structural):` 0.006101 | `Closeness (structural):` 0.095532
  * `Imports (Out-Degree: 13):` itertools, jedi, jedi.api.completion, jedi.api.environment, jedi.api.exceptions, jedi.api.helpers, jedi.file_io, jedi.inference.cache...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `test/test_api/test_classes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.345)
- **Top Global Matches:** file_cluster_15: 7.345, file_cluster_13: 7.413, file_cluster_16: 7.664
- **Magnitude:** 346.8 | **LOC:** 666 | **CtrlFlow:** 7.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.397; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (33.2%), Complexity Load (formerly Cognitive Load) (20.5%), Connectivity (formerly Api Exposure) (11.2%)
- **Documentation Coverage:** 85.5422% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_type` **(Defensive Guards)** (Impact: 9.1)
  * `test_inheritance_module_path` **(Defensive Guards)** (Impact: 7.9)
  * `test_definition_start_end_position` **(Defensive Guards)** (Impact: 7.7)
    * *Intent:* '''Tests for definition_start_position and definition_end_position'''
  * `test_functions_should_have_params` **(Defensive Guards)** (Impact: 7.5)
  * `test_class_types` **(Defensive Guards)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *Api Near Db Sink:* 1 instances
* *State Mutation (weighted view):* 151
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 95`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* Public / Exported Surface `api: 41`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 134`, Documentation Blocks `doc: 8`, Test Assertions `test: 47`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.397
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` ..helpers, inspect, jedi, jedi.inference.compiled, pytest, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jedi/inference/gradual/typeshed.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.396)
- **Top Global Matches:** file_cluster_4: 8.396, file_cluster_12: 11.006, file_cluster_6: 12.319
- **Magnitude:** 344.22 | **LOC:** 311 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **12**; blast radius 4.93; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.2%), Complexity Load (formerly Cognitive Load) (63.9%)
- **Documentation Coverage:** 89.4737% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_try_to_load_stub` **(Many-Argument Workhorses)** (Impact: 60.8)
  * `wrapper` **(Many-Argument Workhorses)** (Impact: 30.9)
  * `_load_from_typeshed` **(Stateful Encapsulated Methods)** (Impact: 21.5)
  * `import_module_decorator` **(Compute Cores)** (Impact: 18.7)
  * `_create_stub_map` **(Stateful Encapsulated Methods)** (Impact: 11.0)
    * *Intent:* """ Create a mapping of an importable name in Python to a stub file. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 146
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 54`, TODO / Stub Markers `planned_debt: 10`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 6`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.93
  * `Betweenness (structural):` 0.00069 | `Closeness (structural):` 0.118651
  * `Imports (Out-Degree: 7):` collections, functools, jedi, jedi.file_io, jedi.inference.base_value, jedi.inference.gradual.stub_value, jedi.inference.value, jedi.parser_utils...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `test/completion/usages.py` (PYTHON) | Magnitude: 173.74 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Structural Keywords (return/def/void/export) (structural_boundaries: 75), Public / Exported Surface (api: 35), State Mutation (state_mutation: 34)
- `test/completion/goto.py` (PYTHON) | Magnitude: 58.86 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 55), Space Indentation (indent_spaces: 37), Calls & Signatures With Arguments (args: 16), Function Declarations (func_start: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `jedi/inference/gradual/utils.py` (PYTHON) | Magnitude: 33.78 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 9), State Mutation (state_mutation: 9), Variable Declarations (core_var_decl: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `test/test_inference/test_context.py` (PYTHON) | Magnitude: 12.3 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Defensive Checks (assert/try/guards) (safety: 7), State Mutation (state_mutation: 6)
- `test/completion/comprehensions.py` (PYTHON) | Magnitude: 101.44 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Branches & Conditionals (branch: 59), Comprehensions & Collection Pipelines (comprehensions: 39), State Mutation (state_mutation: 27), Variable Declarations (core_var_decl: 24)
- `test/completion/invalid.py` (PYTHON) | Magnitude: 171.46 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 41), Space Indentation (indent_spaces: 38), State Mutation (state_mutation: 17), Calls & Signatures With Arguments (args: 16)
- `test/test_api/test_classes.py` (PYTHON) | Magnitude: 346.8 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 369), Structural Keywords (return/def/void/export) (structural_boundaries: 234), Defensive Checks (assert/try/guards) (safety: 134), State Mutation (state_mutation: 95)
- `jedi/api/classes.py` (PYTHON) | Magnitude: 467.8 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 351), Structural Keywords (return/def/void/export) (structural_boundaries: 196), Branches & Conditionals (branch: 65), Variable Declarations (core_var_decl: 64)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `jedi/inference/gradual/generics.py` (PYTHON) | Magnitude: 71.7 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Calls & Signatures With Arguments (args: 19), Function Declarations (func_start: 17)
- `jedi/inference/dynamic_params.py` (PYTHON) | Magnitude: 225.4 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 122), Structural Keywords (return/def/void/export) (structural_boundaries: 61), State Mutation (state_mutation: 41), Variable Declarations (core_var_decl: 41)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `test/test_inference/test_fstring.py` (PYTHON) | Magnitude: 4.92 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), State Mutation (state_mutation: 2), Calls & Signatures With Arguments (args: 1)
- `docs/_static/custom_style.css` (CSS) | Magnitude: 0.71 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 4), Space Indentation (indent_spaces: 4), Class / Struct Declarations (class_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `test/completion/dynamic_arrays.py` (PYTHON) | Magnitude: 225.66 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: State Mutation (state_mutation: 94), Space Indentation (indent_spaces: 59), Variable Declarations (core_var_decl: 41), snake_case Names (design_snake_case: 41)
- `jedi/inference/compiled/getattr_static.py` (PYTHON) | Magnitude: 91.4 | Delta: **0.151** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Branches & Conditionals (branch: 17), Variable Declarations (core_var_decl: 13)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `jedi/inference/value/function.py` -> Churn: **100.0%** | Cog Load: 90.6225% | Debt: 11.0614%
- `jedi/api/completion.py` -> Churn: **58.68%** | Cog Load: 72.3105% | Debt: 8.3173%
- `jedi/inference/context.py` -> Churn: **58.68%** | Cog Load: 80.9128% | Debt: 99.9987%
- `jedi/inference/filters.py` -> Churn: **58.68%** | Cog Load: 57.0575% | Debt: 9.0799%
- `jedi/inference/finder.py` -> Churn: **58.68%** | Cog Load: 57.0588% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `jedi/inference/syntax_tree.py` -> **Dave Halter** (100.0% isolated ownership) | Magnitude: 1174.98
- `jedi/api/completion.py` -> **Dave Halter** (100.0% isolated ownership) | Magnitude: 874.2
- `jedi/inference/names.py` -> **Dave Halter** (100.0% isolated ownership) | Magnitude: 679.98
- `jedi/api/__init__.py` -> **Dave Halter** (100.0% isolated ownership) | Magnitude: 632.38
- `jedi/inference/imports.py` -> **Dave Halter** (100.0% isolated ownership) | Magnitude: 589.38

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `jedi/api/__init__.py` -> **Severity: 2.531** (Bridge: 0.0253 * Flux: 100.0%)
- `jedi/inference/names.py` -> **Severity: 0.883** (Bridge: 0.0088 * Flux: 100.0%)
- `jedi/inference/base_value.py` -> **Severity: 0.753** (Bridge: 0.0075 * Flux: 99.9925%)
- `jedi/api/project.py` -> **Severity: 0.61** (Bridge: 0.0061 * Flux: 100.0%)
- `jedi/inference/syntax_tree.py` -> **Severity: 0.459** (Bridge: 0.0046 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `jedi/debug.py` -> **Severity: 14.669** (Embedded: 0.1975 * Error Risk: 74.2691%)
- `jedi/parser_utils.py` -> **Severity: 13.8** (Embedded: 0.1767 * Error Risk: 78.1028%)
- `jedi/inference/helpers.py` -> **Severity: 13.471** (Embedded: 0.1709 * Error Risk: 78.8229%)
- `jedi/cache.py` -> **Severity: 12.797** (Embedded: 0.16 * Error Risk: 80.0%)
- `jedi/inference/cache.py` -> **Severity: 12.724** (Embedded: 0.162 * Error Risk: 78.5325%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `jedi/inference/base_value.py` -> **Severity: 3230.869** (Blast Radius: 34.328 * Doc Risk: 94.1176%)
- `jedi/debug.py` -> **Severity: 1756.948** (Blast Radius: 33.382 * Doc Risk: 52.6316%)
- `jedi/inference/compiled/value.py` -> **Severity: 1576.878** (Blast Radius: 16.236 * Doc Risk: 97.1223%)
- `jedi/inference/names.py` -> **Severity: 1490.261** (Blast Radius: 15.58 * Doc Risk: 95.6522%)
- `test/completion/import_tree/recurse_class1.py` -> **Severity: 1343.0** (Blast Radius: 13.43 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 136 literal sites + 9 sites through wrappers = 145

- `reraise_getitem_errors` (function, panics_and_aborts, primitive): 5 call sites in 2 files -- `jedi/inference/helpers.py`
- `raises` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `test/static_analysis/keywords.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 7849 call pairs -- scoped 44.6%, unique 0.0%, ambiguous 19.0%, external 36.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 7836 | 44.7% | 0.0% | 19.0% | 36.3% |
| shell | 11 | 0.0% | 0.0% | 0.0% | 100.0% |
| c | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 222 source files by call graph, 0 headers by include count, 120 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `jedi/inference/base_value.py` | 41 (+19 possible) | 181 | 172 |
| `jedi/debug.py` | 37 | 82 | 130 |
| `jedi/inference/context.py` | 25 (+17 possible) | 48 | 82 |
| `jedi/api/classes.py` | 24 (+6 possible) | 77 | 83 |
| `jedi/inference/cache.py` | 24 (+10 possible) | 0 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| parso | 30 | 39 | 0 |
| docopt | 4 | 4 | 0 |
| pkg_resources | 3 | 3 | 0 |
| colorama | 2 | 2 | 0 |
| not_existing | 2 | 2 | 0 |
| not_existing_import | 2 | 2 | 0 |
| numpydoc | 2 | 2 | 0 |
| UNDEFINED | 1 | 1 | 0 |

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
