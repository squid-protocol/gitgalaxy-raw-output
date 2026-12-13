# ARCHITECTURAL_BRIEF: deprecated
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
- **Scope:** 50 analyzed artifact(s), 1644 LOC.
- **Load-bearing artifact:** `deprecated-1.3.1/deprecated/classic.py` -- 12 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `deprecated-1.3.1/tests/test_sphinx.py` -- pulls in 7 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `deprecated-1.3.1/tests/test_sphinx.py` at magnitude 170.44 (structural weight, not risk).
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
| Total Artifacts | 82 |
| Analyzed Artifacts (Scanned) | 50 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 32 |
| Total LOC | 1644 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 61.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4649 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.5313 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.4667 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 7 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 36 | 1486 | 72.0% |
| PLAINTEXT | 6 | 0 | 12.0% |
| MARKDOWN | 4 | 0 | 8.0% |
| YAML | 2 | 57 | 4.0% |
| MAKEFILE | 1 | 28 | 2.0% |
| XML | 1 | 73 | 2.0% |

## 4.1 SOURCE ENCODINGS
All 50 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 48%, Parameter Forwarders Files 20%, Declarative / Non-Code 10%, Large Core Modules (2) 6%, Type Conversions Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 39 | 78.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 10 | 20.0% |
| Static: Minified & Vendor Opaque Mass | 1 | 2.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 32*

