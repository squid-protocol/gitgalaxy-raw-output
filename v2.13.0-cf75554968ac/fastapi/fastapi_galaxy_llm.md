# ARCHITECTURAL_BRIEF: fastapi
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/tiangolo/fastapi.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1423 analyzed artifact(s), 90718 LOC.
- **Load-bearing artifact:** `fastapi/__init__.py` -- 567 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `fastapi/routing.py` -- pulls in 34 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `fastapi/routing.py` at magnitude 1946.2 (structural weight, not risk).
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
| Total Artifacts | 2984 |
| Analyzed Artifacts (Scanned) | 1423 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1561 |
| Total LOC | 90718 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 47.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3723 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1396 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.5237 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 55 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 1117 | 84843 | 78.5% |
| MARKDOWN | 197 | 0 | 13.8% |
| XML | 48 | 2908 | 3.4% |
| YAML | 44 | 2101 | 3.1% |
| SHELL | 6 | 24 | 0.4% |
| JAVASCRIPT | 4 | 430 | 0.3% |
| CSS | 3 | 289 | 0.2% |
| HTML | 3 | 123 | 0.2% |
| PLAINTEXT | 1 | 0 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 1423 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 42%, Large Core Modules (2) 27%, Declarative / Non-Code 11%, Generic / Templated Code Files 9%, Parameter Forwarders Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1204 | 84.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 198 | 13.9% |
| Static: Minified & Vendor Opaque Mass | 21 | 1.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1561*

