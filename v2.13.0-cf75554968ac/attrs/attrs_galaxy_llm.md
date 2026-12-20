# ARCHITECTURAL_BRIEF: attrs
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
- **Scope:** 106 analyzed artifact(s), 12553 LOC.
- **Load-bearing artifact:** `attrs-26.1.0/src/attr/__init__.py` -- 27 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `attrs-26.1.0/tests/test_make.py` -- pulls in 21 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `attrs-26.1.0/src/attr/_make.py` at magnitude 2970.96 (structural weight, not risk).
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
| Total Artifacts | 130 |
| Analyzed Artifacts (Scanned) | 106 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 24 |
| Total LOC | 12553 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 81.5% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3049 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2045 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.919 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 9 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 64 | 11986 | 60.4% |
| MARKDOWN | 22 | 0 | 20.8% |
| YAML | 9 | 408 | 8.5% |
| XML | 9 | 8 | 8.5% |
| MAKEFILE | 1 | 143 | 0.9% |
| CSS | 1 | 8 | 0.9% |

## 4.1 SOURCE ENCODINGS
All 106 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 47%, Large Core Modules (2) 15%, Parameter Forwarders Files 13%, Declarative / Non-Code 8%, Large Core Modules (3) 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 77 | 72.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 22 | 20.8% |
| Static: Minified & Vendor Opaque Mass | 7 | 6.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 24*