**Composition by Extension & Reason:**
- `.rst`: 16x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 3x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cfg`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Unsupported Extension: '.cfg')
- `.jpeg`: 2x Excluded (Explicitly Denied Extension: '.jpeg')
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.jpg`: 1x Excluded (Explicitly Denied Extension: '.jpg')
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 203 LOC)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.spec`: 1x Excluded (Unsupported Extension: '.spec')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 48.5 | 8.0 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 78.6 | 29.0 | 38.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 81.8 | 3.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.4 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 64.3 | 13.3 | 5.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 12.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 14.8 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 48.8 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 45.6 | 41.7 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 24 | 6 | 1 | `deprecated-1.3.1/tests/test_sphinx.py` |
| cleanup | 48 | 12 | 3 | `deprecated-1.3.1/tests/test_sphinx.py` |
| guards | 192 | 15 | 15 | `deprecated-1.3.1/tests/test_sphinx.py` |
| danger | 12 | 10 | 1 | `deprecated-1.3.1/deprecated/classic.py` |
| concurrency | 0 | 0 | 0 | - |
| connectivity | 220 | 30 | 12 | `deprecated-1.3.1/tests/test_deprecated.py` |
| io | 3 | 1 | 0 | `deprecated-1.3.1/.github/workflows/python-package.yml` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 4 | 2 | 0 | `deprecated-1.3.1/deprecated/sphinx.py` |
| events | 2 | 1 | 0 | `deprecated-1.3.1/.github/workflows/codeql-analysis.yml` |
| tests | 115 | 14 | 7 | `deprecated-1.3.1/tests/test_sphinx.py` |
| docs | 60 | 24 | 3 | `deprecated-1.3.1/deprecated/sphinx.py` |
| debt | 46 | 16 | 2 | `deprecated-1.3.1/tests/test_deprecated.py` |
| mutation | 510 | 28 | 32 | `deprecated-1.3.1/tests/test_sphinx.py` |
| dead_code | 67 | 16 | 5 | `deprecated-1.3.1/tests/test_sphinx.py` |
| credential | 0 | 0 | 0 | - |
| threat | 1 | 1 | 0 | `deprecated-1.3.1/deprecated/params.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `deprecated-1.3.1/.github/workflows/python-package.yml` (Hits: 3)
- `deprecated-1.3.1/.github/CODE_OF_CONDUCT.md` (Hits: 0)
- `deprecated-1.3.1/.github/ISSUE_TEMPLATE.md` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **classic.py** (`deprecated-1.3.1/deprecated/classic.py`) — 12 inbound connections
2. **__init__.py** (`deprecated-1.3.1/deprecated/__init__.py`) — 9 inbound connections
3. **sphinx.py** (`deprecated-1.3.1/deprecated/sphinx.py`) — 6 inbound connections
4. **params.py** (`deprecated-1.3.1/deprecated/params.py`) — 5 inbound connections
5. **calc_mean_deco.py** (`deprecated-1.3.1/docs/source/sphinx/calc_mean_deco.py`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_sphinx.py** (`deprecated-1.3.1/tests/test_sphinx.py`) — 7 outbound dependencies
2. **test_sphinx_class.py** (`deprecated-1.3.1/tests/test_sphinx_class.py`) — 7 outbound dependencies
3. **classic.py** (`deprecated-1.3.1/deprecated/classic.py`) — 6 outbound dependencies
4. **params.py** (`deprecated-1.3.1/deprecated/params.py`) — 5 outbound dependencies
5. **test_demo_paragraph.py** (`deprecated-1.3.1/tests/deprecated_params/test_demo_paragraph.py`) — 5 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__call__` **(Compute Cores)** (@ `deprecated-1.3.1/deprecated/sphinx.py`) -> Impact: **24.8** | LOC: 46
  * *Intent:* """ Add the Sphinx directive to your class or function. :param wrapped: Wrapped class or function. :return: the decorated class or function. """
- `get_deprecated_msg` **(Compute Cores)** (@ `deprecated-1.3.1/deprecated/classic.py`) -> Impact: **23.2** | LOC: 25
  * *Intent:* """ Get the deprecation warning message for the user. :param wrapped: Wrapped class or function. :param instance: The object to which the wrapped func...
- `__call__` **(Compute Cores)** (@ `deprecated-1.3.1/deprecated/classic.py`) -> Impact: **18.2** | LOC: 52
  * *Intent:* """ Decorate your class or function. :param wrapped: Wrapped class or function. :return: the decorated class or function. .. versionchanged:: 1.2.4 Do...
- `deprecated` **(Many-Argument Workhorses)** (@ `deprecated-1.3.1/deprecated/classic.py`) -> Impact: **15.0** | LOC: 93
  * *Intent:* """ This is a decorator which can be used to mark functions as deprecated. It will result in a warning being emitted when the function is used. **Clas...
- `test_has_sphinx_docstring` **(Many-Argument Workhorses)** (@ `deprecated-1.3.1/tests/test_sphinx.py`) -> Impact: **14.0** | LOC: 36
  * *Intent:* # The function: def foo(x, y): return x + y # with docstring: foo.__doc__ = docstring # is decorated with: decorator_factory = getattr(deprecated.sphi...
- `test_cls_has_sphinx_docstring` **(Many-Argument Workhorses)** (@ `deprecated-1.3.1/tests/test_sphinx.py`) -> Impact: **14.0** | LOC: 36
  * *Intent:* # The class: class Foo(object): pass # with docstring: Foo.__doc__ = docstring # is decorated with: decorator_factory = getattr(deprecated.sphinx, dir...
- `integrate` **(Type Conversions)** (@ `deprecated-1.3.1/tests/deprecated_params/test_demo_versions.py`) -> Impact: **10.8** | LOC: 4
- `populate_messages` **(Defensive Guards)** (@ `deprecated-1.3.1/deprecated/params.py`) -> Impact: **10.4** | LOC: 9
- `__init__` **(Many-Argument Workhorses)** (@ `deprecated-1.3.1/deprecated/classic.py`) -> Impact: **10.0** | LOC: 42
  * *Intent:* """ Construct a wrapper adapter. :type reason: str :param reason: Reason message which documents the deprecation in your library (can be omitted). :ty...
- `area` **(Stateful Encapsulated Methods)** (@ `deprecated-1.3.1/tests/deprecated_params/test_demo_area.py`) -> Impact: **9.4** | LOC: 15

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a
  * **Type Conversions**: cast- and conversion-heavy function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `deprecated-1.3.1/tests` | 9 | 640.56 | 12.77% | 0.0% |
| `deprecated-1.3.1/deprecated` | 4 | 364.92 | 35.95% | 0.0% |
| `deprecated-1.3.1/tests/deprecated_params` | 5 | 107.66 | 5.84% | 0.0% |
| `deprecated-1.3.1` | 4 | 35.44 | 0.0% | 0.0% |
| `deprecated-1.3.1/docs/source/tutorial/v3` | 2 | 27.12 | 1.9% | 0.0% |
| `deprecated-1.3.1/docs/source/tutorial/v1` | 2 | 20.94 | 1.64% | 0.0% |
| `deprecated-1.3.1/docs/source/tutorial/v2` | 2 | 20.94 | 1.64% | 0.0% |
| `deprecated-1.3.1/docs/source/tutorial/v4` | 2 | 20.64 | 0.0% | 0.0% |
| `deprecated-1.3.1/.github/workflows` | 2 | 20.44 | 0.0% | 0.0% |
| `deprecated-1.3.1/docs/source/sphinx` | 4 | 20.26 | 0.0% | 18.88% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `deprecated-1.3.1/docs/source/tutorial/warning_ctrl/extra_stacklevel_demo.py` -> **81.7574%** Exposure
- `deprecated-1.3.1/docs/source/sphinx/calc_mean.py` -> **37.7541%** Exposure
- `deprecated-1.3.1/docs/source/sphinx/sphinx_demo.py` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `deprecated-1.3.1/deprecated/classic.py` -> **100.0%** Exposure
- `deprecated-1.3.1/deprecated/params.py` -> **100.0%** Exposure
- `deprecated-1.3.1/deprecated/sphinx.py` -> **100.0%** Exposure
- `deprecated-1.3.1/deprecated/__init__.py` -> **68.9974%** Exposure
- `deprecated-1.3.1/docs/source/tutorial/v3/liberty.py` -> **31.0026%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `deprecated-1.3.1/tests/test_deprecated.py` -> **13** Orphaned Functions | **16** Duplicates
- `deprecated-1.3.1/tests/test_sphinx.py` -> **15** Orphaned Functions | **6** Duplicates
- `deprecated-1.3.1/tests/test_deprecated_metaclass.py` -> **5** Orphaned Functions | **4** Duplicates
- `deprecated-1.3.1/tests/test_sphinx_metaclass.py` -> **5** Orphaned Functions | **4** Duplicates
- `deprecated-1.3.1/tests/test_deprecated_class.py` -> **8** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `94` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `deprecated-1.3.1/tests/test_sphinx.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.726)
- **Top Global Matches:** file_cluster_13: 6.726, file_cluster_15: 7.963, file_cluster_12: 8.45
- **Magnitude:** 170.44 | **LOC:** 425 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 11.813; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.8%), Complexity Load (formerly Cognitive Load) (14.5%), Connectivity (formerly Api Exposure) (11.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_has_sphinx_docstring` **(Many-Argument Workhorses)** (Impact: 14.0)
    * *Intent:* # The function: def foo(x, y): return x + y # with docstring: foo.__doc__ = docstring # is decorated...
  * `test_cls_has_sphinx_docstring` **(Many-Argument Workhorses)** (Impact: 14.0)
    * *Intent:* # The class: class Foo(object): pass # with docstring: Foo.__doc__ = docstring # is decorated with: ...
  * `test_sphinx_deprecated_class_method__warns` **(Defensive Guards)** (Impact: 4.8)
    * *Intent:* # noinspection PyShadowingNames
  * `test_sphinx_syntax_trimming` **(Annotated & Test Methods)** (Impact: 2.2)
  * `sphinx_deprecated_method` **(Annotated & Test Methods)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 129`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 35`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 4`, Test Assertions `test: 29`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, deprecated.sphinx, pytest, re, sys, textwrap, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/deprecated/classic.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.602)
