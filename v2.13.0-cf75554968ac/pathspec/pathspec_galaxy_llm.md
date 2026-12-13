# ARCHITECTURAL_BRIEF: pathspec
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
- **Scope:** 82 analyzed artifact(s), 9597 LOC.
- **Load-bearing artifact:** `pathspec-1.0.4/pathspec/pathspec.py` -- 40 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pathspec-1.0.4/tests/test_04_pathspec.py` -- pulls in 19 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pathspec-1.0.4/tests/test_04_pathspec.py` at magnitude 426.96 (structural weight, not risk).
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
| Total Artifacts | 117 |
| Analyzed Artifacts (Scanned) | 82 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 35 |
| Total LOC | 9597 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 70.1% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3807 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4544 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.3582 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 77 | 9587 | 93.9% |
| MARKDOWN | 2 | 0 | 2.4% |
| PLAINTEXT | 2 | 0 | 2.4% |
| MAKEFILE | 1 | 10 | 1.2% |

## 4.1 SOURCE ENCODINGS
All 82 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Generic / Templated Code Files 52%, Data / Markup / Trivial 10%, Large Core Modules (3) 9%, Many-Argument Workhorses Files 6%, Declarative / Non-Code 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 78 | 95.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 4 | 4.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 35*

**Composition by Extension & Reason:**
- `.rst`: 11x Excluded (Unsupported Extension: '.rst')
- `.py`: 6x Statistical Anomaly (Z-Score: -7.52 < -4.75), 1x Excluded (Machine-Generated Source Code Signature: 174 LOC), 1x Statistical Anomaly (Z-Score: -6.81 < -4.75)
- `.json`: 2x Excluded (Static Asset Blob without Intent: 1201 LOC), 1x Excluded (Static Asset Blob without Intent: 1691 LOC), 1x Excluded (Static Asset Blob without Intent: 1711 LOC)
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.ini`: 2x Excluded (Unsupported Extension: '.ini')
- `.toml`: 2x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 74.2 | 12.9 | 9.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 90.8 | 50.7 | 49.9 | 49.1 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 51.8 | 97.1 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 12.2 | 2.4 | 2.4 |
| Connectivity (formerly API Exposure) | 0.0 | 67.5 | 16.0 | 10.0 | 7.7 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 65.4 | 77.9 | 69.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 67.7 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 173 | 19 | 3 | `pathspec-1.0.4/tests/test_04_pathspec.py` |
| cleanup | 87 | 14 | 2 | `pathspec-1.0.4/tests/test_04_pathspec.py` |
| guards | 229 | 28 | 11 | `pathspec-1.0.4/benchmarks/hyperscan_gitignore_r2.py` |
| danger | 121 | 26 | 5 | `pathspec-1.0.4/pathspec/util.py` |
| concurrency | 38 | 5 | 0 | `pathspec-1.0.4/pathspec/pathspec.py` |
| connectivity | 720 | 74 | 14 | `pathspec-1.0.4/tests/test_03_gitignore_spec.py` |
| io | 23 | 7 | 0 | `pathspec-1.0.4/prebuild.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 3 | 1 | 0 | `pathspec-1.0.4/testpypi_prepublish.py` |
| time | 0 | 0 | 0 | - |
| serialization | 1 | 1 | 0 | `pathspec-1.0.4/benchmarks/gen_md_tables.py` |
| regex | 35 | 7 | 0 | `pathspec-1.0.4/tests/test_02_gitignore_basic.py` |
| events | 0 | 0 | 0 | - |
| tests | 962 | 44 | 14 | `pathspec-1.0.4/tests/test_03_gitignore_spec.py` |
| docs | 509 | 76 | 13 | `pathspec-1.0.4/tests/test_02_gitignore_basic.py` |
| debt | 53 | 10 | 2 | `pathspec-1.0.4/prebuild.py` |
| mutation | 3191 | 72 | 72 | `pathspec-1.0.4/tests/test_04_pathspec.py` |
| dead_code | 487 | 44 | 12 | `pathspec-1.0.4/tests/test_03_gitignore_spec.py` |
| credential | 0 | 0 | 0 | - |
| threat | 28 | 2 | 0 | `pathspec-1.0.4/tests/test_02_gitignore_basic.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pathspec-1.0.4/prebuild.py` (Hits: 12)
- `pathspec-1.0.4/testpypi_prepublish.py` (Hits: 3)
- `pathspec-1.0.4/benchmarks/conftest.py` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **pathspec.py** (`pathspec-1.0.4/pathspec/pathspec.py`) — 40 inbound connections
2. **__init__.py** (`pathspec-1.0.4/pathspec/__init__.py`) — 38 inbound connections
3. **pattern.py** (`pathspec-1.0.4/pathspec/pattern.py`) — 22 inbound connections
4. **gitignore.py** (`pathspec-1.0.4/pathspec/gitignore.py`) — 21 inbound connections
5. **_typing.py** (`pathspec-1.0.4/pathspec/_typing.py`) — 17 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_04_pathspec.py** (`pathspec-1.0.4/tests/test_04_pathspec.py`) — 19 outbound dependencies
2. **util.py** (`pathspec-1.0.4/tests/util.py`) — 18 outbound dependencies
3. **test_01_util.py** (`pathspec-1.0.4/tests/test_01_util.py`) — 13 outbound dependencies
4. **test_05_gitignore.py** (`pathspec-1.0.4/tests/test_05_gitignore.py`) — 13 outbound dependencies
5. **agg.py** (`pathspec-1.0.4/pathspec/_backends/agg.py`) — 12 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `pattern_to_regex` **(Many-Argument Workhorses)** (@ `pathspec-1.0.4/benchmarks/gitwildmatch_v1.py`) -> Impact: **89.1** | LOC: 188
- `__normalize_segments` **(Many-Argument Workhorses)** (@ `pathspec-1.0.4/pathspec/patterns/gitignore/spec.py`) -> Impact: **48.0** | LOC: 94
- `__normalize_segments` **(Many-Argument Workhorses)** (@ `pathspec-1.0.4/pathspec/patterns/gitignore/basic.py`) -> Impact: **44.4** | LOC: 91
- `_init_db` **(Many-Argument Workhorses)** (@ `pathspec-1.0.4/pathspec/_backends/hyperscan/gitignore.py`) -> Impact: **40.9** | LOC: 103
- `_init_set` **(Many-Argument Workhorses)** (@ `pathspec-1.0.4/pathspec/_backends/re2/gitignore.py`) -> Impact: **35.7** | LOC: 88
- `pattern_to_regex` **(Many-Argument Workhorses)** (@ `pathspec-1.0.4/pathspec/patterns/gitignore/basic.py`) -> Impact: **35.3** | LOC: 117
- `pattern_to_regex` **(Many-Argument Workhorses)** (@ `pathspec-1.0.4/pathspec/patterns/gitignore/spec.py`) -> Impact: **35.1** | LOC: 114
- `_translate_segment_glob` **(Compute Cores)** (@ `pathspec-1.0.4/pathspec/patterns/gitignore/base.py`) -> Impact: **33.8** | LOC: 111
  * *Intent:* """ Translates the glob pattern to a regular expression. This is used in the constructor to translate a path segment glob pattern to its corresponding...
- `_translate_segment_glob` **(Compute Cores)** (@ `pathspec-1.0.4/benchmarks/gitwildmatch_v1.py`) -> Impact: **33.3** | LOC: 100
  * *Intent:* # NOTE: This is derived from `fnmatch.translate()` and is similar to the # POSIX function `fnmatch()` with the `FNM_PATHNAME` flag set. escape = False...
- `debug_results` **(Defensive Guards)** (@ `pathspec-1.0.4/tests/util.py`) -> Impact: **33.0** | LOC: 71
  * *Intent:* """ Format the check results message. *spec* (:class:`~pathspec.PathSpec`) is the path-spec. *results* (:class:`~collections.abc.Iterable` or :class:`...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pathspec-1.0.4/benchmarks` | 43 | 2799.8 | 9.93% | 92.93% |
| `pathspec-1.0.4/tests` | 6 | 1651.7 | 10.9% | 0.0% |
| `pathspec-1.0.4/pathspec` | 7 | 770.8 | 13.31% | 1.25% |
| `pathspec-1.0.4/pathspec/patterns/gitignore` | 4 | 615.34 | 33.32% | 0.0% |
| `pathspec-1.0.4/pathspec/_backends/hyperscan` | 4 | 341.66 | 19.09% | 0.0% |
| `pathspec-1.0.4/pathspec/_backends/re2` | 4 | 257.24 | 23.61% | 0.0% |
| `pathspec-1.0.4` | 6 | 94.32 | 8.07% | 0.0% |
| `pathspec-1.0.4/pathspec/_backends/simple` | 2 | 82.4 | 18.37% | 0.0% |
| `pathspec-1.0.4/pathspec/_backends` | 2 | 58.32 | 14.83% | 0.0% |
| `pathspec-1.0.4/pathspec/patterns` | 2 | 19.44 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pathspec-1.0.4/benchmarks/conftest.py` -> **99.9999%** Exposure
- `pathspec-1.0.4/benchmarks/hyperscan_pathspec_r1.py` -> **99.9027%** Exposure
- `pathspec-1.0.4/benchmarks/bench_gitignore_match_file_p100.py` -> **99.7697%** Exposure
- `pathspec-1.0.4/benchmarks/bench_gitignore_match_file_p15.py` -> **99.7697%** Exposure
- `pathspec-1.0.4/benchmarks/bench_gitignore_match_file_p150.py` -> **99.7697%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pathspec-1.0.4/benchmarks/gen_md_tables.py` -> **100.0%** Exposure
- `pathspec-1.0.4/benchmarks/gitwildmatch_v1.py` -> **100.0%** Exposure
- `pathspec-1.0.4/benchmarks/hyperscan_gitignore_r1.py` -> **100.0%** Exposure
- `pathspec-1.0.4/benchmarks/hyperscan_gitignore_r2.py` -> **100.0%** Exposure
- `pathspec-1.0.4/benchmarks/hyperscan_pathspec_r1.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pathspec-1.0.4/tests/test_03_gitignore_spec.py` -> **56** Orphaned Functions | **0** Duplicates
- `pathspec-1.0.4/tests/test_02_gitignore_basic.py` -> **55** Orphaned Functions | **0** Duplicates
- `pathspec-1.0.4/tests/test_04_pathspec.py` -> **36** Orphaned Functions | **0** Duplicates
- `pathspec-1.0.4/tests/test_01_util.py` -> **20** Orphaned Functions | **2** Duplicates
- `pathspec-1.0.4/benchmarks/conftest.py` -> **20** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `363` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pathspec-1.0.4/tests/test_04_pathspec.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.521)
- **Top Global Matches:** file_cluster_15: 6.521, file_cluster_16: 8.337, file_cluster_2: 8.43
- **Magnitude:** 426.96 | **LOC:** 1044 | **CtrlFlow:** 4.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 4.487; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (57.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (10.5%), Complexity Load (formerly Cognitive Load) (8.4%)
- **Documentation Coverage:** 3.7037% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parameterize_from_lines` **(Many-Argument Workhorses)** (Impact: 17.1)
  * `test_01_match_file_2_exclude` **(Compute Cores)** (Impact: 5.0)
    * *Intent:* """ Test matching a single file that is excluded. """
  * `test_01_match_file_3_unmatch` **(Compute Cores)** (Impact: 5.0)
    * *Intent:* """ Test match a single file that is unmatched. """
  * `test_05_match_tree_entries` **(I/O & Config Routines)** (Impact: 4.6)
    * *Intent:* """ Test matching a file tree. """
  * `test_05_match_tree_files` **(Type Conversions)** (Impact: 4.6)
    * *Intent:* """ Test matching a file tree. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 208
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 141`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 126`, Unreferenced Definitions `unreferenced_by_name: 36`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 41`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 43`, Test Assertions `test: 76`, Resource Cleanup (close/free/dispose) `cleanup: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.487
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` .util, collections.abc, contextlib, functools, os, pathlib, pathspec, pathspec._backends.hyperscan.pathspec...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pathspec-1.0.4/pathspec/util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.584)
- **Top Global Matches:** file_cluster_5: 7.584, file_cluster_0: 8.141, file_cluster_12: 8.678
- **Magnitude:** 402.58 | **LOC:** 848 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **10**; blast radius 53.544; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.8%), Connectivity (formerly Api Exposure) (63.1%)
- **Documentation Coverage:** 41.0714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_iter_tree_entries_next` **(Many-Argument Workhorses)** (Impact: 30.8)
  * `detailed_match_files` **(Many-Argument Workhorses)** (Impact: 26.2)
  * `_iter_tree_files_next` **(Many-Argument Workhorses)** (Impact: 22.6)
  * `check_match_file` **(Many-Argument Workhorses)** (Impact: 20.1)
  * `register_pattern` **(Many-Argument Workhorses)** (Impact: 11.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 49`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 30`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 48`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 53.544
  * `Betweenness (structural):` 0.000945 | `Closeness (structural):` 0.348554
  * `Imports (Out-Degree: 2):` ._typing, .pattern, collections.abc, dataclasses, os, os.path, pathlib, posixpath...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `pathspec-1.0.4/benchmarks/gitwildmatch_v1.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 15.773)
- **Top Global Matches:** file_cluster_3: 15.773, file_cluster_1: 33.518, file_cluster_8: 37.043
- **Magnitude:** 372.12 | **LOC:** 343 | **CtrlFlow:** 41.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 6.394; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pattern_to_regex` **(Many-Argument Workhorses)** (Impact: 89.1)
  * `_translate_segment_glob` **(Compute Cores)** (Impact: 33.3)
    * *Intent:* # NOTE: This is derived from `fnmatch.translate()` and is similar to the # POSIX function `fnmatch()...
  * `escape` **(Defensive Guards)** (Impact: 12.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 77 instances
* *State Mutation (weighted view):* 231
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 77`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.394
  * `Betweenness (structural):` 0.000362 | `Closeness (structural):` 0.022472
  * `Imports (Out-Degree: 3):` pathspec._typing, pathspec.pattern, pathspec.patterns.gitignore.spec, re, typing, typing_extensions
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pathspec-1.0.4/tests/test_03_gitignore_spec.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.379)
- **Top Global Matches:** file_cluster_15: 8.379, file_cluster_13: 9.159, file_cluster_11: 9.388
- **Magnitude:** 317.48 | **LOC:** 931 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 4.487; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.7%), Connectivity (formerly Api Exposure) (11.7%), Complexity Load (formerly Cognitive Load) (11.0%)
- **Documentation Coverage:** 0.885% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_07_match_bytes_and_bytes_complete` **(Type Conversions)** (Impact: 3.6)
    * *Intent:* """ Test byte string patterns matching byte string paths. """
  * `test_01_relative` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """ Tests a relative path pattern. This should match: spam spam/ foo/spam spam/foo
  * `test_03_inner_double_asterisk` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """ Tests a path with an inner double-asterisk directory. This should match: left/right left/bar/rig...
  * `test_03_only_double_asterisk` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """ Tests a double-asterisk pattern which matches everything. """
  * `test_03_duplicate_leading_double_asterisk_edge_case` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """ Regression test for duplicate leading **/ bug. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 115`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 56`
* *Architecture:* Public / Exported Surface `api: 57`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 58`, Test Assertions `test: 194`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.487
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` pathspec.patterns.gitignore.base, pathspec.patterns.gitignore.spec, pathspec.patterns.gitwildmatch, pathspec.util, re, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pathspec-1.0.4/tests/test_02_gitignore_basic.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.466)
- **Top Global Matches:** file_cluster_15: 8.466, file_cluster_13: 9.165, file_cluster_11: 9.413
- **Magnitude:** 316.04 | **LOC:** 929 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 4.487; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.1%), Connectivity (formerly Api Exposure) (11.4%), Complexity Load (formerly Cognitive Load) (11.3%)
- **Documentation Coverage:** 0.9009% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_07_match_bytes_and_bytes_complete` **(Type Conversions)** (Impact: 3.6)
    * *Intent:* """ Test byte string patterns matching byte string paths. """
  * `test_01_relative` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """ Tests a relative path pattern. This should match: spam spam/ foo/spam spam/foo
  * `test_03_inner_double_asterisk` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """ Tests a path with an inner double-asterisk directory. This should match: left/right left/bar/rig...
  * `test_03_only_double_asterisk` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """ Tests a double-asterisk pattern which matches everything. """
  * `test_03_duplicate_leading_double_asterisk_edge_case` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """ Regression test for duplicate leading **/ bug. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 126
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 116`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 55`
* *Architecture:* Public / Exported Surface `api: 56`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 58`, Test Assertions `test: 192`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.487
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` pathspec.patterns.gitignore.base, pathspec.patterns.gitignore.basic, pathspec.util, re, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pathspec-1.0.4/benchmarks/hyperscan_gitignore_r1.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.248)
- **Top Global Matches:** file_cluster_5: 8.248, file_cluster_12: 9.923, file_cluster_0: 10.928
- **Magnitude:** 300.02 | **LOC:** 299 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 5.758; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.7%), Guard Balance (formerly Safety Score) (80.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__on_match` **(Stateful Encapsulated Methods)** (Impact: 25.6)
  * `__on_match` **(Stateful Encapsulated Methods)** (Impact: 25.6)
  * `on_match` **(Many-Argument Workhorses)** (Impact: 23.6)
  * `on_match` **(Many-Argument Workhorses)** (Impact: 23.6)
  * `match_file` **(Generic / Templated Code)** (Impact: 19.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 59`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.758
  * `Betweenness (structural):` 0.000753 | `Closeness (structural):` 0.022472
  * `Imports (Out-Degree: 5):` __future__, benchmarks.hyperscan_pathspec_r1, collections.abc, hyperscan, pathspec.pattern, pathspec.patterns.gitignore.spec, typing, typing_extensions
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pathspec-1.0.4/benchmarks/hyperscan_gitignore_r2.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.207)
- **Top Global Matches:** file_cluster_5: 8.207, file_cluster_12: 10.138, file_cluster_9: 11.582
- **Magnitude:** 294.88 | **LOC:** 299 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 5.758; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.6%), Debt Markers (formerly Tech Debt) (51.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_init_db` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `__on_match` **(Stateful Encapsulated Methods)** (Impact: 25.3)
  * `on_match` **(Many-Argument Workhorses)** (Impact: 23.3)
  * `on_match` **(Many-Argument Workhorses)** (Impact: 23.3)
  * `match_file` **(Generic / Templated Code)** (Impact: 19.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 51`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.758
  * `Betweenness (structural):` 0.000945 | `Closeness (structural):` 0.022472
  * `Imports (Out-Degree: 5):` __future__, collections.abc, hyperscan, pathspec._backends.hyperscan._base, pathspec._backends.hyperscan.gitignore, pathspec._backends.hyperscan.pathspec, pathspec.pattern, pathspec.patterns.gitignore.spec...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pathspec-1.0.4/tests/test_05_gitignore.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.311)