**Composition by Extension & Reason:**
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.png`: 5x Excluded (Explicitly Denied Extension: '.png')
- `.yaml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rst`: 2x Excluded (Unsupported Extension: '.rst')
- `.typed`: 2x Excluded (Unsupported Extension: '.typed')
- `.txt`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cff`: 1x Excluded (Unsupported Extension: '.cff')
- `.jinja`: 1x Excluded (Unsupported Extension: '.jinja')
- `.afdesign`: 1x Excluded (Unsupported Extension: '.afdesign')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.yml`: 1x Excluded (Static Asset Blob without Intent: 1499 LOC)
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 61.5 | 8.5 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.4 | 40.1 | 49.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 2.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.7 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 94.8 | 17.2 | 9.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 20.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 7.0 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 45.8 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 33.2 | 15.5 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 83 | 20 | 2 | `attrs-26.1.0/src/attr/_make.py` |
| cleanup | 207 | 24 | 7 | `attrs-26.1.0/tests/test_make.py` |
| guards | 1459 | 52 | 36 | `attrs-26.1.0/tests/test_make.py` |
| danger | 327 | 45 | 8 | `attrs-26.1.0/src/attr/_make.py` |
| concurrency | 12 | 8 | 0 | `attrs-26.1.0/tests/strategies.py` |
| connectivity | 1324 | 62 | 38 | `attrs-26.1.0/tests/test_make.py` |
| io | 3 | 2 | 0 | `attrs-26.1.0/tests/test_pyright.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 3 | 2 | 0 | `attrs-26.1.0/tests/test_pyright.py` |
| time | 6 | 2 | 0 | `attrs-26.1.0/tests/test_hooks.py` |
| serialization | 25 | 7 | 0 | `attrs-26.1.0/tests/test_slots.py` |
| regex | 14 | 3 | 0 | `attrs-26.1.0/src/attr/validators.py` |
| events | 5 | 3 | 0 | `attrs-26.1.0/.github/workflows/codeql-analysis.yml` |
| tests | 1027 | 27 | 22 | `attrs-26.1.0/tests/test_make.py` |
| docs | 959 | 50 | 28 | `attrs-26.1.0/tests/test_make.py` |
| debt | 174 | 18 | 2 | `attrs-26.1.0/docs/Makefile` |
| mutation | 5205 | 55 | 112 | `attrs-26.1.0/src/attr/_make.py` |
| dead_code | 564 | 29 | 20 | `attrs-26.1.0/tests/test_make.py` |
| credential | 0 | 0 | 0 | - |
| threat | 4 | 2 | 0 | `attrs-26.1.0/tests/test_make.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `attrs-26.1.0/tests/test_pyright.py` (Hits: 2)
- `attrs-26.1.0/docs/Makefile` (Hits: 1)
- `attrs-26.1.0/.github/AI_POLICY.md` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`attrs-26.1.0/src/attr/__init__.py`) — 27 inbound connections
2. **_make.py** (`attrs-26.1.0/src/attr/_make.py`) — 27 inbound connections
3. **__init__.py** (`attrs-26.1.0/src/attrs/__init__.py`) — 15 inbound connections
4. **_funcs.py** (`attrs-26.1.0/src/attr/_funcs.py`) — 13 inbound connections
5. **validators.py** (`attrs-26.1.0/src/attr/validators.py`) — 13 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_make.py** (`attrs-26.1.0/tests/test_make.py`) — 21 outbound dependencies
2. **_make.py** (`attrs-26.1.0/src/attr/_make.py`) — 20 outbound dependencies
3. **__init__.py** (`attrs-26.1.0/src/attr/__init__.py`) — 14 outbound dependencies
4. **__init__.pyi** (`attrs-26.1.0/src/attr/__init__.pyi`) — 13 outbound dependencies
5. **test_next_gen.py** (`attrs-26.1.0/tests/test_next_gen.py`) — 13 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `attrs` **(Many-Argument Workhorses)** (@ `attrs-26.1.0/src/attr/_make.py`) -> Impact: **242.4** | LOC: 259
- `_attrs_to_init_script` **(Many-Argument Workhorses)** (@ `attrs-26.1.0/src/attr/_make.py`) -> Impact: **218.6** | LOC: 262
- `_transform_attrs` **(Many-Argument Workhorses)** (@ `attrs-26.1.0/src/attr/_make.py`) -> Impact: **96.3** | LOC: 126
- `__init__` **(Stateful Encapsulated Methods)** (@ `attrs-26.1.0/src/attr/_make.py`) -> Impact: **65.9** | LOC: 100
- `wrap` **(Compute Cores)** (@ `attrs-26.1.0/src/attr/_make.py`) -> Impact: **64.8** | LOC: 136
- `_make_init_script` **(Many-Argument Workhorses)** (@ `attrs-26.1.0/src/attr/_make.py`) -> Impact: **61.0** | LOC: 67
- `define` **(Many-Argument Workhorses)** (@ `attrs-26.1.0/src/attr/_next_gen.py`) -> Impact: **58.8** | LOC: 408
- `_create_slots_class` **(Many-Argument Workhorses)** (@ `attrs-26.1.0/src/attr/_make.py`) -> Impact: **58.0** | LOC: 142
  * *Intent:* """ Build and return a new class with a `__slots__` attribute. """
- `attrib` **(Many-Argument Workhorses)** (@ `attrs-26.1.0/src/attr/_make.py`) -> Impact: **57.4** | LOC: 108
- `astuple` **(Many-Argument Workhorses)** (@ `attrs-26.1.0/src/attr/_funcs.py`) -> Impact: **55.0** | LOC: 120

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `attrs-26.1.0/tests` | 31 | 5103.8 | 5.51% | 0.0% |
| `attrs-26.1.0/src/attr` | 22 | 4561.52 | 19.16% | 1.72% |
| `attrs-26.1.0/docs` | 16 | 179.6 | 3.57% | 0.0% |
| `attrs-26.1.0/src/attrs` | 7 | 159.9 | 1.15% | 2.73% |
| `attrs-26.1.0/bench` | 1 | 136.18 | 30.93% | 100.0% |
| `attrs-26.1.0/typing-examples` | 3 | 96.72 | 5.32% | 28.13% |
| `attrs-26.1.0/.github/workflows` | 7 | 88.4 | 1.15% | 0.0% |
| `attrs-26.1.0/.github` | 7 | 38.3 | 0.0% | 0.0% |
| `attrs-26.1.0` | 2 | 29.98 | 0.0% | 0.0% |
| `attrs-26.1.0/docs/_static` | 3 | 21.25 | 1.71% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `attrs-26.1.0/bench/test_benchmarks.py` -> **99.9999%** Exposure
- `attrs-26.1.0/typing-examples/mypy.py` -> **57.4078%** Exposure
- `attrs-26.1.0/typing-examples/baseline.py` -> **26.9681%** Exposure
- `attrs-26.1.0/src/attr/__init__.pyi` -> **25.5997%** Exposure
- `attrs-26.1.0/src/attrs/__init__.pyi` -> **19.0979%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `attrs-26.1.0/bench/test_benchmarks.py` -> **100.0%** Exposure
- `attrs-26.1.0/docs/conf.py` -> **100.0%** Exposure
- `attrs-26.1.0/src/attr/_cmp.py` -> **100.0%** Exposure
- `attrs-26.1.0/src/attr/_compat.py` -> **100.0%** Exposure
- `attrs-26.1.0/src/attr/_funcs.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `attrs-26.1.0/tests/test_make.py` -> **135** Orphaned Functions | **6** Duplicates
- `attrs-26.1.0/tests/test_slots.py` -> **46** Orphaned Functions | **45** Duplicates
- `attrs-26.1.0/tests/test_dunders.py` -> **55** Orphaned Functions | **2** Duplicates
- `attrs-26.1.0/tests/test_validators.py` -> **51** Orphaned Functions | **0** Duplicates
- `attrs-26.1.0/tests/test_annotations.py` -> **36** Orphaned Functions | **9** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `279` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `attrs-26.1.0/src/attr/_make.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.196)
- **Top Global Matches:** file_cluster_4: 6.196, file_cluster_12: 9.233, file_cluster_16: 10.362
- **Magnitude:** 2970.96 | **LOC:** 3407 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **20**; blast radius 89.249; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (78.4%), Complexity Load (formerly Cognitive Load) (56.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 47.0588% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `attrs` **(Many-Argument Workhorses)** (Impact: 242.4)
  * `_attrs_to_init_script` **(Many-Argument Workhorses)** (Impact: 218.6)
  * `_transform_attrs` **(Many-Argument Workhorses)** (Impact: 96.3)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 65.9)
  * `wrap` **(Compute Cores)** (Impact: 64.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 390 instances
* *State Mutation (weighted view):* 1308
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 361`, Structural Keywords (return/def/void/export) `structural_boundaries: 310`, Calls & Signatures With Arguments `args: 119`, Function Declarations `func_start: 108`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 528`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 7`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 84`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 89.249
  * `Betweenness (structural):` 0.005973 | `Closeness (structural):` 0.301339
  * `Imports (Out-Degree: 4):` ._compat, ._config, .exceptions, .setters, __future__, abc, collections.abc, contextlib...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `attrs-26.1.0/tests/test_make.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.973)