- **Top Global Matches:** file_cluster_9: 6.602, file_cluster_15: 8.088, file_cluster_16: 8.776
- **Magnitude:** 165.98 | **LOC:** 302 | **CtrlFlow:** 32.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **6**; blast radius 186.238; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 23.8095% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_deprecated_msg` **(Compute Cores)** (Impact: 23.2)
    * *Intent:* """ Get the deprecation warning message for the user. :param wrapped: Wrapped class or function. :pa...
  * `__call__` **(Compute Cores)** (Impact: 18.2)
    * *Intent:* """ Decorate your class or function. :param wrapped: Wrapped class or function. :return: the decorat...
  * `deprecated` **(Many-Argument Workhorses)** (Impact: 15.0)
    * *Intent:* """ This is a decorator which can be used to mark functions as deprecated. It will result in a warni...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 10.0)
    * *Intent:* """ Construct a wrapper adapter. :type reason: str :param reason: Reason message which documents the...
  * `wrapped_cls` **(Compute Cores)** (Impact: 8.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 186.238
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.308455
  * `Imports (Out-Degree: 0):` functools, inspect, platform, warnings, wrapt, wrapt._wrappers
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `deprecated-1.3.1/tests/test_deprecated.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.347)
- **Top Global Matches:** file_cluster_13: 7.347, file_cluster_15: 8.078, file_cluster_11: 8.145
- **Magnitude:** 164.4 | **LOC:** 325 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 11.813; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (37.7%), Complexity Load (formerly Cognitive Load) (16.1%), Connectivity (formerly Api Exposure) (13.0%)
- **Documentation Coverage:** 91.8919% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_classic_deprecated_class_method__warns` **(Defensive Guards)** (Impact: 6.3)
    * *Intent:* # noinspection PyShadowingNames
  * `classic_deprecated_static_method` **(Parameter Forwarders)** (Impact: 5.2)
  * `classic_deprecated_class_method` **(Parameter Forwarders)** (Impact: 5.2)
  * `classic_deprecated_method` **(Parameter Forwarders)** (Impact: 5.1)
  * `classic_deprecated_function` **(Parameter Forwarders)** (Impact: 5.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 22`, Duplicated Logic `duplicate_logic: 16`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 2`, Test Assertions `test: 19`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` deprecated.classic, inspect, pytest, sys, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/deprecated/sphinx.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.332)