- **Top Global Matches:** file_cluster_15: 7.311, file_cluster_2: 7.432, file_cluster_16: 7.701
- **Magnitude:** 258.92 | **LOC:** 692 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 4.487; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (8.9%), Connectivity (formerly Api Exposure) (8.9%)
- **Documentation Coverage:** 7.6923% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parameterize_from_lines` **(Many-Argument Workhorses)** (Impact: 15.3)
  * `test_02_issue_41_a` **(I/O & Config Routines)** (Impact: 4.6)
    * *Intent:* """ Test including a file and excluding a directory with the same name pattern, scenario A. """
  * `test_02_issue_41_b` **(I/O & Config Routines)** (Impact: 4.6)
    * *Intent:* """ Test including a file and excluding a directory with the same name pattern, scenario B. """
  * `test_02_issue_41_c` **(I/O & Config Routines)** (Impact: 4.6)
    * *Intent:* """ Test including a file and excluding a directory with the same name pattern, scenario C. """
  * `test_03_subdir` **(I/O & Config Routines)** (Impact: 4.5)
    * *Intent:* """ Test matching files in a subdirectory of an included directory. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 83`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 22`, Test Assertions `test: 53`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.487
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` .util, collections.abc, contextlib, functools, pathspec._backends.hyperscan.gitignore, pathspec._backends.re2.gitignore, pathspec._backends.simple.gitignore, pathspec._typing...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pathspec-1.0.4/pathspec/patterns/gitignore/spec.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 16.089)
- **Top Global Matches:** file_cluster_3: 16.089, file_cluster_1: 33.614, file_cluster_8: 37.19
- **Magnitude:** 231.64 | **LOC:** 336 | **CtrlFlow:** 33.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **3**; blast radius 18.406; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__normalize_segments` **(Many-Argument Workhorses)** (Impact: 48.0)
  * `pattern_to_regex` **(Many-Argument Workhorses)** (Impact: 35.1)
  * `__translate_segments` **(Many-Argument Workhorses)** (Impact: 31.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 40`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.406
  * `Betweenness (structural):` 0.003481 | `Closeness (structural):` 0.265225
  * `Imports (Out-Degree: 2):` .base, pathspec._typing, typing
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `pathspec-1.0.4/pathspec/patterns/gitignore/basic.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 16.109)
- **Top Global Matches:** file_cluster_3: 16.109, file_cluster_1: 33.619, file_cluster_8: 37.201
- **Magnitude:** 224.28 | **LOC:** 318 | **CtrlFlow:** 34.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 10.353; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.6%), Complexity Load (formerly Cognitive Load) (53.0%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__normalize_segments` **(Many-Argument Workhorses)** (Impact: 44.4)
  * `pattern_to_regex` **(Many-Argument Workhorses)** (Impact: 35.3)
  * `__translate_segments` **(Many-Argument Workhorses)** (Impact: 27.6)
    * *Intent:* """ Translate the pattern segments to regular expressions. *pattern_segs* (:class:`list` of :class:`...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 38`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.353
  * `Betweenness (structural):` 0.002215 | `Closeness (structural):` 0.203679
  * `Imports (Out-Degree: 3):` .base, pathspec, pathspec._typing, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pathspec-1.0.4/pathspec/pathspec.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.678)
- **Top Global Matches:** file_cluster_0: 6.678, file_cluster_5: 9.444, file_cluster_12: 9.7
- **Magnitude:** 188.46 | **LOC:** 461 | **CtrlFlow:** 13.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **40** in-repo importer(s); it depends on **10**; blast radius 68.855; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (65.4%), Guard Balance (formerly Safety Score) (61.9%)
- **Documentation Coverage:** 67.7419% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_lines` **(Many-Argument Workhorses)** (Impact: 16.6)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 13.3)
  * `match_files` **(Many-Argument Workhorses)** (Impact: 13.1)
  * `match_entries` **(Many-Argument Workhorses)** (Impact: 13.0)
  * `__eq__` **(Defensive Guards)** (Impact: 7.4)
    * *Intent:* """ Tests the equality of this path-spec with *other* (:class:`PathSpec`) by comparing their :attr:`...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 62
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 68.855
  * `Betweenness (structural):` 0.051353 | `Closeness (structural):` 0.45046
  * `Imports (Out-Degree: 5):` __future__, collections.abc, itertools, pathspec, pathspec._backends.agg, pathspec._typing, pathspec.backend, pathspec.pattern...
  * `Imported By (In-Degree: 40):` (Excluded from Brief to save tokens)

### `pathspec-1.0.4/tests/test_01_util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.225)
- **Top Global Matches:** file_cluster_15: 7.225, file_cluster_2: 8.306, file_cluster_11: 8.422
- **Magnitude:** 177.6 | **LOC:** 711 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 4.487; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.3%), Connectivity (formerly Api Exposure) (11.2%), Complexity Load (formerly Cognitive Load) (3.2%)
- **Documentation Coverage:** 5.8824% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_02_many` **(I/O & Config Routines)** (Impact: 5.7)
    * *Intent:* """ Test matching files individually. """
  * `test_02_link_1_check_symlink` **(Defensive Guards)** (Impact: 3.8)
    * *Intent:* """ Tests whether links can be created. """
  * `require_symlink` **(Parameter Forwarders)** (Impact: 3.1)
    * *Intent:* """ Skips the test if `os.symlink` is not supported. """
  * `test_01_files_1_entries` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """ Tests to make sure all files are found. """
  * `test_02_link_2_links_1_entries` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """ Tests to make sure links to directories and files work. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 36`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 38`, Test Assertions `test: 65`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.487
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` collections.abc, errno, functools, os, os.path, pathlib, pathspec.patterns.gitignore.basic, pathspec.util...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pathspec-1.0.4/benchmarks/hyperscan_pathspec_r1.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.057)
- **Top Global Matches:** file_cluster_5: 6.057, file_cluster_12: 9.499, file_cluster_7: 10.304
- **Magnitude:** 172.68 | **LOC:** 250 | **CtrlFlow:** 7.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 7.373; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_init_db` **(Stateful Encapsulated Methods)** (Impact: 13.2)
  * `match_file` **(Generic / Templated Code)** (Impact: 6.3)
  * `match_file` **(Generic / Templated Code)** (Impact: 6.2)
  * `__on_match` **(Stateful Encapsulated Methods)** (Impact: 6.0)
  * `__on_match` **(Stateful Encapsulated Methods)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 94
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 36`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.373
  * `Betweenness (structural):` 0.000766 | `Closeness (structural):` 0.040128
  * `Imports (Out-Degree: 3):` __future__, collections.abc, hyperscan, pathspec._backends.hyperscan._base, pathspec._backends.hyperscan.pathspec, pathspec.pattern, typing, typing_extensions
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pathspec-1.0.4/pathspec/_backends/hyperscan/gitignore.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.097)
- **Top Global Matches:** file_cluster_8: 11.097, file_cluster_6: 12.365, file_cluster_4: 19.691
- **Magnitude:** 166.76 | **LOC:** 246 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 7.462; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_init_db` **(Many-Argument Workhorses)** (Impact: 40.9)
  * `__on_match` **(Stateful Encapsulated Methods)** (Impact: 25.6)
  * `match_file` **(Stateful Encapsulated Methods)** (Impact: 6.5)
    * *Intent:* """ Check the file against the patterns. *file* (:class:`str`) is the normalized file path to check....
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 84
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 30`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.462
  * `Betweenness (structural):` 0.002729 | `Closeness (structural):` 0.180578
  * `Imports (Out-Degree: 5):` ._base, .pathspec, __future__, collections.abc, hyperscan, pathspec._typing, pathspec.pattern, pathspec.patterns.gitignore.spec...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pathspec-1.0.4/tests/util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.236)
