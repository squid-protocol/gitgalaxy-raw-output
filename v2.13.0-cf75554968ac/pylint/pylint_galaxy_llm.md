# ARCHITECTURAL_BRIEF: pylint
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/pylint-dev/pylint.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 3180 analyzed artifact(s), 79737 LOC.
- **Load-bearing artifact:** `pylint/lint/__init__.py` -- 96 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pylint/lint/pylinter.py` -- pulls in 38 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pylint/checkers/variables.py` at magnitude 3181.02 (structural weight, not risk).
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
| Total Artifacts | 4020 |
| Analyzed Artifacts (Scanned) | 3180 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 840 |
| Total LOC | 79737 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 79.1% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5169 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0798 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 2.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.4959 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 46 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 2362 | 77369 | 74.3% |
| PLAINTEXT | 727 | 0 | 22.9% |
| JSON | 64 | 915 | 2.0% |
| YAML | 18 | 1343 | 0.6% |
| MARKDOWN | 5 | 0 | 0.2% |
| HTML | 2 | 70 | 0.1% |
| BATCH | 1 | 35 | 0.0% |
| DOCKERFILE | 1 | 5 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 1 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 3178 |
| cp1252 | cp1252-fallback | 1 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 69%, Parameter Forwarders Files 10%, Declarative / Non-Code 5%, Interface Declarations Files 3%, Large Core Modules (2) 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2448 | 77.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 732 | 23.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 840*

**Composition by Extension & Reason:**
- `.rst`: 327x Excluded (Unsupported Extension: '.rst')
- `.rc`: 265x Excluded (Unsupported Extension: '.rc'), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 92x Unsupported Format (.undeterminable), 11x Excluded (Unsupported Extension: '.false_positive'), 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 26x Excluded (Unsupported Extension: '.toml')
- `.mmd`: 23x Excluded (Unsupported Extension: '.mmd')
- `.dot`: 19x Excluded (Unsupported Extension: '.dot')
- `.puml`: 12x Excluded (Unsupported Extension: '.puml')
- `.ini`: 8x Excluded (Unsupported Extension: '.ini')
- `.py`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 311 LOC), 1x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.bugfix`: 7x Excluded (Unsupported Extension: '.bugfix')
- `.png`: 6x Excluded (Explicitly Denied Extension: '.png')
- `.cfg`: 6x Excluded (Unsupported Extension: '.cfg')
- `.txt`: 4x Excluded (Binary Format Detected), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.yaml`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.feature`: 3x Excluded (Unsupported Extension: '.feature')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 79.5 | 5.4 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 96.4 | 37.7 | 51.2 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 5.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.1 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 89.7 | 7.5 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 13.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 73.1 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 17.1 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.2 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 41.5 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 986 | 291 | 0 | `pylint/checkers/typecheck.py` |
| cleanup | 894 | 208 | 0 | `tests/test_self.py` |
| guards | 5685 | 549 | 2 | `pylint/checkers/variables.py` |
| danger | 3392 | 1094 | 2 | `tests/functional/u/use/use_implicit_booleaness_not_comparison.py` |
| concurrency | 797 | 184 | 0 | `tests/functional/c/consider/consider_using_with.py` |
| connectivity | 7740 | 1486 | 6 | `tests/functional/u/useless/useless_parent_delegation.py` |
| io | 687 | 172 | 0 | `tests/functional/u/unspecified_encoding_py38.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 77 | 20 | 0 | `tests/functional/c/consider/consider_using_with.py` |
| time | 33 | 14 | 0 | `tests/functional/n/no/no_member_if_statements.py` |
| serialization | 27 | 12 | 0 | `tests/reporters/unittest_json_reporter.py` |
| regex | 201 | 48 | 0 | `pylint/extensions/_check_docs_utils.py` |
| events | 179 | 52 | 0 | `tests/functional/s/string/string_log_formatting.py` |
| tests | 1856 | 166 | 0 | `tests/test_self.py` |
| docs | 4470 | 1099 | 3 | `pylint/checkers/utils.py` |
| debt | 2265 | 701 | 2 | `tests/functional/t/too/too_many_statements.py` |
| mutation | 26058 | 1406 | 16 | `pylint/checkers/variables.py` |
| dead_code | 3271 | 867 | 2 | `tests/test_self.py` |
| credential | 1 | 1 | 0 | `pylint/checkers/base/basic_checker.py` |
| threat | 17 | 12 | 0 | `tests/functional/u/unicode/unicode_bidi_commenting_out.py` |
| ml_ai | 21 | 15 | 0 | `tests/functional/s/shadowed_import.py` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/functional/u/unspecified_encoding_py38.py` (Hits: 70)
- `tests/functional/m/missing/missing_timeout.py` (Hits: 46)
- `tests/functional/c/consider/consider_using_with_open.py` (Hits: 42)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`pylint/lint/__init__.py`) — 96 inbound connections
2. **__init__.py** (`pylint/checkers/__init__.py`) — 92 inbound connections
3. **base_checker.py** (`pylint/checkers/base_checker.py`) — 86 inbound connections
4. **interfaces.py** (`pylint/interfaces.py`) — 73 inbound connections
5. **utils.py** (`pylint/checkers/utils.py`) — 64 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **pylinter.py** (`pylint/lint/pylinter.py`) — 38 outbound dependencies
2. **private_import.py** (`tests/functional/ext/private_import/private_import.py`) — 37 outbound dependencies
3. **test_self.py** (`tests/test_self.py`) — 33 outbound dependencies
4. **wrong_import_order.py** (`tests/functional/w/wrong_import_order.py`) — 27 outbound dependencies
5. **unittest_lint.py** (`tests/lint/unittest_lint.py`) — 27 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_is_variable_violation` **(Many-Argument Workhorses)** (@ `pylint/checkers/variables.py`) -> Impact: **172.7** | LOC: 154
- `_check_consumer` **(Many-Argument Workhorses)** (@ `pylint/checkers/variables.py`) -> Impact: **142.7** | LOC: 209
  * *Intent:* # pylint: disable = too-many-return-statements, too-many-branches
- `_check_is_unused` **(Many-Argument Workhorses)** (@ `pylint/checkers/variables.py`) -> Impact: **118.1** | LOC: 99
  * *Intent:* # pylint: disable = too-many-branches
- `visit_call` **(Many-Argument Workhorses)** (@ `pylint/checkers/typecheck.py`) -> Impact: **113.1** | LOC: 219
  * *Intent:* # pylint: disable = too-many-branches, too-many-locals, too-many-statements """Check that called functions/methods are inferred to callable objects, a...
- `_emit_no_member` **(Many-Argument Workhorses)** (@ `pylint/checkers/typecheck.py`) -> Impact: **97.8** | LOC: 103
- `visit_assignname` **(Many-Argument Workhorses)** (@ `pylint/checkers/base/name_checker/checker.py`) -> Impact: **92.4** | LOC: 151
- `_get_out_of_order_string` **(Many-Argument Workhorses)** (@ `pylint/checkers/imports.py`) -> Impact: **86.7** | LOC: 125
- `_loopvar_name` **(Many-Argument Workhorses)** (@ `pylint/checkers/variables.py`) -> Impact: **85.3** | LOC: 147
  * *Intent:* # pylint: disable-next=too-many-branches,too-many-statements # filter variables according to node's scope astmts = [s for s in node.lookup(node.name)[...