- **Top Global Matches:** file_cluster_15: 5.332, file_cluster_16: 7.398, file_cluster_2: 7.771
- **Magnitude:** 115.98 | **LOC:** 282 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **3**; blast radius 80.591; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (76.1%), Connectivity (formerly Api Exposure) (51.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Compute Cores)** (Impact: 24.8)
    * *Intent:* """ Add the Sphinx directive to your class or function. :param wrapped: Wrapped class or function. :...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 9.1)
  * `deprecated` **(Many-Argument Workhorses)** (Impact: 4.7)
    * *Intent:* """ This decorator can be used to insert a "deprecated" directive in your function/class docstring i...
  * `versionadded` **(Many-Argument Workhorses)** (Impact: 3.4)
    * *Intent:* """ This decorator can be used to insert a "versionadded" directive in your function/class docstring...
  * `versionchanged` **(Many-Argument Workhorses)** (Impact: 3.4)
    * *Intent:* """ This decorator can be used to insert a "versionchanged" directive in your function/class docstri...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 59
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 80.591
  * `Betweenness (structural):` 0.002976 | `Closeness (structural):` 0.125
  * `Imports (Out-Degree: 1):` deprecated.classic, re, textwrap
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `deprecated-1.3.1/tests/test_deprecated_metaclass.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.793)
- **Top Global Matches:** file_cluster_12: 7.793, file_cluster_13: 8.246, file_cluster_15: 8.634
- **Magnitude:** 69.74 | **LOC:** 116 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 11.813; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.8%), Complexity Load (formerly Cognitive Load) (42.2%), Connectivity (formerly Api Exposure) (10.8%)
- **Documentation Coverage:** 88.2353% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Parameter Forwarders)** (Impact: 4.2)
  * `test_with_singleton_metaclass` **(Annotated & Test Methods)** (Impact: 3.4)
  * `with_metaclass` **(Parameter Forwarders)** (Impact: 2.5)
    * *Intent:* """Create a base class with a metaclass."""
  * `__new__` **(Parameter Forwarders)** (Impact: 2.3)
  * `__new__` **(Parameter Forwarders)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 19`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 1`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` deprecated.classic, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/tests/test_sphinx_metaclass.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.793)