- **Top Global Matches:** file_cluster_13: 7.973, file_cluster_15: 8.259, file_cluster_12: 8.962
- **Magnitude:** 1273.56 | **LOC:** 3161 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 4.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.9%), Complexity Load (formerly Cognitive Load) (15.3%), Connectivity (formerly Api Exposure) (13.2%)
- **Documentation Coverage:** 20.438% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_kw_only` **(Defensive Guards)** (Impact: 12.2)
    * *Intent:* """ Converts all attributes in the current class if `kw_only` is provided. Base class attributes are...
  * `_get_copy_kwargs` **(Stateful Encapsulated Methods)** (Impact: 11.0)
    * *Intent:* """ Generate a list of compatible attr.s arguments for the `copy` tests. """
  * `test_detect_auto_order` **(Many-Argument Workhorses)** (Impact: 10.2)
    * *Intent:* """ If auto_detect=True and an __ge__, __gt__, __le__, or and __lt__ exist, don't write one. It's su...
  * `test_metadata_present` **(Defensive Guards)** (Impact: 9.7)
    * *Intent:* """ Assert dictionaries are copied and present. """
  * `test_total_ordering` **(Defensive Guards)** (Impact: 8.3)
    * *Intent:* """ functools.total_ordering works as expected if an order method and an eq method are detected. Ens...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 42 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 461
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 827`, Calls & Signatures With Arguments `args: 215`, Function Declarations `func_start: 204`, Class / Struct Declarations `class_start: 159`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 377`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 135`
* *Architecture:* Public / Exported Surface `api: 220`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 328`, Documentation Blocks `doc: 167`, Test Assertions `test: 226`, Resource Cleanup (close/free/dispose) `cleanup: 43`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` .strategies, .utils, attr, attr._compat, attr._make, attr.exceptions, attrs, copy...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `attrs-26.1.0/tests/test_validators.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.834)
- **Top Global Matches:** file_cluster_15: 7.834, file_cluster_13: 7.968, file_cluster_11: 8.97
- **Magnitude:** 576.14 | **LOC:** 1400 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 4.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.9%), Complexity Load (formerly Cognitive Load) (13.7%), Connectivity (formerly Api Exposure) (13.3%)
- **Documentation Coverage:** 3.7209% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_repr` **(Defensive Guards)** (Impact: 8.1)
    * *Intent:* """ Returned validator has a useful `__repr__`. """
  * `test_catches_invalid_func` **(Defensive Guards)** (Impact: 4.9)
    * *Intent:* """ Invalid match functions are caught. """
  * `test_hashability` **(Defensive Guards)** (Impact: 3.5)
    * *Intent:* """ Validator classes are hashable. """
  * `test_in_all` **(Defensive Guards)** (Impact: 3.2)
    * *Intent:* """ validator is in ``__all__``. """
  * `test_noncallable_validators` **(Defensive Guards)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 198
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 292`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 107`, Class / Struct Declarations `class_start: 31`
* *Risk/State:* State Mutation `state_mutation: 180`, Unreferenced Definitions `unreferenced_by_name: 51`
* *Architecture:* Public / Exported Surface `api: 134`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 84`, Documentation Blocks `doc: 119`, Test Assertions `test: 154`, Resource Cleanup (close/free/dispose) `cleanup: 37`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` .utils, attr, attr.exceptions, attr.validators, pytest, re, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `attrs-26.1.0/tests/test_slots.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.297)
- **Top Global Matches:** file_cluster_13: 7.297, file_cluster_15: 8.545, file_cluster_12: 8.627
- **Magnitude:** 465.78 | **LOC:** 1217 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 4.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (36.3%), Complexity Load (formerly Cognitive Load) (15.8%), Connectivity (formerly Api Exposure) (12.9%)
- **Documentation Coverage:** 43.0622% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_bare_inheritance_from_slots` **(Annotated & Test Methods)** (Impact: 5.9)
    * *Intent:* """ Inheriting from a bare attrs slotted class works. """
  * `test_inheritance_from_slots` **(Defensive Guards)** (Impact: 4.1)
    * *Intent:* """ Inheriting from an attrs slotted class works. """
  * `test_nonslots_these` **(Annotated & Test Methods)** (Impact: 3.7)
    * *Intent:* """ Enhancing a dict class using 'these' works. This will actually *replace* the class with another ...
  * `test_slots_with_multiple_cached_property_subclasses_works` **(Annotated & Test Methods)** (Impact: 3.7)
    * *Intent:* """ Multiple sub-classes shouldn't break cached properties. """
  * `__getattr__` **(Defensive Guards)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Cascading Flux:* 10 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 411`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 108`, Class / Struct Declarations `class_start: 68`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 132`, Duplicated Logic `duplicate_logic: 45`, Unreferenced Definitions `unreferenced_by_name: 46`
* *Architecture:* Public / Exported Surface `api: 97`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 148`, Documentation Blocks `doc: 49`, Test Assertions `test: 61`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` attr, attr._compat, attrs, functools, pickle, pympler.asizeof, pytest, unittest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `attrs-26.1.0/tests/test_funcs.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.685)
- **Top Global Matches:** file_cluster_13: 6.685, file_cluster_15: 7.862, file_cluster_11: 8.687
- **Magnitude:** 445.22 | **LOC:** 847 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 4.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.6%), Complexity Load (formerly Cognitive Load) (18.2%), Connectivity (formerly Api Exposure) (12.5%)
- **Documentation Coverage:** 8.9431% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_recurse_retain` **(Defensive Guards)** (Impact: 21.9)
    * *Intent:* """ Property tests for asserting collection types are retained. """
  * `test_recurse_property` **(Defensive Guards)** (Impact: 19.6)
    * *Intent:* """ Property tests for recursive asdict. """
  * `assert_proper_col_class` **(Defensive Guards)** (Impact: 18.6)
    * *Intent:* # Iterate over all attributes, and if they are lists or mappings # in the original, assert they are ...
  * `assert_proper_dict_class` **(Defensive Guards)** (Impact: 16.7)
  * `test_change` **(Defensive Guards)** (Impact: 8.9)
    * *Intent:* """ Changes work. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 207`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 32`
* *Risk/State:* State Mutation `state_mutation: 87`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Public / Exported Surface `api: 71`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 81`, Documentation Blocks `doc: 60`, Test Assertions `test: 64`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` .strategies, attr, attr._compat, attr.exceptions, attr.validators, collections, hypothesis, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `attrs-26.1.0/tests/test_dunders.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.914)
- **Top Global Matches:** file_cluster_13: 6.914, file_cluster_15: 7.57, file_cluster_11: 8.549
- **Magnitude:** 404.88 | **LOC:** 1043 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 4.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.1%), Connectivity (formerly Api Exposure) (12.4%), Complexity Load (formerly Cognitive Load) (11.5%)
- **Documentation Coverage:** 9.3023% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_copy_hash_cleared` **(Many-Argument Workhorses)** (Impact: 8.0)
    * *Intent:* """ Test that the default hash is recalculated after a copy operation. """
  * `test_hash_mirrors_eq` **(Defensive Guards)** (Impact: 6.0)
    * *Intent:* """ If `hash` is None, the hash generation mirrors `eq`. """
  * `test_validator_others` **(Defensive Guards)** (Impact: 6.0)
    * *Intent:* """ Does not interfere when setting non-attrs attributes. """
  * `test_hash_attribute_mirrors_eq` **(Defensive Guards)** (Impact: 5.8)
    * *Intent:* """ If `hash` is None, the hash generation mirrors `eq`. """
  * `_add_init` **(Stateful Encapsulated Methods)** (Impact: 5.0)
    * *Intent:* """ Add a __init__ method to *cls*. If *frozen* is True, make it immutable. This function used to be...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 242`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 33`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 104`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 55`
* *Architecture:* Public / Exported Surface `api: 81`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 97`, Documentation Blocks `doc: 65`, Test Assertions `test: 91`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` .utils, attr, attr._make, attr.validators, copy, hypothesis, hypothesis.strategies, inspect...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `attrs-26.1.0/src/attr/validators.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.339)
- **Top Global Matches:** file_cluster_12: 6.339, file_cluster_15: 7.475, file_cluster_11: 8.621
- **Magnitude:** 348.78 | **LOC:** 751 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **7**; blast radius 17.138; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.3%)
- **Documentation Coverage:** 32.8947% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `matches_re` **(Many-Argument Workhorses)** (Impact: 24.3)
  * `deep_mapping` **(Many-Argument Workhorses)** (Impact: 14.4)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 11.8)
    * *Intent:* """ We use a callable class to be able to change the ``__repr__``. """
  * `__call__` **(Defensive Guards)** (Impact: 7.3)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 7.2)
    * *Intent:* """ We use a callable class to be able to change the ``__repr__``. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 121`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 55`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 28`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.138
  * `Betweenness (structural):` 0.000909 | `Closeness (structural):` 0.188958
  * `Imports (Out-Degree: 4):` ._config, ._make, .converters, .exceptions, contextlib, operator, re
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `attrs-26.1.0/src/attr/_funcs.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.343)
- **Top Global Matches:** file_cluster_8: 5.343, file_cluster_6: 16.803, file_cluster_3: 19.515
- **Magnitude:** 342.48 | **LOC:** 498 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **5**; blast radius 24.667; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.2%), Complexity Load (formerly Cognitive Load) (61.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 61.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `astuple` **(Many-Argument Workhorses)** (Impact: 55.0)
  * `asdict` **(Many-Argument Workhorses)** (Impact: 48.5)
  * `_asdict_anything` **(Many-Argument Workhorses)** (Impact: 38.2)
  * `resolve_types` **(Many-Argument Workhorses)** (Impact: 15.9)
  * `assoc` **(Many-Argument Workhorses)** (Impact: 7.2)
    * *Intent:* """ Copy *inst* and apply *changes*. This is different from `evolve` that applies the changes to the...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 160
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 54`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 24.667
  * `Betweenness (structural):` 0.000869 | `Closeness (structural):` 0.198434
  * `Imports (Out-Degree: 3):` ._compat, ._make, .exceptions, copy, typing
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `attrs-26.1.0/tests/test_functional.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.328)
- **Top Global Matches:** file_cluster_13: 7.328, file_cluster_15: 8.206, file_cluster_11: 9.208
- **Magnitude:** 307.92 | **LOC:** 819 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 4.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.5%), Complexity Load (formerly Cognitive Load) (14.4%), Connectivity (formerly Api Exposure) (12.7%)
- **Documentation Coverage:** 9.5745% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_frozen_slots_combo` **(Many-Argument Workhorses)** (Impact: 24.2)
  * `test_auto_exc` **(Defensive Guards)** (Impact: 8.7)
    * *Intent:* """ Classes with auto_exc=True have a Exception-style __str__, compare and hash by id, and store the...
  * `test_subclassing_with_extra_attrs` **(Defensive Guards)** (Impact: 5.8)
    * *Intent:* """ Subclassing (where the subclass has extra attrs) does what you'd hope for. """
  * `test_pickle_attributes` **(Annotated & Test Methods)** (Impact: 4.3)
    * *Intent:* """ Pickling/un-pickling of Attribute instances works. """
  * `test_pickle_object` **(Annotated & Test Methods)** (Impact: 4.3)
    * *Intent:* """ Pickle object serialization works on all kinds of attrs classes. """
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 7 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 51`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 86`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 38`
* *Architecture:* Public / Exported Surface `api: 69`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 69`, Documentation Blocks `doc: 38`, Test Assertions `test: 69`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` attr, attr._compat, attr._make, attr.exceptions, copy, hypothesis, hypothesis.strategies, inspect...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `attrs-26.1.0/tests/test_hooks.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.27)
- **Top Global Matches:** file_cluster_12: 7.27, file_cluster_5: 8.383, file_cluster_13: 9.235
- **Magnitude:** 228.56 | **LOC:** 452 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 4.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.2%), Connectivity (formerly Api Exposure) (12.7%), Complexity Load (formerly Cognitive Load) (5.4%)
- **Documentation Coverage:** 47.3684% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hook` **(Compute Cores)** (Impact: 5.3)
  * `test_hook_remove_field` **(Annotated & Test Methods)** (Impact: 5.0)
    * *Intent:* """ It is possible to remove fields via the hook. """
  * `test_asdict` **(Generic / Templated Code)** (Impact: 4.7)
    * *Intent:* """ asdict() calls the hooks in attrs classes and in other datastructures like lists or dicts. """
  * `test_asdict_calls` **(Annotated & Test Methods)** (Impact: 4.4)
    * *Intent:* """ The correct instances and attribute names are passed to the hook. """
  * `hook` **(Defensive Guards)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 22`, Duplicated Logic `duplicate_logic: 7`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 48`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 21`, Test Assertions `test: 22`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, attr, datetime, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `attrs-26.1.0/tests/test_annotations.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.879)