- `visit_binop` **(Many-Argument Workhorses)** (@ `pylint/checkers/strings.py`) -> Impact: **83.3** | LOC: 142
- `_add_one_message` **(Many-Argument Workhorses)** (@ `pylint/lint/pylinter.py`) -> Impact: **74.1** | LOC: 91

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pylint/checkers` | 33 | 13539.52 | 36.33% | 35.72% |
| `pylint/extensions` | 27 | 3094.42 | 33.97% | 53.94% |
| `pylint/checkers/refactoring` | 5 | 2419.08 | 42.65% | 7.55% |
| `pylint/checkers/classes` | 3 | 2034.02 | 31.63% | 2.92% |
| `pylint/pyreverse` | 13 | 2033.16 | 28.34% | 0.69% |
| `pylint/lint` | 10 | 1831.56 | 37.21% | 1.91% |
| `pylint/checkers/base` | 7 | 1714.6 | 33.83% | 5.39% |
| `tests` | 12 | 1580.08 | 12.87% | 0.0% |
| `tests/functional/u/used` | 49 | 1489.3 | 5.56% | 0.0% |
| `tests/functional/c/consider` | 35 | 1446.82 | 12.92% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `doc/data/messages/t/too-many-public-methods/good.py` -> **100.0%** Exposure
- `pylint/testutils/reporter_for_tests.py` -> **100.0%** Exposure
- `.github/ISSUE_TEMPLATE/BUG-REPORT.yml` -> **99.9758%** Exposure
- `doc/data/messages/c/contextmanager-generator-missing-cleanup/good.py` -> **99.9447%** Exposure
- `doc/data/messages/f/function-redefined/bad.py` -> **99.9447%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `doc/data/messages/t/too-complex/bad.py` -> **100.0%** Exposure
- `doc/data/messages/t/too-many-locals/bad.py` -> **100.0%** Exposure
- `doc/exts/pylint_extensions.py` -> **100.0%** Exposure
- `doc/exts/pylint_messages.py` -> **100.0%** Exposure
- `doc/exts/pylint_options.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/test_self.py` -> **91** Orphaned Functions | **0** Duplicates
- `tests/lint/unittest_lint.py` -> **54** Orphaned Functions | **0** Duplicates
- `tests/functional/i/inconsistent/inconsistent_returns.py` -> **45** Orphaned Functions | **3** Duplicates
- `tests/functional/t/too/too_many_positional_arguments.py` -> **40** Orphaned Functions | **0** Duplicates
- `tests/checkers/unittest_utils.py` -> **39** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3535` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pylint/checkers/variables.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.243)
- **Top Global Matches:** file_cluster_6: 6.243, file_cluster_8: 12.649, file_cluster_4: 12.876
- **Magnitude:** 3181.02 | **LOC:** 3532 | **CtrlFlow:** 33.4% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **22**; blast radius 0.249; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.2%), Complexity Load (formerly Cognitive Load) (59.2%)
- **Documentation Coverage:** 57.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_is_variable_violation` **(Many-Argument Workhorses)** (Impact: 172.7)
  * `_check_consumer` **(Many-Argument Workhorses)** (Impact: 142.7)
    * *Intent:* # pylint: disable = too-many-return-statements, too-many-branches
  * `_check_is_unused` **(Many-Argument Workhorses)** (Impact: 118.1)
    * *Intent:* # pylint: disable = too-many-branches
  * `_loopvar_name` **(Many-Argument Workhorses)** (Impact: 85.3)
    * *Intent:* # pylint: disable-next=too-many-branches,too-many-statements # filter variables according to node's ...
  * `_check_imports` **(Many-Argument Workhorses)** (Impact: 63.3)
    * *Intent:* # pylint: disable = too-many-branches
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 305 instances
* *State Mutation (weighted view):* 980
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 632`, Structural Keywords (return/def/void/export) `structural_boundaries: 481`, Calls & Signatures With Arguments `args: 113`, Function Declarations `func_start: 108`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 370`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 205`, Documentation Blocks `doc: 67`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.249
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.000315
  * `Imports (Out-Degree: 7):` __future__, astroid, astroid.exceptions, astroid.modutils, astroid.nodes, astroid.typing, collections, collections.abc...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pylint/checkers/classes/class_checker.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.818)
- **Top Global Matches:** file_cluster_6: 5.818, file_cluster_4: 11.406, file_cluster_8: 14.162
- **Magnitude:** 1787.4 | **LOC:** 2411 | **CtrlFlow:** 27.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **15**; blast radius 0.285; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.1%), Complexity Load (formerly Cognitive Load) (55.9%)
- **Documentation Coverage:** 61.5385% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_check_in_slots` **(Many-Argument Workhorses)** (Impact: 53.9)
    * *Intent:* """Check that the given AssignAttr node is defined in the class slots. """
  * `visit_functiondef` **(Defensive Guards)** (Impact: 51.4)
    * *Intent:* # pylint: disable = too-many-branches """Check method arguments, overriding."""
  * `_check_signature` **(Many-Argument Workhorses)** (Impact: 49.0)
  * `_different_parameters` **(Many-Argument Workhorses)** (Impact: 47.8)
  * `_check_protected_attribute_access` **(Many-Argument Workhorses)** (Impact: 46.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 196 instances
* *State Mutation (weighted view):* 612
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 406`, Structural Keywords (return/def/void/export) `structural_boundaries: 348`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 220`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 133`, Documentation Blocks `doc: 40`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.285
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.000315
  * `Imports (Out-Degree: 6):` __future__, astroid, astroid.exceptions, astroid.typing, collections, collections.abc, functools, itertools...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pylint/checkers/refactoring/refactoring_checker.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.667)