- **Top Global Matches:** file_cluster_12: 7.793, file_cluster_13: 8.246, file_cluster_15: 8.634
- **Magnitude:** 69.74 | **LOC:** 116 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 11.813; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.8%), Complexity Load (formerly Cognitive Load) (42.2%), Connectivity (formerly Api Exposure) (10.8%)
- **Documentation Coverage:** 88.2353% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Parameter Forwarders)** (Impact: 4.2)
  * `test_with_singleton_metaclass` **(Annotated & Test Methods)** (Impact: 3.4)
  * `with_metaclass` **(Parameter Forwarders)** (Impact: 2.5)
    * *Intent:* """Create a base class with a metaclass."""
  * `__new__` **(Parameter Forwarders)** (Impact: 2.3)
  * `__new__` **(Parameter Forwarders)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 19`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 1`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` deprecated.sphinx, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/deprecated/params.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.706)
- **Top Global Matches:** file_cluster_12: 6.706, file_cluster_7: 8.573, file_cluster_15: 9.188
- **Magnitude:** 65.84 | **LOC:** 80 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **5**; blast radius 84.094; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.0%), Connectivity (formerly Api Exposure) (64.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `populate_messages` **(Defensive Guards)** (Impact: 10.4)
  * `check_params` **(Compute Cores)** (Impact: 6.9)
  * `__call__` **(Parameter Forwarders)** (Impact: 4.0)
    * *Intent:* # type: (callable) -> callable signature = inspect.signature(f) @functools.wraps(f) def wrapper(*arg...
  * `warn_messages` **(Parameter Forwarders)** (Impact: 3.7)
    * *Intent:* # type: (list[str]) -> None for message in messages: warnings.warn(message, category=self.category, ...
  * `wrapper` **(Annotated & Test Methods)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 84.094
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.180155
  * `Imports (Out-Degree: 0):` collections, functools, inspect, inspect2, warnings
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `deprecated-1.3.1/tests/test_deprecated_class.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.149)
- **Top Global Matches:** file_cluster_13: 7.149, file_cluster_15: 7.845, file_cluster_11: 8.575
- **Magnitude:** 63.98 | **LOC:** 156 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 11.813; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (30.5%), Connectivity (formerly Api Exposure) (12.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_class_deprecation_using_wrapper` **(Defensive Guards)** (Impact: 2.4)
    * *Intent:* # stream is used to store the deprecation message for testing stream = io.StringIO() class MyBaseCla...
  * `test_class_deprecation_using_a_simple_decorator` **(Annotated & Test Methods)** (Impact: 2.4)
    * *Intent:* # stream is used to store the deprecation message for testing stream = io.StringIO() # To deprecated...
  * `__new__` **(Parameter Forwarders)** (Impact: 2.1)
  * `wrapped_new` **(Parameter Forwarders)** (Impact: 2.1)
  * `wrapped_new` **(Parameter Forwarders)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Test Assertions `test: 7`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, deprecated.classic, inspect, io, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/tests/test_sphinx_class.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.285)
- **Top Global Matches:** file_cluster_13: 6.285, file_cluster_15: 8.266, file_cluster_11: 8.606
- **Magnitude:** 50.44 | **LOC:** 150 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 11.813; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (26.7%), Connectivity (formerly Api Exposure) (12.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_class_deprecation_using_a_simple_decorator` **(Annotated & Test Methods)** (Impact: 2.4)
    * *Intent:* # stream is used to store the deprecation message for testing stream = io.StringIO() # To deprecated...
  * `wrapped_new` **(Parameter Forwarders)** (Impact: 2.1)
  * `simple_decorator` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* # To deprecated the class, we use a simple decorator # which patches the original ``__new__`` method...
  * `test_subclass_deprecation_using_deprecated_decorator` **(Annotated & Test Methods)** (Impact: 1.9)
  * `test_class_deprecation_using_deprecated_decorator` **(Annotated & Test Methods)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Test Assertions `test: 14`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, deprecated.sphinx, inspect, io, pytest, sys, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/tests/deprecated_params/test_demo_paragraph.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.39)