- **Top Global Matches:** file_cluster_5: 7.879, file_cluster_12: 9.33, file_cluster_0: 10.967
- **Magnitude:** 207.38 | **LOC:** 701 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 4.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (35.7%), Connectivity (formerly Api Exposure) (12.2%), Complexity Load (formerly Cognitive Load) (2.9%)
- **Documentation Coverage:** 30.0971% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_auto_attribs` **(Defensive Guards)** (Impact: 9.7)
    * *Intent:* """ If *auto_attribs* is True, bare annotations are collected too. Defaults work and class variables...
  * `test_pipe` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* """ pipe() uses the input annotation of its first argument and the output annotation of its last arg...
  * `test_annotations_strings` **(Annotated & Test Methods)** (Impact: 3.3)
    * *Intent:* """ String annotations are passed into __init__ as is. The strings keep changing between releases. "...
  * `test_optional` **(Generic / Templated Code)** (Impact: 3.2)
    * *Intent:* """ optional() uses the annotations of the converter it wraps. """
  * `test_auto_attribs_subclassing` **(Annotated & Test Methods)** (Impact: 3.1)
    * *Intent:* """ Attributes from base classes are inherited, it doesn't matter if the subclass has annotations or...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 237`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 25`, Duplicated Logic `duplicate_logic: 9`, Unreferenced Definitions `unreferenced_by_name: 36`
* *Architecture:* Public / Exported Surface `api: 54`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 69`, Documentation Blocks `doc: 38`, Test Assertions `test: 48`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` attr, attr._make, attr.exceptions, attrs, pytest, sys, types, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `attrs-26.1.0/tests/test_cmp.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.326)
- **Top Global Matches:** file_cluster_10: 7.326, file_cluster_13: 7.506, file_cluster_15: 8.724
- **Magnitude:** 197.42 | **LOC:** 506 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 4.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (23.3%), Connectivity (formerly Api Exposure) (12.2%), Complexity Load (formerly Cognitive Load) (7.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_le_different_type` **(Defensive Guards)** (Impact: 6.7)
    * *Intent:* """ Less-than-or-equal values of diff. types are detected appropriately. """
  * `test_ge_different_type` **(Defensive Guards)** (Impact: 6.7)
    * *Intent:* """ Greater-than-or-equal values of diff. types are detected appropriately. """
  * `test_lt_different_type` **(Defensive Guards)** (Impact: 6.6)
    * *Intent:* """ Less-than values of different types are detected appropriately. """
  * `test_gt_different_type` **(Defensive Guards)** (Impact: 6.6)
    * *Intent:* """ Greater-than values of different types are detected appropriately. """
  * `test_ne` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* """ __ne__ docstring and qualified name should be well behaved. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 30`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 73`, Documentation Blocks `doc: 45`, Test Assertions `test: 67`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` attr._cmp, attr._compat, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `attrs-26.1.0/tests/test_next_gen.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.088)
- **Top Global Matches:** file_cluster_13: 7.088, file_cluster_15: 8.178, file_cluster_11: 8.318
- **Magnitude:** 176.14 | **LOC:** 584 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 4.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (36.9%), Connectivity (formerly Api Exposure) (11.9%), Complexity Load (formerly Cognitive Load) (4.0%)
- **Documentation Coverage:** 12.6761% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_setting_exception_mutable_attributes` **(Defensive Guards)** (Impact: 5.1)
    * *Intent:* """ contextlib.contextlib (re-)sets __traceback__ on raised exceptions. Ensure that works, as well a...
  * `_validate_y` **(Encapsulated Accessors)** (Impact: 4.2)
  * `_v` **(Encapsulated Accessors)** (Impact: 4.2)
  * `test_converts_and_validates_by_default` **(Stateful Encapsulated Methods)** (Impact: 4.0)
    * *Intent:* """ If no on_setattr is set, assume setters.convert, setters.validate. """
  * `test_auto_attribs_detect_fields_and_annotations` **(Stateful Encapsulated Methods)** (Impact: 3.8)
    * *Intent:* """ define infers auto_attribs=True if fields have type annotations """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 160`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 35`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 24`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Public / Exported Surface `api: 51`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 33`, Test Assertions `test: 51`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` attr, attr._compat, attr._make, attrs, attrs.converters, attrs.exceptions, attrs.filters, attrs.setters...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `attrs-26.1.0/tests/test_setattr.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.22)
- **Top Global Matches:** file_cluster_13: 7.22, file_cluster_15: 8.36, file_cluster_10: 8.937
- **Magnitude:** 172.82 | **LOC:** 464 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 4.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (36.7%), Connectivity (formerly Api Exposure) (11.9%)
- **Documentation Coverage:** 31.7647% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_setattr_inherited_do_not_reset_intermediate` **(Defensive Guards)** (Impact: 3.8)
  * `test_pipe` **(Defensive Guards)** (Impact: 3.5)
    * *Intent:* """ Multiple hooks are possible, in that case the last return value is used. They can be supplied us...
  * `test_validator` **(Defensive Guards)** (Impact: 3.2)
    * *Intent:* """ Validators are run and they don't alter the value. """
  * `test_setattr_inherited_do_not_reset` **(Annotated & Test Methods)** (Impact: 3.0)
    * *Intent:* """ If we inherit a __setattr__ that has been written by the user, we must not reset it unless neces...
  * `test_setattr_reset_if_no_custom_setattr` **(Defensive Guards)** (Impact: 2.9)
    * *Intent:* """ If a class with an active setattr is subclassed and no new setattr is generated, the __setattr__...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 138`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 29`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 55`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Documentation Blocks `doc: 23`, Test Assertions `test: 41`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` attr, attr.exceptions, attr.validators, pickle, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `attrs-26.1.0/tests/strategies.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.629)
- **Top Global Matches:** file_cluster_15: 6.629, file_cluster_16: 6.878, file_cluster_10: 7.811
- **Magnitude:** 157.14 | **LOC:** 217 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 10.293; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (76.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (44.7%), Complexity Load (formerly Cognitive Load) (22.5%)
- **Documentation Coverage:** 58.8235% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `simple_classes` **(Many-Argument Workhorses)** (Impact: 41.4)
  * `gen_attr_names` **(I/O & Config Routines)** (Impact: 4.8)
    * *Intent:* """ Generate names for attributes, 'a'...'z', then 'aa'...'zz'. ~702 different attribute names shoul...
  * `maybe_underscore_prefix` **(Compute Cores)** (Impact: 4.6)
    * *Intent:* """ A generator to sometimes prepend an underscore. """
  * `_create_hyp_nested_strategy` **(Stateful Encapsulated Methods)** (Impact: 2.7)
    * *Intent:* """ Create a recursive attrs class. Given a strategy for building (simpler) classes, create and retu...
  * `simple_attrs_with_metadata` **(I/O & Config Routines)** (Impact: 2.6)
    * *Intent:* """ Create a simple attribute with arbitrary metadata. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 83
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 39`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.293
  * `Betweenness (structural):` 0.001465 | `Closeness (structural):` 0.028571
  * `Imports (Out-Degree: 3):` .utils, attr, collections, functools, hypothesis, keyword, string
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `attrs-26.1.0/bench/test_benchmarks.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.253)
- **Top Global Matches:** file_cluster_13: 7.253, file_cluster_11: 7.41, file_cluster_0: 7.413
- **Magnitude:** 136.18 | **LOC:** 233 | **CtrlFlow:** 12.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 4.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (64.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 16.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_create_cached_property_class` **(Annotated & Test Methods)** (Impact: 3.6)
    * *Intent:* """ Benchmark creating a class with a cached property """
  * `test_repeated_access` **(Compute Cores)** (Impact: 3.3)
    * *Intent:* """ Benchmark repeated access to a cached property (should use stored value). """
  * `test_first_access` **(Parameter Forwarders)** (Impact: 3.2)
    * *Intent:* """ Benchmark first access to a cached property (computation + storage). """
  * `test_create_simple_class_make_class` **(Interface Declarations)** (Impact: 2.8)
    * *Intent:* """ Benchmark creating a simple class using attrs.make_class(). """
  * `test_create_frozen_class` **(Annotated & Test Methods)** (Impact: 2.6)
    * *Intent:* """ Benchmark creating a frozen class without any extras. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* State Mutation `state_mutation: 21`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 16`, Test Assertions `test: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, attrs, functools, pytest, time
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `attrs-26.1.0/tests/test_converters.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.346)
- **Top Global Matches:** file_cluster_13: 7.346, file_cluster_15: 7.643, file_cluster_10: 8.345
- **Magnitude:** 136.0 | **LOC:** 367 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 4.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (31.3%), Connectivity (formerly Api Exposure) (12.2%)
- **Documentation Coverage:** 13.2353% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_works_as_adapter` **(Defensive Guards)** (Impact: 3.0)
    * *Intent:* """ Converter instances work as adapters and pass the correct arguments to the wrapped converter cal...
  * `test_pickle` **(Defensive Guards)** (Impact: 2.6)
    * *Intent:* """ Wrapped converters can be pickled. """
  * `test_wrapped_annotation` **(Annotated & Test Methods)** (Impact: 2.5)
    * *Intent:* """ The return type of the wrapped converter is copied into its __call__ and ultimately into pipe's ...
  * `test_annotations_if_last_in_pipe` **(Defensive Guards)** (Impact: 2.4)
    * *Intent:* """ If the wrapped converter has annotations, they are copied to the Converter __call__. """
  * `test_instance` **(Annotated & Test Methods)** (Impact: 2.4)
    * *Intent:* """ Should work when set as an attrib. """
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 35`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 28`, Test Assertions `test: 38`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` attr, attr._compat, attr.converters, pickle, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `attrs-26.1.0/src/attr/_next_gen.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.842)
- **Top Global Matches:** file_cluster_15: 5.842, file_cluster_16: 7.889, file_cluster_2: 8.224
- **Magnitude:** 126.16 | **LOC:** 675 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **5**; blast radius 18.935; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.2%), Guard Balance (formerly Safety Score) (54.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (38.9%)
- **Documentation Coverage:** 41.1765% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `define` **(Many-Argument Workhorses)** (Impact: 58.8)
  * `field` **(Many-Argument Workhorses)** (Impact: 13.1)
  * `wrap` **(Defensive Guards)** (Impact: 11.5)
    * *Intent:* """ Making this a wrapper ensures this code runs during class creation. We also ensure that frozen-n...
  * `do_it` **(Parameter Forwarders)** (Impact: 3.0)
  * `asdict` **(Parameter Forwarders)** (Impact: 2.9)
    * *Intent:* """ Same as `attr.asdict`, except that collections types are always retained and dict is always used...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.935
  * `Betweenness (structural):` 0.001156 | `Closeness (structural):` 0.191737
  * `Imports (Out-Degree: 4):` ._funcs, ._make, .exceptions, .setters, functools
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `attrs-26.1.0/src/attr/_cmp.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.263)
- **Top Global Matches:** file_cluster_16: 5.263, file_cluster_15: 6.261, file_cluster_11: 8.325
- **Magnitude:** 118.78 | **LOC:** 161 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 9.944; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (32.7%)
- **Documentation Coverage:** 44.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cmp_using` **(Many-Argument Workhorses)** (Impact: 30.3)
  * `_make_operator` **(Stateful Encapsulated Methods)** (Impact: 6.2)
    * *Intent:* """ Create operator method. """
  * `method` **(Compute Cores)** (Impact: 5.6)
  * `_is_comparable_to` **(Encapsulated Accessors)** (Impact: 3.7)
    * *Intent:* """ Check whether `other` is comparable to `self`. """
  * `__init__` **(Parameter Forwarders)** (Impact: 2.0)
    * *Intent:* """ Initialize object with *value*. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.944
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.160964
  * `Imports (Out-Degree: 1):` ._make, functools, types
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `attrs-26.1.0/src/attr/__init__.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.174)
- **Top Global Matches:** file_cluster_5: 7.174, file_cluster_7: 9.91, file_cluster_12: 11.373
- **Magnitude:** 117.88 | **LOC:** 390 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 4.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `attrs` **(Many-Argument Workhorses)** (Impact: 6.3)
  * `attrs` **(Many-Argument Workhorses)** (Impact: 6.3)
  * `make_class` **(Many-Argument Workhorses)** (Impact: 6.0)
    * *Intent:* # TODO: add support for returning a proper attrs class from the mypy plugin # we use Any instead of ...
  * `attrib` **(Generic / Templated Code)** (Impact: 5.0)
    * *Intent:* # This form catches an explicit None or no default and infers the type from the # other arguments.
  * `attrib` **(Generic / Templated Code)** (Impact: 5.0)
    * *Intent:* # This form catches an explicit default argument.
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, State Mutation `state_mutation: 11`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 16`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` ._cmp, ._typing_compat, ._version_info, .converters, .exceptions, .filters, .setters, .validators...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `attrs-26.1.0/src/attr/converters.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.381)
- **Top Global Matches:** file_cluster_15: 6.381, file_cluster_0: 8.449, file_cluster_16: 8.671
- **Magnitude:** 101.64 | **LOC:** 163 | **CtrlFlow:** 32.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **3**; blast radius 17.051; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.0%), Connectivity (formerly Api Exposure) (59.9%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `default_if_none` **(Compute Cores)** (Impact: 21.9)
    * *Intent:* """ A converter that allows to replace `None` values by *default* or the result of *factory*. Args: ...
  * `optional` **(Defensive Guards)** (Impact: 13.5)
    * *Intent:* """ A converter that allows an attribute to be optional. An optional attribute is one which can be s...
  * `to_bool` **(Compute Cores)** (Impact: 7.6)
    * *Intent:* """ Convert "boolean" strings (for example, from environment variables) to real booleans. Values map...
  * `optional_converter` **(Parameter Forwarders)** (Impact: 4.2)
  * `default_if_none_converter` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.051
  * `Betweenness (structural):` 0.000629 | `Closeness (structural):` 0.180952
  * `Imports (Out-Degree: 2):` ._compat, ._make, typing
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `attrs-26.1.0/src/attr/validators.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.596)
- **Top Global Matches:** file_cluster_5: 6.596, file_cluster_7: 9.201, file_cluster_12: 10.155
- **Magnitude:** 97.98 | **LOC:** 141 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 4.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (73.0%), Guard Balance (formerly Safety Score) (71.0%), Mutation Surface (formerly State Flux) (70.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `or_` **(Many-Argument Workhorses)** (Impact: 3.3)
  * `or_` **(Parameter Forwarders)** (Impact: 3.0)
  * `or_` **(Parameter Forwarders)** (Impact: 2.8)
  * `or_` **(Parameter Forwarders)** (Impact: 2.5)
  * `not_` **(Generic / Templated Code)** (Impact: 2.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` attrs, types, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `attrs-26.1.0/src/attrs/__init__.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.348)
- **Top Global Matches:** file_cluster_5: 8.348, file_cluster_7: 9.293, file_cluster_14: 10.536
- **Magnitude:** 87.98 | **LOC:** 315 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 4.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (56.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `define` **(Many-Argument Workhorses)** (Impact: 5.9)
  * `define` **(Many-Argument Workhorses)** (Impact: 5.9)
  * `frozen` **(Many-Argument Workhorses)** (Impact: 5.9)
  * `frozen` **(Many-Argument Workhorses)** (Impact: 5.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 121`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 13`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 34`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` attr, sys, typing, typing_extensions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `attrs-26.1.0/docs/conf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.177)
- **Top Global Matches:** file_cluster_2: 2.177, file_cluster_17: 4.694, file_cluster_13: 5.702
- **Magnitude:** 85.82 | **LOC:** 201 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 4.975; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (77.6%), Complexity Load (formerly Cognitive Load) (53.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`
* *Risk/State:* State Mutation `state_mutation: 41`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 4.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` importlib, os, pathlib
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `attrs-26.1.0/tests/test_pattern_matching.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.72)
- **Top Global Matches:** file_cluster_13: 7.72, file_cluster_15: 8.606, file_cluster_9: 9.251
- **Magnitude:** 82.62 | **LOC:** 101 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 4.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (66.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (17.2%), Connectivity (formerly Api Exposure) (7.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_match_args_kw_only` **(Defensive Guards)** (Impact: 15.0)
    * *Intent:* """ kw_only classes don't generate __match_args__. kw_only fields are not included in __match_args__...
  * `test_simple_match_case` **(Defensive Guards)** (Impact: 6.2)
    * *Intent:* """ Simple match case statement works as expected with all class decorators. """
  * `test_explicit_match_args` **(Annotated & Test Methods)** (Impact: 5.2)
    * *Intent:* """ Does not overwrite a manually set empty __match_args__. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 4`, Test Assertions `test: 8`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` attr, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `attrs-26.1.0/tests/test_utils.py` (PYTHON) | Magnitude: 6.52 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 4), Public / Exported Surface (api: 3), Documentation Blocks (doc: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `attrs-26.1.0/tests/conftest.py` (PYTHON) | Magnitude: 15.38 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Space Indentation (indent_spaces: 12), Imports & Includes (import: 4), Calls & Signatures With Arguments (args: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `attrs-26.1.0/tests/test_packaging.py` (PYTHON) | Magnitude: 12.9 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Space Indentation (indent_spaces: 13), Test Assertions (test: 6), Defensive Checks (assert/try/guards) (safety: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `attrs-26.1.0/tests/test_config.py` (PYTHON) | Magnitude: 14.48 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Space Indentation (indent_spaces: 16), Defensive Checks (assert/try/guards) (safety: 6), Test Assertions (test: 6)
- `attrs-26.1.0/src/attr/__init__.py` (PYTHON) | Magnitude: 25.72 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Imports & Includes (import: 10), State Mutation (state_mutation: 8)
- `attrs-26.1.0/tests/test_validators.py` (PYTHON) | Magnitude: 576.14 | Delta: **0.134** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 755), Structural Keywords (return/def/void/export) (structural_boundaries: 292), Variable Declarations (core_var_decl: 188), snake_case Names (design_snake_case: 184)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `attrs-26.1.0/.github/workflows/pinact.yml` (YAML) | Magnitude: 15.36 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Imports & Includes (import: 2), Event Channels (emit/subscribe/poll) (events: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `attrs-26.1.0/.github/workflows/codspeed.yml` (YAML) | Magnitude: 5.08 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Calls & Signatures With Arguments (args: 5), Imports & Includes (import: 4), Immutability (const/readonly/final) (immutability_locks: 4)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `attrs-26.1.0/src/attr/__init__.py` -> **Severity: 2.58** (Bridge: 0.0263 * Flux: 98.0464%)
- `attrs-26.1.0/src/attr/_make.py` -> **Severity: 0.597** (Bridge: 0.006 * Flux: 100.0%)
- `attrs-26.1.0/src/attr/_version_info.py` -> **Severity: 0.362** (Bridge: 0.0036 * Flux: 99.9986%)
- `attrs-26.1.0/src/attrs/__init__.py` -> **Severity: 0.309** (Bridge: 0.0132 * Flux: 23.3639%)
- `attrs-26.1.0/src/attr/_next_gen.py` -> **Severity: 0.113** (Bridge: 0.0012 * Flux: 98.16%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `attrs-26.1.0/src/attr/_make.py` -> **Severity: 23.63** (Embedded: 0.3013 * Error Risk: 78.4182%)
- `attrs-26.1.0/src/attr/__init__.py` -> **Severity: 15.363** (Embedded: 0.2743 * Error Risk: 56.0124%)
- `attrs-26.1.0/src/attr/_compat.py` -> **Severity: 14.592** (Embedded: 0.2194 * Error Risk: 66.5013%)
- `attrs-26.1.0/src/attr/_funcs.py` -> **Severity: 14.134** (Embedded: 0.1984 * Error Risk: 71.23%)
- `attrs-26.1.0/src/attr/_config.py` -> **Severity: 13.325** (Embedded: 0.2262 * Error Risk: 58.904%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `attrs-26.1.0/src/attr/exceptions.py` -> **Severity: 5522.0** (Blast Radius: 55.22 * Doc Risk: 100.0%)
- `attrs-26.1.0/src/attr/_make.py` -> **Severity: 4199.951** (Blast Radius: 89.249 * Doc Risk: 47.0588%)
- `attrs-26.1.0/src/attr/__init__.py` -> **Severity: 2329.48** (Blast Radius: 58.237 * Doc Risk: 40.0%)
- `attrs-26.1.0/src/attr/_funcs.py` -> **Severity: 1507.428** (Blast Radius: 24.667 * Doc Risk: 61.1111%)
- `attrs-26.1.0/src/attr/_compat.py` -> **Severity: 1505.398** (Blast Radius: 52.689 * Doc Risk: 28.5714%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2804 call pairs -- scoped 42.0%, unique 0.0%, ambiguous 0.4%, external 57.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 2804 | 42.0% | 0.0% | 0.4% | 57.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 59 source files by call graph, 0 headers by include count, 47 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `attrs-26.1.0/src/attr/_make.py` | 5 (+17 possible) | 27 | 81 |
| `attrs-26.1.0/src/attr/_compat.py` | 4 | 8 | 9 |
| `attrs-26.1.0/src/attr/_version_info.py` | 2 (+3 possible) | 3 | 0 |
| `attrs-26.1.0/src/attr/__init__.py` | 1 | 0 | 0 |
| `attrs-26.1.0/src/attr/_version_info.pyi` | 1 | 1 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 23 | 23 | 0 |
| hypothesis | 7 | 10 | 0 |
| typing_extensions | 2 | 2 | 0 |
| pympler | 1 | 1 | 0 |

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