- **Top Global Matches:** file_cluster_4: 6.667, file_cluster_6: 10.824, file_cluster_12: 11.187
- **Magnitude:** 1774.88 | **LOC:** 2455 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 0.26; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.2%), Complexity Load (formerly Cognitive Load) (52.0%)
- **Documentation Coverage:** 73.9496% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_check_unnecessary_dict_index_lookup` **(Many-Argument Workhorses)** (Impact: 66.0)
  * `_check_unnecessary_comprehension` **(Many-Argument Workhorses)** (Impact: 64.4)
  * `_check_unnecessary_list_index_lookup` **(Many-Argument Workhorses)** (Impact: 57.0)
  * `_check_simplifiable_if` **(Many-Argument Workhorses)** (Impact: 39.9)
    * *Intent:* """Check if the given if node can be simplified. The if statement can be reduced to a boolean expres...
  * `_is_node_return_ended` **(Stateful Encapsulated Methods)** (Impact: 38.7)
    * *Intent:* """Check if the node ends with an explicit return statement. Args: node (nodes.NodeNG): node to be c...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 192 instances
* *State Mutation (weighted view):* 599
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 393`, Structural Keywords (return/def/void/export) `structural_boundaries: 351`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, State Mutation `state_mutation: 215`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 108`, Documentation Blocks `doc: 39`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.26
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000315
  * `Imports (Out-Degree: 6):` __future__, astroid, astroid.util, collections, collections.abc, copy, functools, itertools...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pylint/checkers/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.075)
- **Top Global Matches:** file_cluster_12: 8.075, file_cluster_4: 8.798, file_cluster_5: 9.158
- **Magnitude:** 1772.16 | **LOC:** 2352 | **CtrlFlow:** 31.7% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **64** in-repo importer(s); it depends on **19**; blast radius 7.293; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (89.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.8%)
- **Documentation Coverage:** 51.3834% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `defnode_in_scope` **(Defensive Guards)** (Impact: 54.3)
    * *Intent:* # pylint: disable = too-many-branches
  * `safe_infer` **(Defensive Guards)** (Impact: 38.9)
  * `parse_format_string` **(Compute Cores)** (Impact: 32.0)
  * `is_defined_before` **(Defensive Guards)** (Impact: 29.7)
    * *Intent:* """Check if the given variable node is defined before. Verify that the variable node is defined by a...
  * `unimplemented_abstract_methods` **(Defensive Guards)** (Impact: 25.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 162 instances
* *State Mutation (weighted view):* 530
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 410`, Structural Keywords (return/def/void/export) `structural_boundaries: 524`, Calls & Signatures With Arguments `args: 129`, Function Declarations `func_start: 129`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 206`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 113`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 189`, Documentation Blocks `doc: 87`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.293
  * `Betweenness (structural):` 0.00011 | `Closeness (structural):` 0.028889
  * `Imports (Out-Degree: 2):` __future__, _string, astroid, astroid.context, astroid.exceptions, astroid.helpers, astroid.nodes._base_nodes, astroid.typing...
  * `Imported By (In-Degree: 64):` (Excluded from Brief to save tokens)

### `pylint/checkers/typecheck.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.338)
- **Top Global Matches:** file_cluster_6: 6.338, file_cluster_4: 9.788, file_cluster_8: 16.204
- **Magnitude:** 1659.84 | **LOC:** 2356 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **23**; blast radius 0.446; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.0%), Complexity Load (formerly Cognitive Load) (57.5%)
- **Documentation Coverage:** 83.1858% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_call` **(Many-Argument Workhorses)** (Impact: 113.1)
    * *Intent:* # pylint: disable = too-many-branches, too-many-locals, too-many-statements """Check that called fun...
  * `_emit_no_member` **(Many-Argument Workhorses)** (Impact: 97.8)
  * `visit_attribute` **(Many-Argument Workhorses)** (Impact: 56.9)
    * *Intent:* # pylint: disable = too-many-branches, too-many-statements
  * `_check_invalid_slice_index` **(Defensive Guards)** (Impact: 43.1)
    * *Intent:* # Check the type of each part of the slice invalid_slices_nodes: list[nodes.NodeNG] = [] for index i...
  * `visit_with` **(Many-Argument Workhorses)** (Impact: 40.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 169 instances
* *State Mutation (weighted view):* 550
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 357`, Structural Keywords (return/def/void/export) `structural_boundaries: 321`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 212`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 149`, Documentation Blocks `doc: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.446
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.016781
  * `Imports (Out-Degree: 6):` __future__, astroid, astroid.context, astroid.exceptions, astroid.helpers, astroid.interpreter, astroid.modutils, astroid.nodes...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pylint/checkers/imports.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.04)
- **Top Global Matches:** file_cluster_4: 8.04, file_cluster_12: 10.391, file_cluster_5: 10.763
- **Magnitude:** 1045.6 | **LOC:** 1315 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **22**; blast radius 0.305; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.0%), Complexity Load (formerly Cognitive Load) (53.5%)
- **Documentation Coverage:** 58.9286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_out_of_order_string` **(Many-Argument Workhorses)** (Impact: 86.7)
  * `_get_first_import` **(Many-Argument Workhorses)** (Impact: 71.4)
  * `_check_imports_order` **(Many-Argument Workhorses)** (Impact: 54.0)
  * `_add_imported_module` **(Stateful Encapsulated Methods)** (Impact: 23.9)
    * *Intent:* """Notify an imported module, used to analyze dependencies."""
  * `_check_reimport` **(Stateful Encapsulated Methods)** (Impact: 21.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 133 instances
* *State Mutation (weighted view):* 428
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 189`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 162`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 26`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.305
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.001258
  * `Imports (Out-Degree: 12):` __future__, astroid, astroid.modutils, astroid.nodes._base_nodes, collections, collections.abc, copy, functools...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pylint/lint/pylinter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.124)
- **Top Global Matches:** file_cluster_12: 7.124, file_cluster_5: 7.565, file_cluster_4: 9.567
- **Magnitude:** 838.84 | **LOC:** 1382 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **52** in-repo importer(s); it depends on **38**; blast radius 5.174; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (64.6%)
- **Documentation Coverage:** 49.3976% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_add_one_message` **(Many-Argument Workhorses)** (Impact: 74.1)
  * `_discover_files` **(Stateful Encapsulated Methods)** (Impact: 24.3)
    * *Intent:* """Discover python modules and packages in sub-directory. Returns iterator of paths to discovered mo...
  * `set_current_module` **(Compute Cores)** (Impact: 18.9)
    * *Intent:* """Set the name of the currently analyzed module and init statistics for it. """
  * `check` **(Many-Argument Workhorses)** (Impact: 18.2)
    * *Intent:* """Main checking entry: check a list of files or modules from their name. files_or_modules is either...
  * `enable_fail_on_messages` **(Compute Cores)** (Impact: 17.1)
    * *Intent:* """Enable 'fail on' msgs. Convert values in config.fail_on (which might be msg category, msg id, or ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 96 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 343
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 138`, Structural Keywords (return/def/void/export) `structural_boundaries: 185`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 151`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 32`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 44`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.174
  * `Betweenness (structural):` 0.000527 | `Closeness (structural):` 0.032435
  * `Imports (Out-Degree: 30):` __future__, argparse, astroid, astroid.builder, astroid.modutils, collections, collections.abc, contextlib...
  * `Imported By (In-Degree: 52):` (Excluded from Brief to save tokens)

### `pylint/checkers/strings.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.159)
- **Top Global Matches:** file_cluster_4: 6.159, file_cluster_6: 9.887, file_cluster_12: 11.84
- **Magnitude:** 822.96 | **LOC:** 1102 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.411; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.1%), Complexity Load (formerly Cognitive Load) (60.4%)
- **Documentation Coverage:** 83.0189% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_binop` **(Many-Argument Workhorses)** (Impact: 83.3)
  * `_check_new_format` **(Many-Argument Workhorses)** (Impact: 66.2)
    * *Intent:* """Check the new string formatting."""
  * `_check_new_format_specifiers` **(Many-Argument Workhorses)** (Impact: 54.2)
    * *Intent:* # pylint: disable = too-many-statements
  * `check_for_consistent_string_delimiters` **(Compute Cores)** (Impact: 28.4)
  * `process_non_raw_string_token` **(Many-Argument Workhorses)** (Impact: 27.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 100 instances
* *State Mutation (weighted view):* 321
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 148`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 121`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.411
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.000315
  * `Imports (Out-Degree: 6):` __future__, astroid, astroid.typing, collections, collections.abc, pylint.checkers, pylint.checkers.utils, pylint.interfaces...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/test_self.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.73)
- **Top Global Matches:** file_cluster_15: 7.73, file_cluster_12: 7.79, file_cluster_13: 8.364
- **Magnitude:** 723.92 | **LOC:** 1728 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **33**; blast radius 0.235; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (39.6%), Complexity Load (formerly Cognitive Load) (17.4%), Connectivity (formerly Api Exposure) (11.3%)
- **Documentation Coverage:** 71.9388% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_runtest` **(Stateful Encapsulated Methods)** (Impact: 15.7)
  * `test_relative_imports` **(Many-Argument Workhorses)** (Impact: 8.3)
  * `test_help_msg` **(Many-Argument Workhorses)** (Impact: 7.6)
  * `test_wrong_import_position_when_others_disabled` **(Defensive Guards)** (Impact: 5.6)
  * `test_modify_sys_path` **(I/O & Config Routines)** (Impact: 5.5)
    * *Intent:* # pylint: disable = too-many-statements cwd = "/tmp/pytest-of-root/pytest-0/test_do_not_import_files...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 9 instances
* *Amplified Cascading Flux:* 37 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 328
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 307`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 102`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 12`, State Mutation `state_mutation: 254`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 91`
* *Architecture:* File & Network I/O `io: 24`, Public / Exported Surface `api: 97`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 92`, Documentation Blocks `doc: 35`, Test Assertions `test: 123`, Resource Cleanup (close/free/dispose) `cleanup: 56`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.235
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.000315
  * `Imports (Out-Degree: 13):` __future__, collections.abc, configparser, contextlib, copy, io, json, os...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pylint/checkers/base/basic_checker.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.89)
- **Top Global Matches:** file_cluster_4: 6.89, file_cluster_6: 8.533, file_cluster_12: 13.457
- **Magnitude:** 719.96 | **LOC:** 963 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **12**; blast radius 0.599; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.4%), Complexity Load (formerly Cognitive Load) (47.5%)
- **Documentation Coverage:** 40.3226% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_expr` **(Defensive Guards)** (Impact: 43.1)
    * *Intent:* """Check for various kind of statements without effect."""
  * `_check_reversed` **(Defensive Guards)** (Impact: 37.5)
    * *Intent:* """Check that the argument to `reversed` is a sequence."""
  * `visit_lambda` **(Compute Cores)** (Impact: 32.2)
    * *Intent:* """Check whether the lambda is suspicious."""
  * `_check_using_constant_test` **(Many-Argument Workhorses)** (Impact: 31.9)
  * `_check_self_assigning_variable` **(Stateful Encapsulated Methods)** (Impact: 29.8)
    * *Intent:* # Detect assigning to the same variable. scope = node.scope() scope_locals = scope.locals rhs_names ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 80 instances
* *State Mutation (weighted view):* 263
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 103`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 70`, Documentation Blocks `doc: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.599
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.002798
  * `Imports (Out-Degree: 9):` __future__, astroid, collections, collections.abc, itertools, pylint, pylint.checkers, pylint.interfaces...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `pylint/extensions/_check_docs_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.641)
- **Top Global Matches:** file_cluster_12: 8.641, file_cluster_4: 8.668, file_cluster_15: 9.486
- **Magnitude:** 682.94 | **LOC:** 942 | **CtrlFlow:** 22.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 0.465; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (76.5%), Connectivity (formerly Api Exposure) (54.0%), Complexity Load (formerly Cognitive Load) (51.7%)
- **Documentation Coverage:** 75.7895% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `possible_exc_types` **(Defensive Guards)** (Impact: 36.7)
    * *Intent:* """Gets all the possible raised exception types for the given raise node. .. note:: Caught exception...
  * `args_with_annotation` **(Compute Cores)** (Impact: 31.1)
  * `_parse_section` **(Stateful Encapsulated Methods)** (Impact: 19.2)
  * `match_param_docs` **(Compute Cores)** (Impact: 17.6)
    * *Intent:* """Matches parameter documentation section to parameter documentation rules."""
  * `_merge_annotations` **(Stateful Encapsulated Methods)** (Impact: 12.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 95 instances
* *State Mutation (weighted view):* 340
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 150`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.465
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.000629
  * `Imports (Out-Degree: 1):` __future__, astroid, astroid.util, collections.abc, itertools, pylint.checkers, re
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pylint/checkers/base/name_checker/checker.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.612)
- **Top Global Matches:** file_cluster_4: 6.612, file_cluster_6: 10.945, file_cluster_12: 11.13
- **Magnitude:** 630.8 | **LOC:** 810 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **18**; blast radius 0.39; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.2%), Complexity Load (formerly Cognitive Load) (62.2%)
- **Documentation Coverage:** 82.3529% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_assignname` **(Many-Argument Workhorses)** (Impact: 92.4)
  * `_check_typevar` **(Many-Argument Workhorses)** (Impact: 62.5)
    * *Intent:* """Check for TypeVar lint violations."""
  * `_check_name` **(Stateful Encapsulated Methods)** (Impact: 28.7)
  * `_determine_function_name_type` **(Stateful Encapsulated Methods)** (Impact: 22.5)
  * `leave_module` **(Compute Cores)** (Impact: 16.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 79 instances
* *State Mutation (weighted view):* 247
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 125`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 89`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.39
  * `Betweenness (structural):` 1.4e-05 | `Closeness (structural):` 0.001007
  * `Imports (Out-Degree: 8):` __future__, argparse, astroid, astroid.typing, collections, collections.abc, enum, itertools...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pylint/checkers/symilar.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.22)
- **Top Global Matches:** file_cluster_12: 7.22, file_cluster_5: 7.383, file_cluster_0: 9.227
- **Magnitude:** 574.44 | **LOC:** 933 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **19**; blast radius 0.514; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.6%), Complexity Load (formerly Cognitive Load) (43.8%)
- **Documentation Coverage:** 70.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stripped_lines` **(Many-Argument Workhorses)** (Impact: 68.1)
  * `filter_noncode_lines` **(Many-Argument Workhorses)** (Impact: 16.3)
  * `_find_common` **(Many-Argument Workhorses)** (Impact: 13.7)
    * *Intent:* # pylint: disable = too-many-locals
  * `_get_similarity_report` **(Stateful Encapsulated Methods)** (Impact: 13.3)
  * `_compute_sims` **(Stateful Encapsulated Methods)** (Impact: 13.1)
    * *Intent:* """Compute similarities in appended files."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 66 instances
* *State Mutation (weighted view):* 254
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 122`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 34`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 33`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.514
  * `Betweenness (structural):` 1.4e-05 | `Closeness (structural):` 0.002157
  * `Imports (Out-Degree: 9):` __future__, argparse, astroid, collections, collections.abc, copy, functools, io...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pylint/checkers/format.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.69)