**Composition by Extension & Reason:**
- `.md`: 1353x Excluded (ignored directory: docs), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 6786 LOC)
- `.png`: 180x Excluded (Explicitly Denied Extension: '.png')
- `.yml`: 1x Excluded (Static Asset Blob without Intent: 1876 LOC), 1x Zero-Density Threshold (LOC: 590, Signals: 0), 1x Zero-Density Threshold (LOC: 388, Signals: 0)
- `.jpg`: 4x Excluded (Explicitly Denied Extension: '.jpg')
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.svg`: 1x Excluded (Static Asset Blob without Intent: 1376 LOC), 1x Excluded (Static Asset Blob without Intent: 1217 LOC), 1x Excluded (Static Asset Blob without Intent: 1982 LOC)
- `.py`: 1x Excluded (Saturation: Line 8 exceeds 500 chars), 1x Excluded (Saturation: Line 96 exceeds 500 chars), 1x Excluded (Saturation: Line 53 exceeds 500 chars)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cff`: 1x Excluded (Unsupported Extension: '.cff')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 5.9 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 84.3 | 37.1 | 46.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 10.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 1.9 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 9.4 | 6.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 19.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 17.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 7.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.6 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 2.8 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 73.8 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 99.7 | 0.6 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 216 | 75 | 0 | `scripts/translate.py` |
| cleanup | 447 | 140 | 0 | `tests/test_ws_router.py` |
| guards | 5505 | 666 | 10 | `tests/test_path.py` |
| danger | 1257 | 215 | 1 | `fastapi/routing.py` |
| concurrency | 1390 | 459 | 2 | `fastapi/routing.py` |
| connectivity | 6441 | 918 | 9 | `tests/test_response_model_as_return_annotation.py` |
| io | 267 | 66 | 0 | `docs/en/overrides/main.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 67 | 19 | 0 | `scripts/contributors.py` |
| time | 83 | 12 | 0 | `tests/test_serialize_response_dataclass.py` |
| serialization | 49 | 23 | 0 | `tests/test_dependency_yield_scope.py` |
| regex | 46 | 7 | 0 | `scripts/doc_parsing_utils.py` |
| events | 181 | 36 | 0 | `scripts/notify_translations.py` |
| tests | 3672 | 506 | 8 | `tests/test_path.py` |
| docs | 1049 | 76 | 0 | `fastapi/applications.py` |
| debt | 280 | 81 | 0 | `scripts/translate.py` |
| mutation | 17918 | 926 | 24 | `fastapi/routing.py` |
| dead_code | 3387 | 736 | 6 | `tests/test_path.py` |
| credential | 36 | 13 | 0 | `docs/en/docs/img/sponsors/jina-banner.svg` |
| threat | 1 | 1 | 0 | `docs/language_names.yml` |
| ml_ai | 1 | 1 | 0 | `scripts/translate.py` |
| ui | 49 | 15 | 0 | `docs/en/docs/css/custom.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `docs/en/overrides/main.html` (Hits: 52)
- `scripts/docs.py` (Hits: 31)
- `scripts/translate.py` (Hits: 12)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`fastapi/__init__.py`) — 567 inbound connections
2. **applications.py** (`fastapi/applications.py`) — 549 inbound connections
3. **testclient.py** (`fastapi/testclient.py`) — 443 inbound connections
4. **param_functions.py** (`fastapi/param_functions.py`) — 301 inbound connections
5. **utils.py** (`tests/utils.py`) — 111 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **routing.py** (`fastapi/routing.py`) — 34 outbound dependencies
2. **utils.py** (`fastapi/dependencies/utils.py`) — 30 outbound dependencies
3. **applications.py** (`fastapi/applications.py`) — 27 outbound dependencies
4. **utils.py** (`fastapi/openapi/utils.py`) — 23 outbound dependencies
5. **encoders.py** (`fastapi/encoders.py`) — 21 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `get_request_handler` **(Many-Argument Workhorses)** (@ `fastapi/routing.py`) -> Impact: **249.8** | LOC: 379
- `__init__` **(Many-Argument Workhorses)** (@ `fastapi/routing.py`) -> Impact: **186.0** | LOC: 165
- `get_openapi_path` **(Many-Argument Workhorses)** (@ `fastapi/openapi/utils.py`) -> Impact: **121.2** | LOC: 219
- `get_openapi` **(Many-Argument Workhorses)** (@ `fastapi/openapi/utils.py`) -> Impact: **117.0** | LOC: 93
- `jsonable_encoder` **(Many-Argument Workhorses)** (@ `fastapi/encoders.py`) -> Impact: **116.2** | LOC: 236
- `include_router` **(Many-Argument Workhorses)** (@ `fastapi/routing.py`) -> Impact: **106.1** | LOC: 252
- `analyze_param` **(Many-Argument Workhorses)** (@ `fastapi/dependencies/utils.py`) -> Impact: **104.5** | LOC: 167
- `app` **(Stateful Encapsulated Methods)** (@ `fastapi/routing.py`) -> Impact: **89.4** | LOC: 346
- `solve_dependencies` **(Many-Argument Workhorses)** (@ `fastapi/dependencies/utils.py`) -> Impact: **89.1** | LOC: 138
- `__init__` **(Many-Argument Workhorses)** (@ `fastapi/applications.py`) -> Impact: **76.6** | LOC: 960

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tests` | 206 | 9376.16 | 3.28% | 0.0% |
| `fastapi` | 23 | 3599.3 | 13.51% | 6.42% |
| `scripts` | 19 | 2825.08 | 39.21% | 9.17% |
| `fastapi/dependencies` | 3 | 1304.5 | 61.35% | 2.66% |
| `fastapi/openapi` | 5 | 866.12 | 16.98% | 1.64% |
| `docs_src/security` | 15 | 755.84 | 38.09% | 48.87% |
| `docs_src/dependencies` | 32 | 600.96 | 20.66% | 50.69% |
| `tests/test_request_params/test_body` | 6 | 583.0 | 0.0% | 0.0% |
| `tests/test_request_params/test_file` | 6 | 542.22 | 3.25% | 0.0% |
| `fastapi/_compat` | 3 | 526.72 | 41.51% | 8.83% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `docs_src/stream_data/tutorial001_py310.py` -> **99.9999%** Exposure
- `docs_src/app_testing/app_b_an_py310/test_main.py` -> **99.9905%** Exposure
- `docs_src/app_testing/app_b_py310/test_main.py` -> **99.9905%** Exposure
- `docs_src/dependency_testing/tutorial001_an_py310.py` -> **99.9447%** Exposure
- `docs_src/dependency_testing/tutorial001_py310.py` -> **99.9447%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `docs/en/docs/js/termynal.js` -> **100.0%** Exposure
- `docs_src/security/tutorial004_an_py310.py` -> **100.0%** Exposure
- `docs_src/security/tutorial004_py310.py` -> **100.0%** Exposure
- `docs_src/security/tutorial005_an_py310.py` -> **100.0%** Exposure
- `fastapi/dependencies/utils.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/test_path.py` -> **75** Orphaned Functions | **0** Duplicates
- `tests/test_response_model_as_return_annotation.py` -> **75** Orphaned Functions | **0** Duplicates
- `tests/test_dependency_wrapped.py` -> **30** Orphaned Functions | **12** Duplicates
- `tests/benchmarks/test_general_performance.py` -> **40** Orphaned Functions | **0** Duplicates
- `tests/test_dependency_contextmanager.py` -> **40** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `docs_src/security/tutorial003_py310.py` -> **99.7127%** Exposure
- `docs_src/security/tutorial003_an_py310.py` -> **99.5825%** Exposure
- `tests/test_tutorial/test_security/test_tutorial004.py` -> **99.257%** Exposure
- `tests/test_tutorial/test_security/test_tutorial005.py` -> **98.5886%** Exposure
- `docs_src/security/tutorial004_py310.py` -> **97.0502%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `5` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3356` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `fastapi/routing.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.197)
- **Top Global Matches:** file_cluster_5: 9.197, file_cluster_12: 10.761, file_cluster_4: 10.769
- **Magnitude:** 1946.2 | **LOC:** 4957 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 83.3%
- **Blast Radius:** changing it is visible to **45** in-repo importer(s); it depends on **34**; blast radius 13.053; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Concurrency Surface (formerly Concurrency) (98.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.6%)
- **Documentation Coverage:** 93.8596% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_request_handler` **(Many-Argument Workhorses)** (Impact: 249.8)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 186.0)
  * `include_router` **(Many-Argument Workhorses)** (Impact: 106.1)
  * `app` **(Stateful Encapsulated Methods)** (Impact: 89.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 67.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 26 instances
* *Amplified Cascading Flux:* 145 instances
* *Async & Concurrency (weighted view):* 193
* *State Mutation (weighted view):* 509
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 136`, Structural Keywords (return/def/void/export) `structural_boundaries: 268`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 112`, State Mutation `state_mutation: 219`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 43`, Async & Concurrency `concurrency: 63`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Documentation Blocks `doc: 237`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.053
  * `Betweenness (structural):` 0.002018 | `Closeness (structural):` 0.225031
  * `Imports (Out-Degree: 12):` annotated_doc, anyio, anyio.abc, collections.abc, contextlib, email.message, enum, fastapi...
  * `Imported By (In-Degree: 45):` (Excluded from Brief to save tokens)

### `fastapi/dependencies/utils.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 12.02)
- **Top Global Matches:** file_cluster_4: 12.02, file_cluster_6: 12.541, file_cluster_5: 13.968
- **Magnitude:** 1138.42 | **LOC:** 1058 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **30**; blast radius 1.778; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (94.9%), Complexity Load (formerly Cognitive Load) (87.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 97.1014% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `analyze_param` **(Many-Argument Workhorses)** (Impact: 104.5)
  * `solve_dependencies` **(Many-Argument Workhorses)** (Impact: 89.1)
  * `get_dependant` **(Many-Argument Workhorses)** (Impact: 43.3)
  * `request_params_to_args` **(Many-Argument Workhorses)** (Impact: 40.5)
  * `get_body_field` **(Many-Argument Workhorses)** (Impact: 30.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 161 instances
* *Async & Concurrency (weighted view):* 58
* *State Mutation (weighted view):* 525
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 150`, Structural Keywords (return/def/void/export) `structural_boundaries: 186`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 73`, State Mutation `state_mutation: 203`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 80`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.778
  * `Betweenness (structural):` 0.000951 | `Closeness (structural):` 0.152426
  * `Imports (Out-Degree: 12):` annotationlib, collections.abc, contextlib, copy, dataclasses, fastapi, fastapi._compat, fastapi.background...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `fastapi/openapi/utils.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 13.883)
- **Top Global Matches:** file_cluster_6: 13.883, file_cluster_8: 15.268, file_cluster_4: 19.592
- **Magnitude:** 691.32 | **LOC:** 607 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **23**; blast radius 4.535; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_openapi_path` **(Many-Argument Workhorses)** (Impact: 121.2)
  * `get_openapi` **(Many-Argument Workhorses)** (Impact: 117.0)
  * `_get_openapi_operation_parameters` **(Many-Argument Workhorses)** (Impact: 32.6)
  * `get_openapi_operation_metadata` **(Generic / Templated Code)** (Impact: 15.1)
  * `get_fields_from_routes` **(Defensive Guards)** (Impact: 14.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 103 instances
* *State Mutation (weighted view):* 340
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 56`, State Mutation `state_mutation: 134`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.535
  * `Betweenness (structural):` 0.001193 | `Closeness (structural):` 0.21367
  * `Imports (Out-Degree: 16):` collections.abc, copy, fastapi, fastapi._compat, fastapi.datastructures, fastapi.dependencies.models, fastapi.dependencies.utils, fastapi.encoders...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `scripts/doc_parsing_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.385)
- **Top Global Matches:** file_cluster_5: 7.385, file_cluster_12: 8.147, file_cluster_0: 9.396
- **Magnitude:** 606.0 | **LOC:** 734 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 2.944; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.7%), Complexity Load (formerly Cognitive Load) (47.5%), Connectivity (formerly Api Exposure) (46.1%)
- **Documentation Coverage:** 32.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_translation` **(Many-Argument Workhorses)** (Impact: 29.8)
    * *Intent:* # All checks # -------------------------------------------------------------------------------------...
  * `replace_multiline_code_block` **(Many-Argument Workhorses)** (Impact: 22.6)
  * `extract_header_permalinks` **(Compute Cores)** (Impact: 22.2)
    * *Intent:* # Header permalinks # ------------------------------------------------------------------------------...
  * `extract_multiline_code_blocks` **(Compute Cores)** (Impact: 21.8)
  * `_construct_html_link` **(Stateful Encapsulated Methods)** (Impact: 11.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 107 instances
* *State Mutation (weighted view):* 367
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 153`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.944
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004587
  * `Imports (Out-Degree: 0):` re, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `scripts/docs.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.502)
- **Top Global Matches:** file_cluster_4: 8.502, file_cluster_12: 9.874, file_cluster_5: 11.181
- **Magnitude:** 605.38 | **LOC:** 742 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.296; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.9%), Complexity Load (formerly Cognitive Load) (61.6%), Debt Markers (formerly Tech Debt) (43.7%)
- **Documentation Coverage:** 26.2712% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `remove_unused_docs_src` **(I/O & Config Routines)** (Impact: 38.4)
    * *Intent:* """ Delete .py files in docs_src that are not included in any .md file under docs/. """
  * `add_permalinks_page` **(Compute Cores)** (Impact: 37.7)
    * *Intent:* """ Add or update header permalinks in specific page of En docs. """
  * `generate_docs_src_versions_for_file` **(Compute Cores)** (Impact: 19.9)
  * `ensure_non_translated` **(I/O & Config Routines)** (Impact: 10.2)
    * *Intent:* """ Ensure there are no files in the non translatable pages. """
  * `copy_py39_to_py310` **(I/O & Config Routines)** (Impact: 9.4)
    * *Intent:* """ For each docs_src file/directory with a _py39 label that has no _py310 counterpart, copy it with...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 105 instances
* *State Mutation (weighted view):* 359
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 149`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* File & Network I/O `io: 31`, Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 17`
* *Defense:* Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.296
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` html.parser, http.server, jinja2, json, logging, mkdocs.utils, multiprocessing, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fastapi/applications.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.763)
- **Top Global Matches:** file_cluster_5: 7.763, file_cluster_12: 9.151, file_cluster_0: 10.626
- **Magnitude:** 519.96 | **LOC:** 4750 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **549** in-repo importer(s); it depends on **27**; blast radius 53.276; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (61.0%), Guard Balance (formerly Safety Score) (55.7%), Connectivity (formerly Api Exposure) (47.4%)
- **Documentation Coverage:** 96.9697% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 76.6)
  * `setup` **(Compute Cores)** (Impact: 19.7)
  * `get` **(Many-Argument Workhorses)** (Impact: 19.0)
  * `put` **(Many-Argument Workhorses)** (Impact: 19.0)
  * `post` **(Many-Argument Workhorses)** (Impact: 19.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 17 instances
* *Async & Concurrency (weighted view):* 31
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 129`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 65`, State Mutation `state_mutation: 42`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 33`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 261`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 53.276
  * `Betweenness (structural):` 0.005229 | `Closeness (structural):` 0.392588
  * `Imports (Out-Degree: 11):` annotated_doc, collections.abc, enum, fastapi, fastapi.datastructures, fastapi.exception_handlers, fastapi.exceptions, fastapi.logger...
  * `Imported By (In-Degree: 549):` (Excluded from Brief to save tokens)

### `tests/test_include_router_defaults_overrides.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.173)
- **Top Global Matches:** file_cluster_15: 7.173, file_cluster_2: 7.55, file_cluster_13: 8.001
- **Magnitude:** 439.84 | **LOC:** 7305 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.296; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.2%), Concurrency Surface (formerly Concurrency) (19.4%), Connectivity (formerly Api Exposure) (8.8%), Complexity Load (formerly Cognitive Load) (3.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_paths_level5` **(Defensive Guards)** (Impact: 31.0)
  * `test_paths_level3` **(Defensive Guards)** (Impact: 17.2)
  * `test_openapi` **(I/O & Config Routines)** (Impact: 4.5)
  * `dep0` **(Parameter Forwarders)** (Impact: 1.5)
  * `dep1` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 26 instances
* *Async & Concurrency (weighted view):* 52
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 54`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 49`, Async & Concurrency `concurrency: 22`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Test Assertions `test: 14`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.296
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` fastapi, fastapi.responses, fastapi.testclient, inline_snapshot, pytest, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scripts/translate.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.099)
- **Top Global Matches:** file_cluster_5: 8.099, file_cluster_12: 8.73, file_cluster_0: 8.913
- **Magnitude:** 341.84 | **LOC:** 455 | **CtrlFlow:** 12.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.296; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (76.3%), Complexity Load (formerly Cognitive Load) (60.8%), Debt Markers (formerly Tech Debt) (38.1%)
- **Documentation Coverage:** 47.619% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_pr` **(Many-Argument Workhorses)** (Impact: 30.1)
  * `translate_page` **(Many-Argument Workhorses)** (Impact: 13.0)
  * `translate_lang` **(Generic / Templated Code)** (Impact: 11.2)
  * `iter_all_en_paths` **(Type Conversions)** (Impact: 7.1)
    * *Intent:* """ Iterate on the markdown files to translate in order of priority. """
  * `commands_json` **(Compute Cores)** (Impact: 6.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 189
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 79`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 21`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.296
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` collections.abc, doc_parsing_utils, functools, git, github, json, os, pathlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fastapi/_compat/v2.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.825)
- **Top Global Matches:** file_cluster_5: 6.825, file_cluster_7: 9.792, file_cluster_12: 10.101
- **Magnitude:** 337.46 | **LOC:** 481 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **20**; blast radius 30.085; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (59.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_definitions` **(Many-Argument Workhorses)** (Impact: 33.1)
  * `get_schema_from_model_field` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `get_flat_models_from_annotation` **(Defensive Guards)** (Impact: 12.8)
  * `serialize_sequence_value` **(Defensive Guards)** (Impact: 12.7)
  * `get_flat_models_from_field` **(Defensive Guards)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, State Mutation `state_mutation: 57`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 30.085
  * `Betweenness (structural):` 6.3e-05 | `Closeness (structural):` 0.158314
  * `Imports (Out-Degree: 5):` collections.abc, copy, dataclasses, enum, fastapi, fastapi._compat, fastapi.openapi.constants, fastapi.types...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `fastapi/params.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.392)
- **Top Global Matches:** file_cluster_5: 8.392, file_cluster_7: 9.035, file_cluster_12: 9.763
- **Magnitude:** 294.86 | **LOC:** 755 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **12**; blast radius 16.575; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.0%), Connectivity (formerly Api Exposure) (49.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 69.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 67.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 9.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 9.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 66`, State Mutation `state_mutation: 36`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.575
  * `Betweenness (structural):` 0.000113 | `Closeness (structural):` 0.220981
  * `Imports (Out-Degree: 4):` ._compat, .datastructures, collections.abc, dataclasses, enum, fastapi.exceptions, fastapi.openapi.models, pydantic...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `tests/test_dependency_wrapped.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.383)
- **Top Global Matches:** file_cluster_13: 7.383, file_cluster_15: 8.722, file_cluster_0: 9.449
- **Magnitude:** 284.42 | **LOC:** 450 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.296; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (53.6%), Complexity Load (formerly Cognitive Load) (48.6%), Connectivity (formerly Api Exposure) (14.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `noop_wrap_async` **(Compute Cores)** (Impact: 14.3)
  * `wrapper` **(Compute Cores)** (Impact: 9.1)
  * `gen_wrapper` **(Annotated & Test Methods)** (Impact: 3.6)
  * `async_gen_wrapper` **(Annotated & Test Methods)** (Impact: 3.6)
  * `wrapper` **(Annotated & Test Methods)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 61
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 139`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 25`, Duplicated Logic `duplicate_logic: 12`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Public / Exported Surface `api: 84`, Async & Concurrency `concurrency: 46`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.296
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` asyncio, collections.abc, fastapi, fastapi.concurrency, fastapi.testclient, functools, inspect, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scripts/people.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.674)
- **Top Global Matches:** file_cluster_4: 10.674, file_cluster_5: 10.815, file_cluster_12: 11.73
- **Magnitude:** 277.08 | **LOC:** 484 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.296; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (77.8%), Complexity Load (formerly Cognitive Load) (58.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (48.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_discussions_experts` **(Compute Cores)** (Impact: 26.0)
  * `get_top_users` **(Generic / Templated Code)** (Impact: 10.0)
  * `get_graphql_response` **(Many-Argument Workhorses)** (Impact: 8.1)
  * `get_users_to_write` **(Generic / Templated Code)** (Impact: 7.0)
  * `__enter__` **(Compute Cores)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 167
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 85`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 23`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.296
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` collections, collections.abc, datetime, github, httpx, logging, math, pathlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_dependency_contextmanager.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.792)
- **Top Global Matches:** file_cluster_13: 7.792, file_cluster_15: 8.761, file_cluster_11: 8.8
- **Magnitude:** 270.44 | **LOC:** 400 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.296; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (26.3%), Connectivity (formerly Api Exposure) (14.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_sync_context_b_bg` **(Parameter Forwarders)** (Impact: 2.2)
  * `get_context_b_bg` **(Annotated & Test Methods)** (Impact: 2.0)
  * `asyncgen_state_try` **(Defensive Guards)** (Impact: 1.9)
  * `generator_state_try` **(Defensive Guards)** (Impact: 1.9)
  * `middleware` **(Annotated & Test Methods)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Async & Concurrency (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 168`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 50`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* Public / Exported Surface `api: 71`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 89`, Test Assertions `test: 33`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.296
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` fastapi, fastapi.responses, fastapi.testclient, json, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_path.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.964)
- **Top Global Matches:** file_cluster_2: 6.964, file_cluster_15: 7.157, file_cluster_11: 7.379
- **Magnitude:** 269.06 | **LOC:** 781 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.296; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (28.6%), Connectivity (formerly Api Exposure) (13.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_path_param_minlength_fo` **(Defensive Guards)** (Impact: 1.7)
  * `test_path_param_maxlength_foobar` **(Defensive Guards)** (Impact: 1.7)
  * `test_path_param_min_maxlength_foobar` **(Defensive Guards)** (Impact: 1.7)
  * `test_path_param_min_maxlength_f` **(Defensive Guards)** (Impact: 1.7)
  * `test_path_param_gt_2` **(Defensive Guards)** (Impact: 1.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 228`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 75`
* *Risk/State:* State Mutation `state_mutation: 76`, Unreferenced Definitions `unreferenced_by_name: 75`
* *Architecture:* Public / Exported Surface `api: 75`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 149`, Test Assertions `test: 75`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.296
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .main, fastapi.testclient
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_response_model_as_return_annotation.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.999)
- **Top Global Matches:** file_cluster_13: 5.999, file_cluster_2: 7.421, file_cluster_15: 7.717
- **Magnitude:** 259.48 | **LOC:** 1122 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.296; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (42.0%), Connectivity (formerly Api Exposure) (13.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (12.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_openapi_schema` **(I/O & Config Routines)** (Impact: 3.0)
  * `test_response_model_none_annotation_return_submodel_with_extra_data` **(Defensive Guards)** (Impact: 1.5)
  * `test_invalid_response_model_field` **(Annotated & Test Methods)** (Impact: 1.5)
  * `test_response_model_none_annotation_return_dict_with_extra_data` **(Defensive Guards)** (Impact: 1.4)
  * `test_response_model_list_of_model_no_annotation` **(Defensive Guards)** (Impact: 1.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 213`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 34`, Unreferenced Definitions `unreferenced_by_name: 75`
* *Architecture:* Public / Exported Surface `api: 116`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 73`, Test Assertions `test: 46`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.296
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` fastapi, fastapi.exceptions, fastapi.responses, fastapi.testclient, inline_snapshot, pydantic, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/en/docs/js/termynal.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.727)
- **Top Global Matches:** file_cluster_4: 7.727, file_cluster_10: 10.064, file_cluster_15: 10.306
- **Magnitude:** 228.32 | **LOC:** 265 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.9%)
- **Documentation Coverage:** 46.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Compute Cores)** (Impact: 34.0)
    * *Intent:* * Construct the widget's settings. */
  * `progress` **(Compute Cores)** (Impact: 9.5)
    * *Intent:* /** * Animate a progress bar. */
  * `_attributes` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* /** * Helper function for generating attributes string. * */
  * `start` **(I/O & Config Routines)** (Impact: 8.6)
    * *Intent:* /** * Start the animation and rener the lines depending on their data attributes. */
  * `init` **(I/O & Config Routines)** (Impact: 4.9)
    * *Intent:* /** * Initialise the widget, get lines, clear container and start animation. */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 22 instances
* *Async & Concurrency (weighted view):* 43
* *State Mutation (weighted view):* 94
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 50`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 13`
* *Defense:* Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.296
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_router_events.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.747)
- **Top Global Matches:** file_cluster_0: 7.747, file_cluster_13: 8.913, file_cluster_12: 9.726
- **Magnitude:** 226.76 | **LOC:** 379 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.296; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (27.9%), Connectivity (formerly Api Exposure) (13.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (12.8%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_router_events` **(Defensive Guards)** (Impact: 4.4)
  * `test_router_nested_lifespan_state` **(Defensive Guards)** (Impact: 4.3)
  * `test_startup_shutdown_handlers_as_parameters` **(Defensive Guards)** (Impact: 4.3)
    * *Intent:* """Test that startup/shutdown handlers passed as parameters to FastAPI are called correctly."""
  * `test_router_sync_generator_lifespan` **(Defensive Guards)** (Impact: 2.7)
    * *Intent:* """Test that a sync generator lifespan works via _wrap_gen_lifespan_context."""
  * `test_app_lifespan_state` **(Defensive Guards)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Async & Concurrency (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 180`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 52`, Duplicated Logic `duplicate_logic: 22`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 52`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 96`, Documentation Blocks `doc: 4`, Test Assertions `test: 14`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.296
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` collections.abc, contextlib, fastapi, fastapi.testclient, pydantic, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scripts/mkdocs_hooks.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.124)
- **Top Global Matches:** file_cluster_12: 7.124, file_cluster_5: 8.046, file_cluster_7: 9.324
- **Magnitude:** 216.7 | **LOC:** 183 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.296; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.3%), Debt Markers (formerly Tech Debt) (72.1%), Complexity Load (formerly Cognitive Load) (70.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `on_page_markdown` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `resolve_files` **(Defensive Guards)** (Impact: 16.8)
  * `generate_renamed_section_items` **(Defensive Guards)** (Impact: 13.3)
  * `on_config` **(Compute Cores)** (Impact: 9.1)
  * `on_files` **(Compute Cores)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 117
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 43`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 12`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.296
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` functools, material, mkdocs.config.defaults, mkdocs.structure.files, mkdocs.structure.nav, mkdocs.structure.pages, pathlib, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_sse.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.562)
- **Top Global Matches:** file_cluster_13: 7.562, file_cluster_12: 8.785, file_cluster_0: 8.932
- **Magnitude:** 207.3 | **LOC:** 319 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.296; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (91.2%), Guard Balance (formerly Safety Score) (33.8%), Complexity Load (formerly Cognitive Load) (25.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (14.7%)
- **Documentation Coverage:** 84.8485% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_async_generator_with_model` **(Defensive Guards)** (Impact: 9.4)
  * `test_sync_generator_with_model` **(Defensive Guards)** (Impact: 4.7)
  * `test_async_generator_no_annotation` **(Defensive Guards)** (Impact: 4.7)
  * `test_sync_generator_no_annotation` **(Defensive Guards)** (Impact: 4.7)
  * `test_post_method_sse` **(Defensive Guards)** (Impact: 4.7)
    * *Intent:* """SSE should work with POST (needed for MCP compatibility)."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 33`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* Public / Exported Surface `api: 46`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Documentation Blocks `doc: 5`, Test Assertions `test: 26`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.296
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` asyncio, collections.abc, fastapi, fastapi.responses, fastapi.routing, fastapi.sse, fastapi.testclient, pydantic...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_ws_router.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.873)
- **Top Global Matches:** file_cluster_12: 7.873, file_cluster_7: 9.671, file_cluster_5: 10.149
- **Magnitude:** 204.44 | **LOC:** 272 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.296; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (48.3%), Complexity Load (formerly Cognitive Load) (36.1%), Connectivity (formerly Api Exposure) (13.3%)
- **Documentation Coverage:** 84.8485% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wrapped_app` **(Parameter Forwarders)** (Impact: 4.5)
  * `make_app` **(Parameter Forwarders)** (Impact: 3.8)
  * `websocket_middleware` **(Parameter Forwarders)** (Impact: 3.8)
    * *Intent:* """ Helper to create a Starlette pure websocket middleware """
  * `middleware_constructor` **(Annotated & Test Methods)** (Impact: 3.5)
  * `routerindexparams` **(Parameter Forwarders)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Async & Concurrency (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 32`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 41`, Async & Concurrency `concurrency: 47`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 5`, Test Assertions `test: 17`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.296
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` fastapi, fastapi.middleware, fastapi.testclient, functools, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scripts/notify_translations.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.555)
- **Top Global Matches:** file_cluster_6: 9.555, file_cluster_4: 10.788, file_cluster_12: 15.957
- **Magnitude:** 196.26 | **LOC:** 433 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.296; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.6%), Guard Balance (formerly Safety Score) (62.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (12.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 37.1)
  * `get_graphql_response` **(Many-Argument Workhorses)** (Impact: 10.9)
  * `get_graphql_translation_discussion_comments` **(Generic / Templated Code)** (Impact: 6.1)
  * `get_graphql_translation_discussion_comments_edges` **(Generic / Templated Code)** (Impact: 2.5)
  * `create_comment` **(Parameter Forwarders)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 96
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 50`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 31`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.296
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` github, httpx, logging, pathlib, pydantic, pydantic_settings, random, sys...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_generate_unique_id_function.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.212)
- **Top Global Matches:** file_cluster_13: 7.212, file_cluster_15: 7.376, file_cluster_2: 7.559
- **Magnitude:** 196.08 | **LOC:** 1700 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.296; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (49.9%), Connectivity (formerly Api Exposure) (10.7%), Complexity Load (formerly Cognitive Load) (3.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_subrouter_top_level_include_overrides_generate_unique_id` **(I/O & Config Routines)** (Impact: 5.5)
  * `test_callback_override_generate_unique_id` **(I/O & Config Routines)** (Impact: 5.5)
  * `test_top_level_generate_unique_id` **(I/O & Config Routines)** (Impact: 4.5)
  * `test_router_overrides_generate_unique_id` **(I/O & Config Routines)** (Impact: 4.5)
  * `test_router_include_overrides_generate_unique_id` **(I/O & Config Routines)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 32`, Duplicated Logic `duplicate_logic: 13`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 52`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Test Assertions `test: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.296
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` fastapi, fastapi.routing, fastapi.testclient, inline_snapshot, pydantic, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fastapi/param_functions.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.443)
- **Top Global Matches:** file_cluster_5: 8.443, file_cluster_12: 9.828, file_cluster_7: 10.101
- **Magnitude:** 195.98 | **LOC:** 2461 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **301** in-repo importer(s); it depends on **9**; blast radius 25.543; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.2%), Connectivity (formerly Api Exposure) (37.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (31.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Body` **(Many-Argument Workhorses)** (Impact: 22.1)
  * `Path` **(Many-Argument Workhorses)** (Impact: 21.5)
  * `Query` **(Many-Argument Workhorses)** (Impact: 21.5)
  * `Header` **(Many-Argument Workhorses)** (Impact: 21.3)
  * `Form` **(Many-Argument Workhorses)** (Impact: 21.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 63`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 217`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.543
  * `Betweenness (structural):` 0.000569 | `Closeness (structural):` 0.277371
  * `Imports (Out-Degree: 4):` annotated_doc, collections.abc, fastapi, fastapi._compat, fastapi.datastructures, fastapi.openapi.models, pydantic, typing...
  * `Imported By (In-Degree: 301):` (Excluded from Brief to save tokens)

### `tests/benchmarks/test_general_performance.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.695)
- **Top Global Matches:** file_cluster_5: 6.695, file_cluster_12: 8.636, file_cluster_0: 9.783
- **Magnitude:** 190.66 | **LOC:** 400 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.296; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (63.6%), Guard Balance (formerly Safety Score) (39.6%), Connectivity (formerly Api Exposure) (13.6%), Complexity Load (formerly Cognitive Load) (6.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_bench_post_json` **(Stateful Encapsulated Methods)** (Impact: 2.8)
  * `_bench_get` **(Encapsulated Accessors)** (Impact: 2.5)
  * `test_sync_receiving_validated_pydantic_model` **(Defensive Guards)** (Impact: 2.2)
  * `test_sync_receiving_large_payload` **(Defensive Guards)** (Impact: 2.2)
  * `test_async_receiving_large_payload` **(Defensive Guards)** (Impact: 2.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 136`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 25`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* Public / Exported Surface `api: 69`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Test Assertions `test: 23`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.296
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` collections.abc, fastapi, fastapi.testclient, json, pydantic, pytest, sys, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fastapi/encoders.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 14.623)
- **Top Global Matches:** file_cluster_8: 14.623, file_cluster_6: 15.305, file_cluster_4: 21.485
- **Magnitude:** 187.94 | **LOC:** 348 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **21**; blast radius 7.237; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (40.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (18.7%)
- **Documentation Coverage:** 77.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `jsonable_encoder` **(Many-Argument Workhorses)** (Impact: 116.2)
  * `decimal_encoder` **(Type Conversions)** (Impact: 6.8)
    * *Intent:* # Adapted from Pydantic v1 # TODO: pv2 should this return strings instead? """ Encodes a Decimal as ...
  * `generate_encoders_by_class_tuples` **(Generic / Templated Code)** (Impact: 3.3)
  * `isoformat` **(Parameter Forwarders)** (Impact: 1.5)
    * *Intent:* # Taken from Pydantic v1 as is
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 21`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 11`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.237
  * `Betweenness (structural):` 2.6e-05 | `Closeness (structural):` 0.155189
  * `Imports (Out-Degree: 4):` ._compat, annotated_doc, collections, collections.abc, dataclasses, datetime, decimal, enum...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `docs_src/dependencies/tutorial001_02_an_py310.py` (PYTHON) | Magnitude: 15.34 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Public / Exported Surface (api: 5), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `docs_src/extra_models/tutorial004_py310.py` (PYTHON) | Magnitude: 7.36 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 5), Public / Exported Surface (api: 3), Variable Declarations (core_var_decl: 3)
- `docs_src/server_sent_events/tutorial003_py310.py` (PYTHON) | Magnitude: 12.66 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 7), Imports & Includes (import: 3), Variable Declarations (core_var_decl: 3)
- `docs_src/authentication_error_status_code/tutorial001_an_py310.py` (PYTHON) | Magnitude: 9.36 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 5), Public / Exported Surface (api: 4), Imports & Includes (import: 3)
- `tests/test_request_params/test_form/test_optional_list.py` (PYTHON) | Magnitude: 121.2 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 194), Structural Keywords (return/def/void/export) (structural_boundaries: 75), Variable Declarations (core_var_decl: 45), snake_case Names (design_snake_case: 41)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/test_tutorial/test_python_types/test_tutorial004.py` (PYTHON) | Magnitude: 2.16 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Defensive Checks (assert/try/guards) (safety: 1)
- `tests/test_tutorial/test_python_types/test_tutorial010.py` (PYTHON) | Magnitude: 2.16 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Defensive Checks (assert/try/guards) (safety: 1)
- `tests/test_tutorial/test_python_types/test_tutorial013.py` (PYTHON) | Magnitude: 2.16 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Defensive Checks (assert/try/guards) (safety: 1)
- `docs_src/extending_openapi/tutorial001_py310.py` (PYTHON) | Magnitude: 17.34 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tests/test_validation_error_context.py` (PYTHON) | Magnitude: 85.86 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Structural Keywords (return/def/void/export) (structural_boundaries: 66), Defensive Checks (assert/try/guards) (safety: 27), Public / Exported Surface (api: 23)
- `.github/workflows/pre-commit.yml` (YAML) | Magnitude: 16.96 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Branches & Conditionals (branch: 10), Calls & Signatures With Arguments (args: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8)
- `tests/test_tutorial/test_dependencies/test_tutorial008.py` (PYTHON) | Magnitude: 19.28 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 18)
- `tests/test_custom_route_class.py` (PYTHON) | Magnitude: 40.82 | Delta: **0.139** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Public / Exported Surface (api: 12), State Mutation (state_mutation: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `docs_src/schema_extra_example/tutorial005_an_py310.py` (PYTHON) | Magnitude: 10.56 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 5), Public / Exported Surface (api: 3)
- `tests/test_tutorial/test_extra_models/test_tutorial003.py` (PYTHON) | Magnitude: 21.14 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 136), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8)
- `tests/test_tutorial/test_dependencies/test_tutorial001_tutorial001_02.py` (PYTHON) | Magnitude: 18.66 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 171), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Test Assertions (test: 9), Variable Declarations (core_var_decl: 9)
- `tests/test_get_request_body.py` (PYTHON) | Magnitude: 18.76 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6)
- `tests/test_default_response_class.py` (PYTHON) | Magnitude: 109.94 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 97), Space Indentation (indent_spaces: 77), Public / Exported Surface (api: 45), Variable Declarations (core_var_decl: 41)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `docs_src/app_testing/app_a_py310/test_main.py` (PYTHON) | Magnitude: 4.34 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 3), Defensive Checks (assert/try/guards) (safety: 2), State Mutation (state_mutation: 2)
- `docs_src/app_testing/app_b_an_py310/test_main.py` (PYTHON) | Magnitude: 22.42 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13)
- `docs_src/app_testing/app_b_py310/test_main.py` (PYTHON) | Magnitude: 22.42 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13)
- `tests/test_tutorial/test_response_change_status_code/test_tutorial001.py` (PYTHON) | Magnitude: 5.62 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 7), Defensive Checks (assert/try/guards) (safety: 4), State Mutation (state_mutation: 3)
- `tests/test_tutorial/test_python_types/test_tutorial007.py` (PYTHON) | Magnitude: 4.3 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), State Mutation (state_mutation: 2), Variable Declarations (core_var_decl: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `fastapi/__init__.py` (PYTHON) | Magnitude: 16.42 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 60), Imports & Includes (import: 20), Dependency Injection (dependency_injection: 2), State Mutation (state_mutation: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/test_tutorial/test_body/test_tutorial003.py` (PYTHON) | Magnitude: 26.48 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 152), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 11)
- `tests/test_tutorial/test_body_multiple_params/test_tutorial001.py` (PYTHON) | Magnitude: 29.4 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 157), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 11)
- `tests/test_tutorial/test_advanced_middleware/test_tutorial002.py` (PYTHON) | Magnitude: 8.74 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8), State Mutation (state_mutation: 6), Variable Declarations (core_var_decl: 6)
- `tests/test_tutorial/test_schema_extra_example/test_tutorial001.py` (PYTHON) | Magnitude: 17.3 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8)
- `tests/test_tutorial/test_query_params/test_tutorial006.py` (PYTHON) | Magnitude: 22.2 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 139), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `scripts/people.py` (PYTHON) | Magnitude: 277.08 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 303), Variable Declarations (core_var_decl: 118), snake_case Names (design_snake_case: 105), State Mutation (state_mutation: 85)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/test.yml` -> Churn: **82.7%** | Cog Load: 16.7637% | Debt: 99.3054%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `fastapi/routing.py` -> **Sebastián Ramírez** (83.3% isolated ownership) | Magnitude: 1946.2
- `scripts/docs.py` -> **Sebastián Ramírez** (100.0% isolated ownership) | Magnitude: 605.38
- `scripts/translate.py` -> **Motov Yurii** (100.0% isolated ownership) | Magnitude: 341.84
- `fastapi/params.py` -> **Sofie Van Landeghem** (100.0% isolated ownership) | Magnitude: 294.86
- `tests/test_response_model_as_return_annotation.py` -> **Sebastián Ramírez** (100.0% isolated ownership) | Magnitude: 259.48

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `fastapi/routing.py` -> **Severity: 0.201** (Bridge: 0.002 * Flux: 99.6756%)
- `fastapi/applications.py` -> **Severity: 0.168** (Bridge: 0.0052 * Flux: 32.0709%)
- `fastapi/openapi/utils.py` -> **Severity: 0.119** (Bridge: 0.0012 * Flux: 100.0%)
- `fastapi/dependencies/utils.py` -> **Severity: 0.095** (Bridge: 0.001 * Flux: 100.0%)
- `fastapi/__init__.py` -> **Severity: 0.05** (Bridge: 0.003 * Flux: 16.7982%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `fastapi/applications.py` -> **Severity: 21.862** (Embedded: 0.3926 * Error Risk: 55.6865%)
- `fastapi/__init__.py` -> **Severity: 20.451** (Embedded: 0.4044 * Error Risk: 50.5714%)
- `fastapi/responses.py` -> **Severity: 18.46** (Embedded: 0.2308 * Error Risk: 80.0%)
- `fastapi/openapi/utils.py` -> **Severity: 17.81** (Embedded: 0.2137 * Error Risk: 83.3526%)
- `fastapi/datastructures.py` -> **Severity: 17.607** (Embedded: 0.2201 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `fastapi/applications.py` -> **Severity: 5166.158** (Blast Radius: 53.276 * Doc Risk: 96.9697%)
- `fastapi/_compat/v2.py` -> **Severity: 3008.5** (Blast Radius: 30.085 * Doc Risk: 100.0%)
- `fastapi/exceptions.py` -> **Severity: 2645.8** (Blast Radius: 26.458 * Doc Risk: 100.0%)
- `fastapi/param_functions.py` -> **Severity: 2554.3** (Blast Radius: 25.543 * Doc Risk: 100.0%)
- `fastapi/_compat/shared.py` -> **Severity: 1960.4** (Blast Radius: 19.604 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 137 literal sites + 2 sites through wrappers = 139
- **`panics_and_aborts`:** 201 literal sites + 1 sites through wrappers = 202

- `fake_save_user` (function, debug_prints, primitive): 1 call sites in 1 files -- `docs_src/extra_models/tutorial001_py310.py`
- `fake_save_user` (function, debug_prints, primitive): 1 call sites in 1 files -- `docs_src/extra_models/tutorial002_py310.py`
- `raise_value_error` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `tests/test_exception_handlers.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 11831 call pairs -- scoped 28.9%, unique 0.0%, ambiguous 17.5%, external 53.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 11693 | 29.0% | 0.0% | 17.7% | 53.3% |
| javascript | 130 | 23.1% | 0.0% | 2.3% | 74.6% |
| shell | 8 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 922 source files by call graph, 0 headers by include count, 501 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `fastapi/applications.py` | 549 (+7 possible) | 192 | 116 |
| `fastapi/exceptions.py` | 56 | 92 | 8 |
| `fastapi/routing.py` | 37 (+1 possible) | 21 | 119 |
| `fastapi/security/oauth2.py` | 18 (+3 possible) | 1 | 2 |
| `fastapi/datastructures.py` | 11 (+10 possible) | 37 | 133 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| inline_snapshot | 295 | 295 | 0 |
| pytest | 269 | 269 | 0 |
| pydantic | 232 | 246 | 0 |
| starlette | 41 | 76 | 0 |
| dirty_equals | 28 | 28 | 0 |
| pydantic_settings | 14 | 14 | 0 |
| typer | 14 | 14 | 0 |
| annotated_doc | 13 | 13 | 0 |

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