- **Top Global Matches:** file_cluster_5: 10.236, file_cluster_12: 12.596, file_cluster_7: 12.893
- **Magnitude:** 154.7 | **LOC:** 257 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **18**; blast radius 6.581; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (74.2%), Connectivity (formerly Api Exposure) (61.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (22.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `debug_results` **(Defensive Guards)** (Impact: 33.0)
    * *Intent:* """ Format the check results message. *spec* (:class:`~pathspec.PathSpec`) is the path-spec. *result...
  * `require_backend` **(Type Conversions)** (Impact: 7.7)
    * *Intent:* """ Skip the test if the backend library is not installed. *name* (:class:`str` or :data:`None`) is ...
  * `debug_includes` **(Generic / Templated Code)** (Impact: 5.0)
    * *Intent:* """ Format the match files message. *spec* (:class:`~pathspec.PathSpec`) is the path-spec. *files* (...
  * `get_includes` **(Generic / Templated Code)** (Impact: 4.7)
    * *Intent:* """ Get the included files from the check results. *results* (:class:`~collections.abc.Iterable` or ...
  * `make_links` **(Generic / Templated Code)** (Impact: 4.2)
    * *Intent:* """ Create the specified links. *temp_dir* (:class:`pathlib.Path`) is the temporary directory to use...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 23`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 12`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 13`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.581
  * `Betweenness (structural):` 0.00452 | `Closeness (structural):` 0.033708
  * `Imports (Out-Degree: 10):` __future__, collections.abc, itertools, os, os.path, pathlib, pathspec, pathspec._backends.hyperscan._base...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pathspec-1.0.4/pathspec/patterns/gitignore/base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.653)
- **Top Global Matches:** file_cluster_3: 7.653, file_cluster_8: 21.281, file_cluster_6: 34.037
- **Magnitude:** 144.82 | **LOC:** 177 | **CtrlFlow:** 36.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **3**; blast radius 26.758; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (40.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_translate_segment_glob` **(Compute Cores)** (Impact: 33.8)
    * *Intent:* """ Translates the glob pattern to a regular expression. This is used in the constructor to translat...
  * `escape` **(Defensive Guards)** (Impact: 12.6)
    * *Intent:* """ Escape special characters in the given string. *s* (:class:`str` or :class:`bytes`) a filename o...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 94
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.758
  * `Betweenness (structural):` 0.000504 | `Closeness (structural):` 0.217295
  * `Imports (Out-Degree: 2):` pathspec._typing, pathspec.pattern, re
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `pathspec-1.0.4/pathspec/_backends/re2/gitignore.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.723)
- **Top Global Matches:** file_cluster_9: 8.723, file_cluster_12: 12.739, file_cluster_5: 13.07
- **Magnitude:** 129.2 | **LOC:** 180 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 6.483; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_init_set` **(Many-Argument Workhorses)** (Impact: 35.7)
  * `match_file` **(Many-Argument Workhorses)** (Impact: 21.4)
    * *Intent:* """ Check the file against the patterns. *file* (:class:`str`) is the normalized file path to check....
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.483
  * `Betweenness (structural):` 0.002102 | `Closeness (structural):` 0.171282
  * `Imports (Out-Degree: 5):` ._base, .pathspec, __future__, pathspec._typing, pathspec.pattern, pathspec.patterns.gitignore.spec, re2, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pathspec-1.0.4/pathspec/_backends/hyperscan/pathspec.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.724)
- **Top Global Matches:** file_cluster_5: 7.724, file_cluster_12: 9.235, file_cluster_7: 10.87
- **Magnitude:** 128.16 | **LOC:** 252 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **10**; blast radius 12.228; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.8%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_init_db` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 16.7)
  * `match_file` **(Stateful Encapsulated Methods)** (Impact: 6.5)
    * *Intent:* """ Check the file against the patterns. *file* (:class:`str`) is the normalized file path to check....
  * `__on_match` **(Stateful Encapsulated Methods)** (Impact: 6.4)
  * `_make_db` **(Encapsulated Accessors)** (Impact: 1.4)
    * *Intent:* """ Create the Hyperscan database. Returns the database (:class:`hyperscan.Database`). """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.228
  * `Betweenness (structural):` 0.006404 | `Closeness (structural):` 0.212194
  * `Imports (Out-Degree: 6):` .._utils, ._base, .base, __future__, collections.abc, hyperscan, pathspec._typing, pathspec.backend...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `pathspec-1.0.4/pathspec/pattern.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.851)
- **Top Global Matches:** file_cluster_5: 6.851, file_cluster_0: 8.144, file_cluster_12: 8.198
- **Magnitude:** 78.24 | **LOC:** 242 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **6**; blast radius 86.971; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Connectivity (formerly Api Exposure) (67.0%), Guard Balance (formerly Safety Score) (56.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 21.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 16.7)
  * `__eq__` **(Defensive Guards)** (Impact: 7.4)
    * *Intent:* """ Tests the equality of this regex pattern with *other* (:class:`RegexPattern`) by comparing their...
  * `match` **(Generic / Templated Code)** (Impact: 6.0)
    * *Intent:* """ .. version-deprecated:: 0.10.0 This method is no longer used. Use the :meth:`self.match_file <.P...
  * `match_file` **(Generic / Templated Code)** (Impact: 6.0)
    * *Intent:* """ Matches this pattern against the specified file. *file* (:class:`str` or :class:`bytes`) is the ...
  * `pattern_to_regex` **(Generic / Templated Code)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 86.971
  * `Betweenness (structural):` 0.000363 | `Closeness (structural):` 0.444944
  * `Imports (Out-Degree: 1):` ._typing, __future__, collections.abc, dataclasses, re, typing
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `pathspec-1.0.4/pathspec/_backends/simple/gitignore.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.458)
- **Top Global Matches:** file_cluster_0: 8.458, file_cluster_9: 9.332, file_cluster_15: 10.766
- **Magnitude:** 72.92 | **LOC:** 105 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 7.755; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (74.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (42.1%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `match_file` **(Compute Cores)** (Impact: 26.7)
    * *Intent:* """ Check the file against the patterns. *file* (:class:`str`) is the normalized file path to check....
  * `__init__` **(Generic / Templated Code)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.755
  * `Betweenness (structural):` 0.000982 | `Closeness (structural):` 0.176852
  * `Imports (Out-Degree: 4):` .pathspec, collections.abc, pathspec._typing, pathspec.pattern, pathspec.patterns.gitignore.spec, typing
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pathspec-1.0.4/pathspec/_backends/re2/pathspec.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.17)
- **Top Global Matches:** file_cluster_0: 8.17, file_cluster_5: 8.575, file_cluster_12: 9.399
- **Magnitude:** 70.18 | **LOC:** 188 | **CtrlFlow:** 10.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **10**; blast radius 8.015; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (59.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (24.7%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_init_set` **(Many-Argument Workhorses)** (Impact: 16.3)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 11.3)
  * `match_file` **(Generic / Templated Code)** (Impact: 6.3)
    * *Intent:* """ Check the file against the patterns. *file* (:class:`str`) is the normalized file path to check....
  * `_make_set` **(Encapsulated Accessors)** (Impact: 1.4)
    * *Intent:* """ Create the re2 regex set. Returns the set (:class:`re2.Set`). """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.015
  * `Betweenness (structural):` 0.004042 | `Closeness (structural):` 0.184982
  * `Imports (Out-Degree: 6):` .._utils, ._base, .base, __future__, collections.abc, pathspec._typing, pathspec.backend, pathspec.pattern...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pathspec-1.0.4/benchmarks/bench_gitignore_150p_to_6500f.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.159)
- **Top Global Matches:** file_cluster_0: 5.159, file_cluster_13: 8.826, file_cluster_2: 9.943
- **Magnitude:** 67.58 | **LOC:** 233 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 4.487; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.3%), Mutation Surface (formerly State Flux) (69.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_match` **(Generic / Templated Code)** (Impact: 3.6)
  * `bench_hs_r1_block_closure` **(Generic / Templated Code)** (Impact: 2.5)
    * *Intent:* # Hyperscan backend.
  * `bench_hs_r1_block_state` **(Generic / Templated Code)** (Impact: 2.5)
  * `bench_hs_r1_stream_closure` **(Generic / Templated Code)** (Impact: 2.5)
  * `bench_hs_r2_block_closure` **(Generic / Templated Code)** (Impact: 2.5)
    * *Intent:* # def bench_hs_r1_stream_state( # benchmark: BenchmarkFixture, # cpython_files: set[str], # cpython_...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`
* *Risk/State:* State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.487
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` benchmarks.hyperscan_gitignore_r1, benchmarks.hyperscan_gitignore_r2, functools, pathspec, pathspec._backends.simple.gitignore, pytest, pytest_benchmark.fixture
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pathspec-1.0.4/benchmarks/bench_gitignore_15p_to_400f.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.166)
- **Top Global Matches:** file_cluster_0: 5.166, file_cluster_13: 8.836, file_cluster_2: 9.959
- **Magnitude:** 67.56 | **LOC:** 217 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 4.487; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.3%), Mutation Surface (formerly State Flux) (69.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_match` **(Generic / Templated Code)** (Impact: 3.6)
  * `bench_hs_r1_block_closure` **(Generic / Templated Code)** (Impact: 2.5)
    * *Intent:* # Hyperscan backend.
  * `bench_hs_r1_block_state` **(Generic / Templated Code)** (Impact: 2.5)
  * `bench_hs_r1_stream_closure` **(Generic / Templated Code)** (Impact: 2.5)
  * `bench_hs_r2_block_closure` **(Generic / Templated Code)** (Impact: 2.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`
* *Risk/State:* State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.487
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` benchmarks.hyperscan_gitignore_r1, benchmarks.hyperscan_gitignore_r2, functools, pathspec, pathspec._backends.simple.gitignore, pytest, pytest_benchmark.fixture
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pathspec-1.0.4/benchmarks/conftest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.139)
- **Top Global Matches:** file_cluster_0: 7.139, file_cluster_13: 8.995, file_cluster_10: 11.285
- **Magnitude:** 66.56 | **LOC:** 195 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 4.487; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (12.3%), Complexity Load (formerly Cognitive Load) (2.7%)
- **Documentation Coverage:** 68.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cpython_gi_lines_all` **(Generic / Templated Code)** (Impact: 5.9)
  * `cpython_gi_lines_5` **(Generic / Templated Code)** (Impact: 1.8)
  * `cpython_gi_lines_15` **(Generic / Templated Code)** (Impact: 1.7)
  * `cpython_gi_lines_25` **(Generic / Templated Code)** (Impact: 1.7)
  * `cpython_gi_lines_50` **(Generic / Templated Code)** (Impact: 1.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 25`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 8`, Test Assertions `test: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.487
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` pathlib, pathspec.util, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pathspec-1.0.4/benchmarks/bench_gitwildmatch_15p_to_400f.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.201)
- **Top Global Matches:** file_cluster_0: 5.201, file_cluster_13: 8.901, file_cluster_2: 9.978
- **Magnitude:** 63.68 | **LOC:** 197 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 4.487; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.5%), Mutation Surface (formerly State Flux) (77.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_match` **(Generic / Templated Code)** (Impact: 3.6)
  * `bench_hs_gitignore_v1` **(Generic / Templated Code)** (Impact: 2.5)
    * *Intent:* # Hyperscan backend.
  * `bench_hs_gitignore_v2` **(Generic / Templated Code)** (Impact: 2.5)
  * `bench_hs_pathspec_v1` **(Generic / Templated Code)** (Impact: 2.5)
  * `bench_hs_pathspec_v2` **(Generic / Templated Code)** (Impact: 2.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.487
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` benchmarks.gitwildmatch_v1, pathspec, pytest, pytest_benchmark.fixture
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `pathspec-1.0.4/tests/test_05_gitignore.py` (PYTHON) | Magnitude: 258.92 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 524), Variable Declarations (core_var_decl: 86), snake_case Names (design_snake_case: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 85)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pathspec-1.0.4/pathspec/_backends/agg.py` -> **Severity: 5.359** (Bridge: 0.0536 * Flux: 99.9411%)
- `pathspec-1.0.4/pathspec/pathspec.py` -> **Severity: 5.135** (Bridge: 0.0514 * Flux: 99.9979%)
- `pathspec-1.0.4/pathspec/gitignore.py` -> **Severity: 3.214** (Bridge: 0.0325 * Flux: 98.8813%)
- `pathspec-1.0.4/pathspec/__init__.py` -> **Severity: 0.655** (Bridge: 0.039 * Flux: 16.7982%)
- `pathspec-1.0.4/pathspec/_backends/hyperscan/pathspec.py` -> **Severity: 0.64** (Bridge: 0.0064 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pathspec-1.0.4/pathspec/pathspec.py` -> **Severity: 27.897** (Embedded: 0.4505 * Error Risk: 61.9291%)
- `pathspec-1.0.4/pathspec/pattern.py` -> **Severity: 25.131** (Embedded: 0.4449 * Error Risk: 56.4812%)
- `pathspec-1.0.4/pathspec/util.py` -> **Severity: 23.647** (Embedded: 0.3486 * Error Risk: 67.8418%)
- `pathspec-1.0.4/pathspec/__init__.py` -> **Severity: 21.646** (Embedded: 0.428 * Error Risk: 50.5714%)
- `pathspec-1.0.4/pathspec/patterns/gitignore/spec.py` -> **Severity: 20.013** (Embedded: 0.2652 * Error Risk: 75.4575%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pathspec-1.0.4/pathspec/_typing.py` -> **Severity: 11969.52** (Blast Radius: 149.619 * Doc Risk: 80.0%)
- `pathspec-1.0.4/pathspec/pathspec.py` -> **Severity: 4664.369** (Blast Radius: 68.855 * Doc Risk: 67.7419%)
- `pathspec-1.0.4/pathspec/gitignore.py` -> **Severity: 2741.84** (Blast Radius: 34.273 * Doc Risk: 80.0%)
- `pathspec-1.0.4/pathspec/util.py` -> **Severity: 2199.127** (Blast Radius: 53.544 * Doc Risk: 41.0714%)
- `pathspec-1.0.4/pathspec/pattern.py` -> **Severity: 1863.667** (Blast Radius: 86.971 * Doc Risk: 21.4286%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 50 literal sites + 2 sites through wrappers = 52

- `assert_unreachable` (function, panics_and_aborts, primitive): 2 call sites in 2 files -- `pathspec-1.0.4/pathspec/_typing.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2214 call pairs -- scoped 39.4%, unique 0.1%, ambiguous 1.1%, external 59.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 2214 | 39.4% | 0.1% | 1.1% | 59.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 70 source files by call graph, 0 headers by include count, 12 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pathspec-1.0.4/pathspec/util.py` | 11 (+1 possible) | 40 | 69 |
| `pathspec-1.0.4/pathspec/_typing.py` | 6 | 2 | 0 |
| `pathspec-1.0.4/pathspec/_backends/_utils.py` | 3 | 3 | 1 |
| `pathspec-1.0.4/pathspec/pathspec.py` | 3 (+37 possible) | 41 | 8 |
| `pathspec-1.0.4/pathspec/_backends/agg.py` | 2 | 2 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 38 | 38 | 0 |
| pytest_benchmark | 37 | 37 | 0 |
| typing_extensions | 5 | 5 | 0 |
| packaging | 1 | 1 | 0 |
| setuptools | 1 | 1 | 0 |
| tomli | 1 | 1 | 0 |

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