- **Top Global Matches:** file_cluster_4: 5.69, file_cluster_12: 10.195, file_cluster_6: 10.923
- **Magnitude:** 565.14 | **LOC:** 747 | **CtrlFlow:** 21.0% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.239; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.8%), Complexity Load (formerly Cognitive Load) (51.0%)
- **Documentation Coverage:** 54.7619% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_check_keyword_parentheses` **(Many-Argument Workhorses)** (Impact: 69.2)
    * *Intent:* # pylint: disable-next = too-many-return-statements, too-many-branches
  * `process_tokens` **(Stateful Encapsulated Methods)** (Impact: 39.0)
    * *Intent:* """Process tokens and search for: - too long lines (i.e. longer than <max_chars>) - optionally bad c...
  * `check_lines` **(Many-Argument Workhorses)** (Impact: 27.4)
  * `visit_default` **(Defensive Guards)** (Impact: 22.6)
    * *Intent:* """Check the node line number and check it if not yet done."""
  * `check_indent_level` **(Many-Argument Workhorses)** (Impact: 19.0)
    * *Intent:* """Return the indent level of the string."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 238
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 92`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.239
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000315
  * `Imports (Out-Degree: 8):` __future__, astroid, functools, pylint.checkers, pylint.checkers.utils, pylint.constants, pylint.interfaces, pylint.lint...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pylint/checkers/stdlib.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.601)