- **Top Global Matches:** file_cluster_15: 7.39, file_cluster_13: 7.729, file_cluster_2: 8.263
- **Magnitude:** 36.46 | **LOC:** 67 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 11.813; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (64.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (15.4%), Connectivity (formerly Api Exposure) (5.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `paragraph` **(Compute Cores)** (Impact: 8.4)
    * *Intent:* """Create a styled HTML paragraphe."""
  * `test_paragraph` **(Type Conversions)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 3`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` deprecated.params, pytest, sys, warnings, xml.sax.saxutils
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/tests/test_sphinx_adapter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.018)
- **Top Global Matches:** file_cluster_13: 6.018, file_cluster_11: 6.051, file_cluster_2: 7.736
- **Magnitude:** 35.12 | **LOC:** 129 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 11.813; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (8.0%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_sphinx_adapter` **(Annotated & Test Methods)** (Impact: 3.0)
  * `test_sphinx_adapter__empty_docstring` **(Annotated & Test Methods)** (Impact: 2.7)
  * `test_decorator_accept_line_length` **(Annotated & Test Methods)** (Impact: 2.7)
  * `foo` **(Interface Declarations)** (Impact: 1.1)
    * *Intent:* """ Description of foo :return: nothing """
  * `foo` **(Interface Declarations)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 16`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 5`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` deprecated.sphinx, pytest, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/tests/deprecated_params/test_demo_versions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.065)
- **Top Global Matches:** file_cluster_10: 7.065, file_cluster_13: 7.939, file_cluster_15: 8.517
- **Magnitude:** 24.12 | **LOC:** 46 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 11.813; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (7.1%), Complexity Load (formerly Cognitive Load) (5.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `integrate` **(Type Conversions)** (Impact: 10.8)
  * `test_only_one_warning_for_each_parameter` **(Callbacks & Closures)** (Impact: 2.8)
    * *Intent:* """ This unit test checks that only one warning message is emitted for each deprecated parameter. Ho...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` deprecated.params, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/tests/deprecated_params/test_demo_area.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.186)
- **Top Global Matches:** file_cluster_16: 7.186, file_cluster_13: 7.949, file_cluster_15: 8.422
- **Magnitude:** 21.42 | **LOC:** 63 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 11.813; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.9%), Complexity Load (formerly Cognitive Load) (4.3%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `area` **(Stateful Encapsulated Methods)** (Impact: 9.4)
  * `test_area` **(Type Conversions)** (Impact: 4.3)
  * `_area_impl` **(Encapsulated Accessors)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` deprecated.params, pytest, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/deprecated/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.951)
- **Top Global Matches:** file_cluster_2: 3.951, file_cluster_17: 5.141, file_cluster_13: 5.629
- **Magnitude:** 17.12 | **LOC:** 17 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **2**; blast radius 75.571; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (69.0%), Guard Balance (formerly Safety Score) (52.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 75.571
  * `Betweenness (structural):` 0.005527 | `Closeness (structural):` 0.189953
  * `Imports (Out-Degree: 2):` deprecated.classic, deprecated.params
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `deprecated-1.3.1/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.212)
- **Top Global Matches:** file_cluster_2: 6.212, file_cluster_13: 8.01, file_cluster_17: 8.052
- **Magnitude:** 16.86 | **LOC:** 41 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (7.1%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `clean-pyc` **(I/O & Config Routines)** (Impact: 1.2)
  * `all` **(State Mutators)** (Impact: 1.1)
  * `install-dev` **(I/O & Config Routines)** (Impact: 1.1)
  * `test` **(I/O & Config Routines)** (Impact: 1.1)
  * `coverage` **(I/O & Config Routines)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Function Declarations `func_start: 12`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 3`
* *Defense:* Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/.github/workflows/codeql-analysis.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.419)
- **Top Global Matches:** file_cluster_2: 3.419, file_cluster_17: 4.708, file_cluster_13: 5.64
- **Magnitude:** 16.62 | **LOC:** 72 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 11.813; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Dead Code Surface (formerly Dead Code) (14.8%), Connectivity (formerly Api Exposure) (3.2%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` checkout@v4, analyze@v1, autobuild@v1, init@v1
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 1.47)
- **Top Global Matches:** file_cluster_2: 1.47, file_cluster_17: 4.469, file_cluster_13: 5.604
- **Magnitude:** 16.16 | **LOC:** 200 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 11.813; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` setuptools
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/tests/deprecated_params/test_demo_pow2.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.662)
- **Top Global Matches:** file_cluster_13: 6.662, file_cluster_2: 8.087, file_cluster_15: 8.216
- **Magnitude:** 15.14 | **LOC:** 59 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 11.813; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (5.4%), Complexity Load (formerly Cognitive Load) (4.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_pow2` **(Type Conversions)** (Impact: 4.3)
  * `pow2` **(Annotated & Test Methods)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Test Assertions `test: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` deprecated.params, pytest, sys, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/docs/source/tutorial/v3/using_liberty.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.687)
- **Top Global Matches:** file_cluster_2: 2.687, file_cluster_17: 4.586, file_cluster_13: 5.371
- **Magnitude:** 13.6 | **LOC:** 8 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 11.813; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` liberty
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/docs/source/tutorial/v3/liberty.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.389)
- **Top Global Matches:** file_cluster_13: 6.389, file_cluster_15: 7.062, file_cluster_11: 7.994
- **Magnitude:** 13.52 | **LOC:** 26 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 21.853; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (54.1%), Guard Balance (formerly Safety Score) (51.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (31.0%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `better_print` **(Parameter Forwarders)** (Impact: 3.9)
    * *Intent:* """ Print the value using a *printer*. :param printer: Callable used to print the value, by default:...
  * `__init__` **(Parameter Forwarders)** (Impact: 1.8)
  * `print_value` **(Annotated & Test Methods)** (Impact: 1.6)
    * *Intent:* """ Print the value """
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.853
  * `Betweenness (structural):` 0.001276 | `Closeness (structural):` 0.020408
  * `Imports (Out-Degree: 2):` deprecated, pprint
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `deprecated-1.3.1/docs/source/tutorial/v4/using_liberty.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.918)
- **Top Global Matches:** file_cluster_2: 2.918, file_cluster_17: 4.691, file_cluster_13: 5.414
- **Magnitude:** 13.08 | **LOC:** 7 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 11.813; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` liberty
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/docs/source/tutorial/v1/using_liberty.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.717)
- **Top Global Matches:** file_cluster_2: 2.717, file_cluster_17: 4.573, file_cluster_13: 5.45
- **Magnitude:** 12.08 | **LOC:** 7 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 11.813; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` liberty
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/docs/source/tutorial/v2/using_liberty.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.717)
- **Top Global Matches:** file_cluster_2: 2.717, file_cluster_17: 4.573, file_cluster_13: 5.45
- **Magnitude:** 12.08 | **LOC:** 7 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 11.813; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` liberty
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/docs/source/sphinx/use_calc_mean_deco.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.44)
- **Top Global Matches:** file_cluster_2: 5.44, file_cluster_17: 6.331, file_cluster_13: 6.776
- **Magnitude:** 11.04 | **LOC:** 4 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 11.813; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` calc_mean_deco
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deprecated-1.3.1/tests/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.813
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `deprecated-1.3.1/tests/test_sphinx_adapter.py` (PYTHON) | Magnitude: 35.12 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `deprecated-1.3.1/tests/test.py` (PYTHON) | Magnitude: 6.18 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 5), Defensive Checks (assert/try/guards) (safety: 4), Calls & Signatures With Arguments (args: 2)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `deprecated-1.3.1/deprecated/__init__.py` -> **Severity: 0.381** (Bridge: 0.0055 * Flux: 68.9974%)
- `deprecated-1.3.1/deprecated/sphinx.py` -> **Severity: 0.298** (Bridge: 0.003 * Flux: 100.0%)
- `deprecated-1.3.1/docs/source/tutorial/v3/liberty.py` -> **Severity: 0.04** (Bridge: 0.0013 * Flux: 31.0026%)
- `deprecated-1.3.1/docs/source/tutorial/v4/liberty.py` -> **Severity: 0.021** (Bridge: 0.0013 * Flux: 16.7982%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `deprecated-1.3.1/deprecated/classic.py` -> **Severity: 24.259** (Embedded: 0.3085 * Error Risk: 78.6482%)
- `deprecated-1.3.1/deprecated/params.py` -> **Severity: 11.702** (Embedded: 0.1802 * Error Risk: 64.9568%)
- `deprecated-1.3.1/deprecated/__init__.py` -> **Severity: 10.013** (Embedded: 0.19 * Error Risk: 52.7116%)
- `deprecated-1.3.1/deprecated/sphinx.py` -> **Severity: 9.516** (Embedded: 0.125 * Error Risk: 76.1259%)
- `deprecated-1.3.1/docs/source/tutorial/v3/liberty.py` -> **Severity: 1.041** (Embedded: 0.0204 * Error Risk: 50.9999%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `deprecated-1.3.1/deprecated/params.py` -> **Severity: 8409.4** (Blast Radius: 84.094 * Doc Risk: 100.0%)
- `deprecated-1.3.1/deprecated/classic.py` -> **Severity: 4434.234** (Blast Radius: 186.238 * Doc Risk: 23.8095%)
- `deprecated-1.3.1/docs/source/tutorial/warning_ctrl/extra_stacklevel_demo.py` -> **Severity: 1181.3** (Blast Radius: 11.813 * Doc Risk: 100.0%)
- `deprecated-1.3.1/docs/source/tutorial/warning_ctrl/filter_action_demo.py` -> **Severity: 1181.3** (Blast Radius: 11.813 * Doc Risk: 100.0%)
- `deprecated-1.3.1/docs/source/tutorial/warning_ctrl/filter_warnings_demo.py` -> **Severity: 1181.3** (Blast Radius: 11.813 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 13 literal sites + 3 sites through wrappers = 16

- `fun` (function, debug_prints, primitive): 3 call sites in 1 files -- `deprecated-1.3.1/tests/test_deprecated.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 481 call pairs -- scoped 27.0%, unique 0.0%, ambiguous 1.2%, external 71.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 481 | 27.0% | 0.0% | 1.2% | 71.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 29 source files by call graph, 0 headers by include count, 21 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `deprecated-1.3.1/deprecated/sphinx.py` | 4 (+1 possible) | 6 | 3 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 7 | 7 | 0 |
| inspect2 | 1 | 1 | 0 |
| pkg_resources | 1 | 1 | 0 |
| setuptools | 1 | 1 | 0 |
| wrapt | 1 | 2 | 0 |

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