- **Top Global Matches:** file_cluster_4: 6.601, file_cluster_12: 11.185, file_cluster_16: 11.194
- **Magnitude:** 543.34 | **LOC:** 1005 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 0.411; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.8%), Complexity Load (formerly Cognitive Load) (32.8%)
- **Documentation Coverage:** 89.4737% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_check_open_call` **(Many-Argument Workhorses)** (Impact: 57.4)
  * `_check_env_function` **(Stateful Encapsulated Methods)** (Impact: 29.9)
  * `visit_call` **(Defensive Guards)** (Impact: 29.3)
    * *Intent:* """Visit a Call node."""
  * `_check_invalid_envvar_value` **(Stateful Encapsulated Methods)** (Impact: 27.7)
  * `_check_lru_cache_decorators` **(Defensive Guards)** (Impact: 22.8)
    * *Intent:* """Check if instance methods are decorated with functools.lru_cache."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 65 instances
* *State Mutation (weighted view):* 209
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 101`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 79`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.411
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.000944
  * `Imports (Out-Degree: 7):` __future__, astroid, astroid.typing, collections.abc, pylint, pylint.checkers, pylint.interfaces, pylint.lint...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tests/functional/ext/consider_refactoring_into_while_condition/consider_refactoring_into_while_condition.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.26)
- **Top Global Matches:** file_cluster_12: 6.26, file_cluster_15: 8.385, file_cluster_7: 8.821
- **Magnitude:** 531.92 | **LOC:** 336 | **CtrlFlow:** 37.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (85.9%), Complexity Load (formerly Cognitive Load) (39.3%), Connectivity (formerly Api Exposure) (12.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_error_message_17` **(Compute Cores)** (Impact: 19.3)
  * `test_multi_break_condition_4` **(Compute Cores)** (Impact: 12.2)
  * `test_multi_break_condition_3` **(Compute Cores)** (Impact: 10.6)
  * `test_multi_break_condition_1` **(Compute Cores)** (Impact: 9.2)
  * `test_error_message_16` **(Callbacks & Closures)** (Impact: 7.6)
    * *Intent:* # Silly example but needed for coverage k = None while True: # [consider-refactoring-into-while-cond...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 91 instances
* *State Mutation (weighted view):* 273
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 91`, Unreferenced Definitions `unreferenced_by_name: 38`
* *Architecture:* Public / Exported Surface `api: 39`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 23`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.222
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pylint/pyreverse/inspector.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.806)
- **Top Global Matches:** file_cluster_12: 6.806, file_cluster_5: 8.35, file_cluster_15: 8.505
- **Magnitude:** 487.04 | **LOC:** 536 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **13**; blast radius 5.356; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.4%), Connectivity (formerly Api Exposure) (71.2%)
- **Documentation Coverage:** 52.7273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `project_from_files` **(Many-Argument Workhorses)** (Impact: 31.1)
  * `handle` **(Many-Argument Workhorses)** (Impact: 20.4)
  * `handle` **(Many-Argument Workhorses)** (Impact: 20.4)
  * `visit_classdef` **(Defensive Guards)** (Impact: 18.5)
    * *Intent:* """Visit an nodes.Class node and optionally assign a unique id."""
  * `visit_assignname` **(Defensive Guards)** (Impact: 13.3)
    * *Intent:* """Visit an AssignName node and update locals_type for its frame."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 65 instances
* *State Mutation (weighted view):* 233
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 103`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 23`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.356
  * `Betweenness (structural):` 6e-05 | `Closeness (structural):` 0.026637
  * `Imports (Out-Degree: 4):` __future__, abc, astroid, astroid.exceptions, astroid.modutils, astroid.typing, collections.abc, os...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `tests/lint/unittest_lint.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.755)
- **Top Global Matches:** file_cluster_13: 7.755, file_cluster_15: 7.859, file_cluster_11: 7.923
- **Magnitude:** 484.14 | **LOC:** 1280 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **27**; blast radius 0.222; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (40.2%), Complexity Load (formerly Cognitive Load) (18.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (14.0%), Connectivity (formerly Api Exposure) (11.5%)
- **Documentation Coverage:** 75.8065% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_load_plugin_pylintrc_order_independent` **(I/O & Config Routines)** (Impact: 7.0)
    * *Intent:* """Test that the init-hook is called independent of the order in a config file. We want to ensure th...
  * `test_recursive_ignore` **(Defensive Guards)** (Impact: 6.8)
  * `test_by_module_statement_value` **(Defensive Guards)** (Impact: 6.6)
    * *Intent:* """Test "statement" for each module analyzed of computed correctly."""
  * `test_more_args` **(Defensive Guards)** (Impact: 6.0)
  * `test_load_plugin_path_manipulation_case_6` **(I/O & Config Routines)** (Impact: 5.4)
    * *Intent:* """Case 6 refers to GitHub issue #7264. This is where we supply a plugin we want to load on both the...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 223
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 351`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 137`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 54`
* *Architecture:* File & Network I/O `io: 25`, Public / Exported Surface `api: 64`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 173`, Documentation Blocks `doc: 15`, Test Assertions `test: 81`, Resource Cleanup (close/free/dispose) `cleanup: 51`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.222
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 27):` __future__, argparse, astroid, collections.abc, contextlib, io, os, os.path...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pylint/checkers/exceptions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.239)
- **Top Global Matches:** file_cluster_4: 6.239, file_cluster_6: 8.576, file_cluster_12: 12.813
- **Magnitude:** 440.76 | **LOC:** 659 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **13**; blast radius 0.386; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.2%), Connectivity (formerly Api Exposure) (41.1%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_check_catching_non_exception` **(Many-Argument Workhorses)** (Impact: 47.7)
  * `visit_try` **(Many-Argument Workhorses)** (Impact: 36.7)
    * *Intent:* """Check for empty except."""
  * `_check_try_except_raise` **(Stateful Encapsulated Methods)** (Impact: 34.0)
  * `_check_raise_missing_from` **(Stateful Encapsulated Methods)** (Impact: 17.8)
  * `_check_misplaced_bare_raise` **(Stateful Encapsulated Methods)** (Impact: 14.9)
    * *Intent:* # Filter out if it's present in __exit__. scope = node.scope() if ( isinstance(scope, nodes.Function...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 128
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 48`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 23`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.386
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.000944
  * `Imports (Out-Degree: 6):` __future__, astroid, astroid.context, astroid.typing, builtins, collections.abc, inspect, pylint...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pylint/checkers/base/basic_error_checker.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.83)
- **Top Global Matches:** file_cluster_4: 5.83, file_cluster_16: 9.232, file_cluster_15: 10.022
- **Magnitude:** 431.32 | **LOC:** 648 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 0.286; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.5%), Complexity Load (formerly Cognitive Load) (35.7%)
- **Documentation Coverage:** 63.2653% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_check_redefinition` **(Many-Argument Workhorses)** (Impact: 45.5)
  * `visit_functiondef` **(Compute Cores)** (Impact: 29.4)
  * `_check_in_loop` **(Stateful Encapsulated Methods)** (Impact: 23.2)
  * `_check_name_used_prior_global` **(Stateful Encapsulated Methods)** (Impact: 18.6)
  * `_check_inferred_class_is_abstract` **(Stateful Encapsulated Methods)** (Impact: 17.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 118
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 42`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 15`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.286
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000983
  * `Imports (Out-Degree: 4):` __future__, astroid, astroid.typing, itertools, pylint.checkers, pylint.checkers.base.basic_checker, pylint.checkers.utils, pylint.interfaces
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pylint/extensions/docparams.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.956)
- **Top Global Matches:** file_cluster_6: 5.956, file_cluster_4: 7.224, file_cluster_9: 14.971
- **Magnitude:** 402.6 | **LOC:** 698 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.222; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.0%), Complexity Load (formerly Cognitive Load) (42.2%)
- **Documentation Coverage:** 88.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_arguments_in_docstring` **(Many-Argument Workhorses)** (Impact: 48.5)
  * `visit_raise` **(Compute Cores)** (Impact: 41.0)
  * `visit_return` **(Compute Cores)** (Impact: 23.9)
  * `visit_yield` **(Compute Cores)** (Impact: 20.7)
  * `check_functiondef_returns` **(Compute Cores)** (Impact: 16.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 141
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 55`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.222
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` __future__, astroid, pylint.checkers, pylint.extensions, pylint.extensions._check_docs_utils, pylint.interfaces, pylint.lint, re...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pylint/checkers/design_analysis.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.823)
- **Top Global Matches:** file_cluster_4: 5.823, file_cluster_16: 7.585, file_cluster_15: 7.97
- **Magnitude:** 341.56 | **LOC:** 705 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 0.269; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.1%), Complexity Load (formerly Cognitive Load) (30.3%)
- **Documentation Coverage:** 21.2121% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_is_exempt_from_public_methods` **(Stateful Encapsulated Methods)** (Impact: 24.4)
    * *Intent:* """Check if a class is exempt from too-few-public-methods."""
  * `visit_functiondef` **(Many-Argument Workhorses)** (Impact: 23.6)
    * *Intent:* """Check function name, docstring, arguments, redefinition, variable names, max locals. """
  * `leave_classdef` **(Compute Cores)** (Impact: 23.0)
    * *Intent:* """Check number of public methods."""
  * `visit_classdef` **(Compute Cores)** (Impact: 10.1)
    * *Intent:* """Check size of inheritance hierarchy and number of instance attributes."""
  * `_count_methods_in_class` **(Stateful Encapsulated Methods)** (Impact: 8.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 159
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 67`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.269
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.000315
  * `Imports (Out-Degree: 7):` __future__, astroid, collections, collections.abc, pylint.checkers, pylint.checkers.utils, pylint.interfaces, pylint.lint...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pylint/pyreverse/diagrams.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.919)
- **Top Global Matches:** file_cluster_12: 7.919, file_cluster_5: 8.138, file_cluster_4: 9.543
- **Magnitude:** 335.7 | **LOC:** 377 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 6.056; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (70.7%), Guard Balance (formerly Safety Score) (68.4%)
- **Documentation Coverage:** 30.2326% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `extract_relationships` **(Compute Cores)** (Impact: 25.4)
    * *Intent:* """Extract relationships between nodes in the diagram."""
  * `get_attrs` **(Many-Argument Workhorses)** (Impact: 24.5)
    * *Intent:* """Return visible attributes, possibly with class name."""
  * `class_names` **(Defensive Guards)** (Impact: 20.2)
    * *Intent:* """Return class names if needed in diagram."""
  * `get_methods` **(Defensive Guards)** (Impact: 10.9)
    * *Intent:* """Return visible methods."""
  * `get_module` **(Compute Cores)** (Impact: 10.8)
    * *Intent:* """Return a module by its name, looking also for relative imports; raise KeyError if not found. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 58`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.056
  * `Betweenness (structural):` 7.4e-05 | `Closeness (structural):` 0.020347
  * `Imports (Out-Degree: 3):` __future__, astroid, collections.abc, pylint.checkers.utils, pylint.pyreverse.inspector, pylint.pyreverse.utils, typing
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `tests/functional/u/useless/useless_parent_delegation.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.756)
- **Top Global Matches:** file_cluster_12: 7.756, file_cluster_7: 8.825, file_cluster_5: 9.415
- **Magnitude:** 334.12 | **LOC:** 433 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.222; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (57.6%), Connectivity (formerly Api Exposure) (15.6%), Complexity Load (formerly Cognitive Load) (4.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__eq__` **(Parameter Forwarders)** (Impact: 3.6)
  * `passing_only_a_handful` **(Parameter Forwarders)** (Impact: 2.5)
  * `not_the_same_order` **(Parameter Forwarders)** (Impact: 2.3)
  * `with_default_argument_bis` **(Parameter Forwarders)** (Impact: 2.3)
    * *Intent:* # Although the default_arg is the same as in the base class, the call signature # differs. Thus it i...
  * `with_default_arg_quad` **(Parameter Forwarders)** (Impact: 2.3)
    * *Intent:* # Not useless because the default value is the same as in the base but the # call is different from ...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 198`, Calls & Signatures With Arguments `args: 105`, Function Declarations `func_start: 105`, Class / Struct Declarations `class_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 13`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* Public / Exported Surface `api: 114`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.222
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` random, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pylint/extensions/typing.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.367)
- **Top Global Matches:** file_cluster_16: 7.367, file_cluster_12: 7.643, file_cluster_9: 8.165
- **Magnitude:** 330.1 | **LOC:** 559 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.222; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.2%), Complexity Load (formerly Cognitive Load) (27.4%)
- **Documentation Coverage:** 72.4138% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_broken_callable_location` **(Stateful Encapsulated Methods)** (Impact: 26.2)
    * *Intent:* """Check if node would be a broken location for collections.abc.Callable."""
  * `_check_broken_noreturn` **(Stateful Encapsulated Methods)** (Impact: 20.5)
    * *Intent:* """Check for 'NoReturn' inside compound types."""
  * `_check_for_typing_alias` **(Stateful Encapsulated Methods)** (Impact: 18.1)
  * `leave_module` **(Stateful Encapsulated Methods)** (Impact: 17.6)
    * *Intent:* """After parsing of module is complete, add messages for 'consider-using-alias' check. Make sure res...
  * `visit_subscript` **(Defensive Guards)** (Impact: 16.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 43`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 11`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.222
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` __future__, astroid, pylint.checkers, pylint.checkers.utils, pylint.constants, pylint.interfaces, pylint.lint, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `pylint/testutils/_primer/package_to_lint.py` (PYTHON) | Magnitude: 40.64 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Documentation Blocks (doc: 13), Calls & Signatures With Arguments (args: 9)
- `doc/data/messages/t/too-many-statements/bad.py` (PYTHON) | Magnitude: 24.8 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), State Mutation (state_mutation: 5), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4)
- `tests/checkers/base/unittest_name_preset.py` (PYTHON) | Magnitude: 64.16 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 22), State Mutation (state_mutation: 14), Variable Declarations (core_var_decl: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `doc/data/messages/a/assert-on-string-literal/good.py` (PYTHON) | Magnitude: 3.16 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `tests/functional/ext/code_style/cs_consider_using_augmented_assign.py` (PYTHON) | Magnitude: 90.32 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: State Mutation (state_mutation: 77), Variable Declarations (core_var_decl: 60), snake_case Names (design_snake_case: 60), Short Names (design_short_vars: 40)
- `tests/functional/c/consider/consider_using_with.py` (PYTHON) | Magnitude: 243.98 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 81), State Mutation (state_mutation: 40), Variable Declarations (core_var_decl: 38)
- `tests/functional/u/unspecified_encoding_py38.py` (PYTHON) | Magnitude: 34.76 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: File & Network I/O (io: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Variable Declarations (core_var_decl: 48), snake_case Names (design_snake_case: 29)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tests/functional/m/match_class_pattern.py` (PYTHON) | Magnitude: 70.08 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Branches & Conditionals (branch: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Explicit Casts & Conversions (explicit_casts: 15)
- `pylint/config/utils.py` (PYTHON) | Magnitude: 153.2 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 165), Variable Declarations (core_var_decl: 73), snake_case Names (design_snake_case: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 48)
- `tests/functional/n/names_in__all__.py` (PYTHON) | Magnitude: 12.3 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Public / Exported Surface (api: 6), Documentation Blocks (doc: 6)
- `tests/functional/i/invalid/invalid_slice_index.py` (PYTHON) | Magnitude: 39.96 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Public / Exported Surface (api: 17), Documentation Blocks (doc: 17)
- `pylint/extensions/_check_docs_utils.py` (PYTHON) | Magnitude: 682.94 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 514), Structural Keywords (return/def/void/export) (structural_boundaries: 156), State Mutation (state_mutation: 150), Variable Declarations (core_var_decl: 133)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/checkers/unittest_imports.py` (PYTHON) | Magnitude: 59.46 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 188), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Variable Declarations (core_var_decl: 49), snake_case Names (design_snake_case: 47)
- `tests/functional/s/singledispatch/singledispatch_method.py` (PYTHON) | Magnitude: 32.2 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Decorators, Annotations & Attributes (decorators: 18), Calls & Signatures With Arguments (args: 12)
- `tests/functional/s/singledispatch/singledispatchmethod_function.py` (PYTHON) | Magnitude: 32.2 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Decorators, Annotations & Attributes (decorators: 18), Calls & Signatures With Arguments (args: 12)
- `tests/lint/unittest_lint.py` (PYTHON) | Magnitude: 484.14 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 849), Structural Keywords (return/def/void/export) (structural_boundaries: 351), Variable Declarations (core_var_decl: 233), snake_case Names (design_snake_case: 225)
- `doc/data/messages/i/invalid-field-call/bad.py` (PYTHON) | Magnitude: 3.7 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `pylint/testutils/decorator.py` (PYTHON) | Magnitude: 13.44 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 11), Imports & Includes (import: 5), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4)
- `tests/functional/r/regression/regression_no_member_1078.py` (PYTHON) | Magnitude: 4.62 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 2), Print / Console Output (debug_prints: 2)
- `tests/functional/r/regression/regression_issue_4633.py` (PYTHON) | Magnitude: 12.72 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 6), Public / Exported Surface (api: 3), State Mutation (state_mutation: 3)
- `tests/functional/p/protected_access_special_methods_off.py` (PYTHON) | Magnitude: 13.52 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), State Mutation (state_mutation: 7), Private Scope (private/static/_name) (encapsulation: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `tests/functional/p/protected_access_special_methods_on.py` (PYTHON) | Magnitude: 13.52 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), State Mutation (state_mutation: 7), Private Scope (private/static/_name) (encapsulation: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `doc/data/messages/b/bad-dunder-name/bad.py` (PYTHON) | Magnitude: 6.1 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 4), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2)
- `doc/data/messages/b/bad-exception-cause/good.py` (PYTHON) | Magnitude: 5.24 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Defensive Checks (assert/try/guards) (safety: 2), State Mutation (state_mutation: 2)
- `doc/data/messages/c/condition-evals-to-constant/bad.py` (PYTHON) | Magnitude: 3.94 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Short-Circuit Boolean Operators (short_circuit: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `doc/data/messages/s/simplifiable-condition/bad.py` (PYTHON) | Magnitude: 3.94 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Short-Circuit Boolean Operators (short_circuit: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `doc/data/messages/u/unused-private-member/good.py` (PYTHON) | Magnitude: 8.24 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `pylint/checkers/modified_iterating_checker.py` (PYTHON) | Magnitude: 161.1 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 155), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Branches & Conditionals (branch: 31), Variable Declarations (core_var_decl: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `pylint/testutils/__init__.py` (PYTHON) | Magnitude: 17.56 | Delta: **0.186** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 24), Space Indentation (indent_spaces: 14), Imports & Includes (import: 12), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `doc/data/messages/t/too-many-locals/bad.py` (PYTHON) | Magnitude: 38.94 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), State Mutation (state_mutation: 12), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 11)
- `pylint/lint/__init__.py` (PYTHON) | Magnitude: 17.58 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17), Space Indentation (indent_spaces: 16), Imports & Includes (import: 9), Branches & Conditionals (branch: 1)
- `tests/testutils/test_configuration_test.py` (PYTHON) | Magnitude: 9.36 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 10), Defensive Checks (assert/try/guards) (safety: 6), State Mutation (state_mutation: 6)
- `doc/data/messages/s/simplifiable-condition/good.py` (PYTHON) | Magnitude: 2.54 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Public / Exported Surface (api: 1)
- `doc/data/messages/o/overlapping-except/good/less_generic_first.py` (PYTHON) | Magnitude: 3.24 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Defensive Checks (assert/try/guards) (safety: 3), Print / Console Output (debug_prints: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `pylint/config/find_default_config_files.py` (PYTHON) | Magnitude: 87.38 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Branches & Conditionals (branch: 21), Variable Declarations (core_var_decl: 19)
- `tests/functional/n/no/no_member_typevar.py` (PYTHON) | Magnitude: 19.22 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Class / Struct Declarations (class_start: 2), Public / Exported Surface (api: 2), State Mutation (state_mutation: 2)
- `pylint/checkers/raw_metrics.py` (PYTHON) | Magnitude: 129.92 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), State Mutation (state_mutation: 30), Variable Declarations (core_var_decl: 24), snake_case Names (design_snake_case: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `pylint/utils/file_state.py` (PYTHON) | Magnitude: 190.18 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 158), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Branches & Conditionals (branch: 26), State Mutation (state_mutation: 26)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tests/functional/n/no/no_dummy_redefined.py` (PYTHON) | Magnitude: 12.32 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: State Mutation (state_mutation: 3), Space Indentation (indent_spaces: 3), Variable Declarations (core_var_decl: 3), Documentation Blocks (doc: 2)
- `tests/pyreverse/test_main.py` (PYTHON) | Magnitude: 87.76 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 118), Mocks, Stubs & Skipped Tests (test_skip: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 58), Test Assertions (test: 48)
- `tests/functional/u/undefined/undefined_variable.py` (PYTHON) | Magnitude: 227.56 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 133), Structural Keywords (return/def/void/export) (structural_boundaries: 110), Public / Exported Surface (api: 54), Calls & Signatures With Arguments (args: 51)
- `tests/functional/t/too/too_few_public_methods.py` (PYTHON) | Magnitude: 24.04 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Space Indentation (indent_spaces: 16), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 8)
- `tests/functional/m/misplaced_bare_raise.py` (PYTHON) | Magnitude: 21.14 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Error Exits (raise/throw/abort) (panics_and_aborts: 16), Defensive Checks (assert/try/guards) (safety: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `pylint/checkers/match_statements_checker.py` (PYTHON) | Magnitude: 113.52 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 184), Variable Declarations (core_var_decl: 35), snake_case Names (design_snake_case: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 30)
- `pylint/__pkginfo__.py` (PYTHON) | Magnitude: 39.26 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), State Mutation (state_mutation: 10), Branches & Conditionals (branch: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `pylint/extensions/consider_ternary_expression.py` (PYTHON) | Magnitude: 25.68 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 7), Imports & Includes (import: 5)
- `pylint/config/help_formatter.py` (PYTHON) | Magnitude: 23.58 | Delta: **0.153** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 14), Branches & Conditionals (branch: 4), Imports & Includes (import: 4)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `pylint/testutils/_primer/primer_compare_command.py` -> Churn: **64.62%** | Cog Load: 58.0374% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `pylint/checkers/classes/class_checker.py` -> **Pierre Sassoulas** (100.0% isolated ownership) | Magnitude: 1787.4
- `tests/test_self.py` -> **Julian Grimm** (100.0% isolated ownership) | Magnitude: 723.92
- `pylint/checkers/base/basic_checker.py` -> **Pierre Sassoulas** (100.0% isolated ownership) | Magnitude: 719.96
- `pylint/checkers/stdlib.py` -> **Mehraz Hossain Rumman** (100.0% isolated ownership) | Magnitude: 543.34
- `pylint/pyreverse/inspector.py` -> **Julian Grimm** (100.0% isolated ownership) | Magnitude: 487.04

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pylint/lint/pylinter.py` -> **Severity: 0.053** (Bridge: 0.0005 * Flux: 99.9988%)
- `pylint/lint/run.py` -> **Severity: 0.038** (Bridge: 0.0004 * Flux: 100.0%)
- `pylint/typing.py` -> **Severity: 0.028** (Bridge: 0.0005 * Flux: 59.6451%)
- `pylint/checkers/base_checker.py` -> **Severity: 0.022** (Bridge: 0.0002 * Flux: 100.0%)
- `pylint/checkers/__init__.py` -> **Severity: 0.018** (Bridge: 0.0002 * Flux: 99.9998%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pylint/checkers/base_checker.py` -> **Severity: 2.776** (Embedded: 0.0347 * Error Risk: 79.9968%)
- `pylint/typing.py` -> **Severity: 2.762** (Embedded: 0.0361 * Error Risk: 76.5116%)
- `pylint/reporters/ureports/nodes.py` -> **Severity: 2.421** (Embedded: 0.0303 * Error Risk: 80.0%)
- `pylint/checkers/__init__.py` -> **Severity: 2.394** (Embedded: 0.0363 * Error Risk: 65.9572%)
- `pylint/utils/utils.py` -> **Severity: 2.315** (Embedded: 0.0323 * Error Risk: 71.6079%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pylint/typing.py` -> **Severity: 1548.6** (Blast Radius: 15.486 * Doc Risk: 100.0%)
- `pylint/reporters/ureports/nodes.py` -> **Severity: 979.11** (Blast Radius: 15.386 * Doc Risk: 63.6364%)
- `pylint/checkers/__init__.py` -> **Severity: 411.3** (Blast Radius: 8.226 * Doc Risk: 50.0%)
- `pylint/checkers/utils.py` -> **Severity: 374.739** (Blast Radius: 7.293 * Doc Risk: 51.3834%)
- `pylint/utils/utils.py` -> **Severity: 332.597** (Blast Radius: 6.065 * Doc Risk: 54.8387%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1714 literal sites + 44 sites through wrappers = 1758
- **`panics_and_aborts`:** 599 literal sites + 13 sites through wrappers = 612

- `_toml_has_config` (function, debug_prints, primitive): 3 call sites in 2 files -- `pylint/config/find_default_config_files.py`
- `exploding_apple` (function, debug_prints, primitive): 3 call sites in 1 files -- `tests/functional/b/broad_exception/broad_exception_raised.py`
- `exploding_apple` (function, debug_prints, primitive): 3 call sites in 1 files -- `tests/functional/b/broad_exception/broad_exception_raised_trystar.py`
- `exploding_apple` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `tests/functional/b/broad_exception/broad_exception_raised.py`
- `exploding_apple` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `tests/functional/b/broad_exception/broad_exception_raised_trystar.py`
- `__false_positive` (function, debug_prints, primitive): 2 call sites in 1 files -- `tests/functional/u/unused/unused_private_member.py`
- `_regex_transformer` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `pylint/config/argument.py`
- `gen` (function, debug_prints, primitive): 2 call sites in 2 files -- `tests/functional/m/member/member_checks_async.py`
- `good_cm_except` (function, debug_prints, primitive): 2 call sites in 1 files -- `doc/data/messages/c/contextmanager-generator-missing-cleanup/good.py`
- `good_cm_except` (function, debug_prints, primitive): 2 call sites in 1 files -- `tests/functional/c/contextmanager_generator_missing_cleanup.py`
- `good_cm_finally` (function, debug_prints, primitive): 2 call sites in 1 files -- `tests/functional/c/contextmanager_generator_missing_cleanup.py`
- `greet` (function, debug_prints, primitive): 2 call sites in 1 files -- `doc/data/messages/c/cell-var-from-loop/bad.py`
*(+23 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 15389 call pairs -- scoped 33.6%, unique 0.0%, ambiguous 10.4%, external 56.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 15389 | 33.6% | 0.0% | 10.4% | 56.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1376 source files by call graph, 0 headers by include count, 1804 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pylint/reporters/ureports/nodes.py` | 112 (+2 possible) | 224 | 391 |
| `pylint/checkers/utils.py` | 63 | 285 | 341 |
| `pylint/utils/utils.py` | 23 | 32 | 40 |
| `pylint/pyreverse/inspector.py` | 20 (+1 possible) | 37 | 48 |
| `pylint/testutils/checker_test_case.py` | 15 (+1 possible) | 106 | 34 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| astroid | 123 | 170 | 0 |
| pytest | 72 | 72 | 0 |
| six | 20 | 22 | 0 |
| unknown | 18 | 18 | 0 |
| typing_extensions | 11 | 11 | 0 |
| _pytest | 8 | 9 | 0 |
| numpy | 8 | 8 | 0 |
| foo | 7 | 8 | 0 |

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
