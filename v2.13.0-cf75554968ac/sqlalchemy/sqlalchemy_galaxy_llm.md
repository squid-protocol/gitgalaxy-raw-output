# ARCHITECTURAL_BRIEF: sqlalchemy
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
- **Scope:** 871 analyzed artifact(s), 614492 LOC.
- **Load-bearing artifact:** `sqlalchemy-2.0.49/lib/sqlalchemy/__init__.py` -- 407 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `sqlalchemy-2.0.49/lib/sqlalchemy/testing/suite/test_types.py` -- pulls in 45 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `sqlalchemy-2.0.49/lib/sqlalchemy/sql/compiler.py` at magnitude 7367.1 (structural weight, not risk).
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
| Total Artifacts | 1002 |
| Analyzed Artifacts (Scanned) | 871 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 131 |
| Total LOC | 614492 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 86.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4625 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2023 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 38.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.1176 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 10 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 708 | 415695 | 81.3% |
| HTML | 140 | 194431 | 16.1% |
| JAVASCRIPT | 10 | 2544 | 1.1% |
| PLAINTEXT | 7 | 0 | 0.8% |
| CSS | 6 | 1822 | 0.7% |

## 4.1 SOURCE ENCODINGS
All 871 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 25%, Data / Markup / Trivial 24%, Parameter Forwarders Files 16%, Declarative / Non-Code 12%, Encapsulated Accessors Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 864 | 99.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 7 | 0.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 131*

**Composition by Extension & Reason:**
- `.html`: 3x Packed Payload Guard (Impossible Density: 4.60 hits/line), 3x Packed Payload Guard (Impossible Density: 4.45 hits/line), 2x Packed Payload Guard (Impossible Density: 4.22 hits/line)
- `.png`: 11x Excluded (Explicitly Denied Extension: '.png')
- `.rst`: 4x Excluded (Unsupported Extension: '.rst')
- `.js`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 6 exceeds 500 chars), 1x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.testpatch`: 4x Excluded (Unsupported Extension: '.testpatch')
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 2328 LOC), 1x Excluded (Machine-Generated Source Code Signature: 4771 LOC), 1x Excluded (Machine-Generated Source Code Signature: 286 LOC)
- `.dat`: 2x Excluded (Unsupported Extension: '.dat')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 23.7 | 15.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 92.3 | 56.1 | 57.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 5.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 13.9 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 32.8 | 13.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 5.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 25.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 19.5 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 58.1 | 85.5 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 23.2 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 4925 | 393 | 17 | `sqlalchemy-2.0.49/test/dialect/postgresql/test_types.py` |
| cleanup | 3959 | 366 | 11 | `sqlalchemy-2.0.49/test/engine/test_execute.py` |
| guards | 15415 | 528 | 52 | `sqlalchemy-2.0.49/test/sql/test_metadata.py` |
| danger | 11682 | 479 | 31 | `sqlalchemy-2.0.49/lib/sqlalchemy/sql/elements.py` |
| concurrency | 2497 | 216 | 5 | `sqlalchemy-2.0.49/test/ext/asyncio/test_engine.py` |
| connectivity | 51474 | 763 | 149 | `sqlalchemy-2.0.49/doc/changelog/changelog_06.html` |
| io | 116867 | 183 | 195 | `sqlalchemy-2.0.49/doc/genindex.html` |
| crypto | 2 | 2 | 0 | `sqlalchemy-2.0.49/examples/dogpile_caching/environment.py` |
| ipc | 12 | 5 | 0 | `sqlalchemy-2.0.49/lib/sqlalchemy/util/tool_support.py` |
| time | 395 | 74 | 0 | `sqlalchemy-2.0.49/test/dialect/postgresql/test_types.py` |
| serialization | 157 | 24 | 0 | `sqlalchemy-2.0.49/test/orm/test_pickled.py` |
| regex | 352 | 82 | 0 | `sqlalchemy-2.0.49/tools/format_docs_code.py` |
| events | 839 | 109 | 1 | `sqlalchemy-2.0.49/test/orm/test_events.py` |
| tests | 14141 | 254 | 60 | `sqlalchemy-2.0.49/test/sql/test_operators.py` |
| docs | 7387 | 630 | 22 | `sqlalchemy-2.0.49/lib/sqlalchemy/engine/interfaces.py` |
| debt | 5260 | 349 | 10 | `sqlalchemy-2.0.49/doc/changelog/changelog_10.html` |
| mutation | 258098 | 784 | 934 | `sqlalchemy-2.0.49/doc/core/sqlelement.html` |
| dead_code | 8159 | 269 | 26 | `sqlalchemy-2.0.49/test/sql/test_operators.py` |
| credential | 23 | 14 | 0 | `sqlalchemy-2.0.49/doc/dialects/postgresql.html` |
| threat | 71 | 8 | 0 | `sqlalchemy-2.0.49/test/orm/test_cascade.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 20008 | 148 | 25 | `sqlalchemy-2.0.49/doc/core/sqlelement.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.6**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `sqlalchemy-2.0.49/doc/genindex.html` (Hits: 8125)
- `sqlalchemy-2.0.49/doc/core/connections.html` (Hits: 5218)
- `sqlalchemy-2.0.49/doc/core/sqlelement.html` (Hits: 5160)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`sqlalchemy-2.0.49/lib/sqlalchemy/__init__.py`) — 407 inbound connections
2. **schema.py** (`sqlalchemy-2.0.49/lib/sqlalchemy/sql/schema.py`) — 368 inbound connections
3. **selectable.py** (`sqlalchemy-2.0.49/lib/sqlalchemy/sql/selectable.py`) — 295 inbound connections
4. **__init__.py** (`sqlalchemy-2.0.49/lib/sqlalchemy/orm/__init__.py`) — 284 inbound connections
5. **elements.py** (`sqlalchemy-2.0.49/lib/sqlalchemy/sql/elements.py`) — 246 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_types.py** (`sqlalchemy-2.0.49/lib/sqlalchemy/testing/suite/test_types.py`) — 45 outbound dependencies
2. **session.py** (`sqlalchemy-2.0.49/lib/sqlalchemy/orm/session.py`) — 40 outbound dependencies
3. **mapper.py** (`sqlalchemy-2.0.49/lib/sqlalchemy/orm/mapper.py`) — 39 outbound dependencies
4. **relationships.py** (`sqlalchemy-2.0.49/lib/sqlalchemy/orm/relationships.py`) — 36 outbound dependencies
5. **query.py** (`sqlalchemy-2.0.49/lib/sqlalchemy/orm/query.py`) — 34 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_instance_processor` **(Many-Argument Workhorses)** (@ `sqlalchemy-2.0.49/lib/sqlalchemy/orm/loading.py`) -> Impact: **317.3** | LOC: 443
- `assert_compile` **(Many-Argument Workhorses)** (@ `sqlalchemy-2.0.49/lib/sqlalchemy/testing/assertions.py`) -> Impact: **303.1** | LOC: 263
- `_emit_insert_statements` **(Many-Argument Workhorses)** (@ `sqlalchemy-2.0.49/lib/sqlalchemy/orm/persistence.py`) -> Impact: **226.1** | LOC: 322
- `EnglishStemmer` **(I/O & Config Routines)** (@ `sqlalchemy-2.0.49/doc/_static/english-stemmer.js`) -> Impact: **223.2** | LOC: 1063
  * *Intent:* // Generated from english.sbl by Snowball 3.0.1 - https://snowballstem.org/
- `visit_insert` **(Many-Argument Workhorses)** (@ `sqlalchemy-2.0.49/lib/sqlalchemy/sql/compiler.py`) -> Impact: **220.4** | LOC: 390
- `_deliver_insertmanyvalues_batches` **(Many-Argument Workhorses)** (@ `sqlalchemy-2.0.49/lib/sqlalchemy/sql/compiler.py`) -> Impact: **213.4** | LOC: 368
- `__init__` **(Many-Argument Workhorses)** (@ `sqlalchemy-2.0.49/lib/sqlalchemy/sql/schema.py`) -> Impact: **196.8** | LOC: 669
- `_init_compiled` **(Many-Argument Workhorses)** (@ `sqlalchemy-2.0.49/lib/sqlalchemy/engine/default.py`) -> Impact: **180.5** | LOC: 228
- `__init__` **(Many-Argument Workhorses)** (@ `sqlalchemy-2.0.49/lib/sqlalchemy/orm/mapper.py`) -> Impact: **174.3** | LOC: 671
- `visit_cte` **(Many-Argument Workhorses)** (@ `sqlalchemy-2.0.49/lib/sqlalchemy/sql/compiler.py`) -> Impact: **159.4** | LOC: 215

*Function archetypes referenced above:*
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `sqlalchemy-2.0.49/doc/changelog` | 26 | 52118.61 | 0.0% | 36.87% |
| `sqlalchemy-2.0.49/test/orm` | 64 | 48001.22 | 19.98% | 0.0% |
| `sqlalchemy-2.0.49/lib/sqlalchemy/orm` | 38 | 38197.96 | 51.46% | 16.82% |
| `sqlalchemy-2.0.49/lib/sqlalchemy/sql` | 31 | 31946.3 | 38.14% | 30.4% |
| `sqlalchemy-2.0.49/test/sql` | 38 | 31063.38 | 18.19% | 0.0% |
| `sqlalchemy-2.0.49/doc/core` | 19 | 23501.01 | 0.0% | 2.87% |
| `sqlalchemy-2.0.49/doc/orm` | 36 | 19958.83 | 0.0% | 0.89% |
| `sqlalchemy-2.0.49/doc/dialects` | 5 | 10550.0 | 0.0% | 4.83% |
| `sqlalchemy-2.0.49/lib/sqlalchemy/engine` | 19 | 9294.24 | 36.33% | 12.26% |
| `sqlalchemy-2.0.49/test/orm/declarative` | 11 | 9056.12 | 22.8% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `sqlalchemy-2.0.49/lib/sqlalchemy/dialects/mysql/types.py` -> **100.0%** Exposure
- `sqlalchemy-2.0.49/lib/sqlalchemy/ext/asyncio/result.py` -> **99.9998%** Exposure
- `sqlalchemy-2.0.49/doc/changelog/changelog_12.html` -> **99.998%** Exposure
- `sqlalchemy-2.0.49/doc/changelog/changelog_09.html` -> **99.9975%** Exposure
- `sqlalchemy-2.0.49/doc/changelog/changelog_10.html` -> **99.9961%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `sqlalchemy-2.0.49/doc/_static/_sphinx_javascript_frameworks_compat.js` -> **100.0%** Exposure
- `sqlalchemy-2.0.49/doc/_static/base-stemmer.js` -> **100.0%** Exposure
- `sqlalchemy-2.0.49/doc/_static/copybutton_funcs.js` -> **100.0%** Exposure
- `sqlalchemy-2.0.49/lib/sqlalchemy/connectors/pyodbc.py` -> **100.0%** Exposure
- `sqlalchemy-2.0.49/lib/sqlalchemy/cyextension/collections.pyx` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `sqlalchemy-2.0.49/test/sql/test_operators.py` -> **445** Orphaned Functions | **27** Duplicates
- `sqlalchemy-2.0.49/test/sql/test_metadata.py` -> **375** Orphaned Functions | **6** Duplicates
- `sqlalchemy-2.0.49/test/base/test_utils.py` -> **197** Orphaned Functions | **51** Duplicates
- `sqlalchemy-2.0.49/test/sql/test_selectable.py` -> **216** Orphaned Functions | **2** Duplicates
- `sqlalchemy-2.0.49/test/engine/test_execute.py` -> **166** Orphaned Functions | **24** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `sqlalchemy-2.0.49/test/engine/test_parseconnect.py` -> **23.2085%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `5` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `4039` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `sqlalchemy-2.0.49/lib/sqlalchemy/sql/compiler.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.198)
- **Top Global Matches:** file_cluster_4: 9.198, file_cluster_12: 9.312, file_cluster_5: 9.886
- **Magnitude:** 7367.1 | **LOC:** 8084 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **128** in-repo importer(s); it depends on **34**; blast radius 11.516; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (80.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.5%)
- **Documentation Coverage:** 90.5045% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_insert` **(Many-Argument Workhorses)** (Impact: 220.4)
  * `_deliver_insertmanyvalues_batches` **(Many-Argument Workhorses)** (Impact: 213.4)
  * `visit_cte` **(Many-Argument Workhorses)** (Impact: 159.4)
  * `visit_bindparam` **(Many-Argument Workhorses)** (Impact: 132.1)
  * `visit_select` **(Many-Argument Workhorses)** (Impact: 126.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 917 instances
* *State Mutation (weighted view):* 2995
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 951`, Structural Keywords (return/def/void/export) `structural_boundaries: 1144`, Calls & Signatures With Arguments `args: 364`, Function Declarations `func_start: 360`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 213`, State Mutation `state_mutation: 1161`, TODO / Stub Markers `planned_debt: 11`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 315`, Imports & Includes `import: 115`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 111`, Documentation Blocks `doc: 132`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.516
  * `Betweenness (structural):` 0.004298 | `Closeness (structural):` 0.347915
  * `Imports (Out-Degree: 28):` ..engine.cursor, ..engine.interfaces, ..exc, ..util, ..util.typing, ._typing, .annotation, .base...
  * `Imported By (In-Degree: 128):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/doc/core/sqlelement.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.976)
- **Top Global Matches:** file_cluster_13: 7.976, file_cluster_2: 10.252, file_cluster_10: 10.499
- **Magnitude:** 5059.26 | **LOC:** 8518 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **20**; blast radius 0.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (82.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.9%), Debt Markers (formerly Tech Debt) (18.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Api Near Db Sink:* 3 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 18196`, Calls & Signatures With Arguments `args: 1656`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 152`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* File & Network I/O `io: 5160`, Public / Exported Surface `api: 447`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.253
  * `Betweenness (structural):` 0.000111 | `Closeness (structural):` 0.003551
  * `Imports (Out-Degree: 17):` _sphinx_javascript_frameworks_compat.js, changelog.css, clipboard.min.js, copybutton.css, copybutton.js, default.css, docs.css, doctools.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/doc/core/connections.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.693)
- **Top Global Matches:** file_cluster_13: 7.693, file_cluster_2: 9.926, file_cluster_10: 10.23
- **Magnitude:** 4709.47 | **LOC:** 8075 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **21**; blast radius 0.249; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (86.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.9%), Mutation Surface (formerly State Flux) (8.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Api Near Db Sink:* 15 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 14427`, Calls & Signatures With Arguments `args: 1439`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 5218`, Public / Exported Surface `api: 350`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.249
  * `Betweenness (structural):` 0.000117 | `Closeness (structural):` 0.003168
  * `Imports (Out-Degree: 18):` _sphinx_javascript_frameworks_compat.js, changelog.css, clipboard.min.js, copybutton.css, copybutton.js, default.css, docs.css, doctools.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/doc/dialects/postgresql.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.656)
- **Top Global Matches:** file_cluster_13: 7.656, file_cluster_2: 9.983, file_cluster_10: 10.245
- **Magnitude:** 4125.23 | **LOC:** 6837 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **20**; blast radius 0.251; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (82.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.8%), Debt Markers (formerly Tech Debt) (7.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Api Near Db Sink:* 2 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 14457`, Calls & Signatures With Arguments `args: 1274`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 3384`, Public / Exported Surface `api: 404`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.251
  * `Betweenness (structural):` 3.9e-05 | `Closeness (structural):` 0.00777
  * `Imports (Out-Degree: 17):` _sphinx_javascript_frameworks_compat.js, changelog.css, clipboard.min.js, copybutton.css, copybutton.js, default.css, docs.css, doctools.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/doc/changelog/changelog_06.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.648)
- **Top Global Matches:** file_cluster_13: 6.648, file_cluster_2: 8.165, file_cluster_17: 8.821
- **Magnitude:** 4090.28 | **LOC:** 5316 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **21**; blast radius 0.248; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.9%), Debt Markers (formerly Tech Debt) (39.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Api Near Db Sink:* 8 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3772`, Calls & Signatures With Arguments `args: 497`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 71`
* *Architecture:* File & Network I/O `io: 2552`, Public / Exported Surface `api: 1271`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.248
  * `Betweenness (structural):` 0.000242 | `Closeness (structural):` 0.003353
  * `Imports (Out-Degree: 18):` _sphinx_javascript_frameworks_compat.js, changelog.css, clipboard.min.js, copybutton.css, copybutton.js, default.css, docs.css, doctools.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/doc/changelog/changelog_10.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.386)
- **Top Global Matches:** file_cluster_13: 7.386, file_cluster_2: 9.094, file_cluster_10: 9.65
- **Magnitude:** 3850.98 | **LOC:** 5170 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **21**; blast radius 0.248; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Connectivity (formerly Api Exposure) (98.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Api Near Db Sink:* 2 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4091`, Calls & Signatures With Arguments `args: 608`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 424`
* *Architecture:* File & Network I/O `io: 3564`, Public / Exported Surface `api: 970`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.248
  * `Betweenness (structural):` 0.00013 | `Closeness (structural):` 0.002546
  * `Imports (Out-Degree: 18):` _sphinx_javascript_frameworks_compat.js, changelog.css, clipboard.min.js, copybutton.css, copybutton.js, default.css, docs.css, doctools.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/doc/orm/extensions/asyncio.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.895)
- **Top Global Matches:** file_cluster_13: 7.895, file_cluster_2: 10.151, file_cluster_10: 10.339
- **Magnitude:** 3723.78 | **LOC:** 6178 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **20**; blast radius 0.254; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (79.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (50.0%), Mutation Surface (formerly State Flux) (8.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Api Near Db Sink:* 6 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 11475`, Calls & Signatures With Arguments `args: 1016`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 4324`, Public / Exported Surface `api: 287`, Async & Concurrency `concurrency: 156`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.254
  * `Betweenness (structural):` 0.00124 | `Closeness (structural):` 0.005094
  * `Imports (Out-Degree: 17):` _sphinx_javascript_frameworks_compat.js, changelog.css, clipboard.min.js, copybutton.css, copybutton.js, default.css, docs.css, doctools.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/doc/changelog/changelog_13.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.347)
- **Top Global Matches:** file_cluster_13: 7.347, file_cluster_2: 9.097, file_cluster_10: 9.639
- **Magnitude:** 3647.06 | **LOC:** 4871 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **21**; blast radius 0.236; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Connectivity (formerly Api Exposure) (91.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Api Near Db Sink:* 2 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3943`, Calls & Signatures With Arguments `args: 596`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 298`
* *Architecture:* File & Network I/O `io: 3700`, Public / Exported Surface `api: 925`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.236
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001992
  * `Imports (Out-Degree: 17):` _sphinx_javascript_frameworks_compat.js, changelog.css, clipboard.min.js, copybutton.css, copybutton.js, default.css, docs.css, doctools.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/doc/changelog/changelog_09.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.443)
- **Top Global Matches:** file_cluster_13: 7.443, file_cluster_2: 9.201, file_cluster_10: 9.729
- **Magnitude:** 3621.93 | **LOC:** 4799 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **21**; blast radius 0.248; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Connectivity (formerly Api Exposure) (98.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Api Near Db Sink:* 2 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4095`, Calls & Signatures With Arguments `args: 536`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 409`
* *Architecture:* File & Network I/O `io: 3286`, Public / Exported Surface `api: 944`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.248
  * `Betweenness (structural):` 0.000164 | `Closeness (structural):` 0.002749
  * `Imports (Out-Degree: 18):` _sphinx_javascript_frameworks_compat.js, changelog.css, clipboard.min.js, copybutton.css, copybutton.js, default.css, docs.css, doctools.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/doc/core/metadata.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.893)
- **Top Global Matches:** file_cluster_13: 7.893, file_cluster_2: 10.145, file_cluster_10: 10.4
- **Magnitude:** 3505.46 | **LOC:** 5735 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **20**; blast radius 0.25; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (88.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.9%), Debt Markers (formerly Tech Debt) (12.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10661`, Calls & Signatures With Arguments `args: 1298`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 53`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 3944`, Public / Exported Surface `api: 322`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.25
  * `Betweenness (structural):` 0.000136 | `Closeness (structural):` 0.005443
  * `Imports (Out-Degree: 17):` _sphinx_javascript_frameworks_compat.js, changelog.css, clipboard.min.js, copybutton.css, copybutton.js, default.css, docs.css, doctools.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/test/orm/test_query.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.021)
- **Top Global Matches:** file_cluster_12: 8.021, file_cluster_15: 8.43, file_cluster_16: 9.393
- **Magnitude:** 3479.7 | **LOC:** 7956 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **20**; blast radius 0.341; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (88.7%), Guard Balance (formerly Safety Score) (58.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (23.7%)
- **Documentation Coverage:** 84.3023% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_iter_combinations` **(Many-Argument Workhorses)** (Impact: 40.0)
  * `test_unhashable_types` **(Many-Argument Workhorses)** (Impact: 29.8)
  * `test_filter_by_against_joined_entity` **(Many-Argument Workhorses)** (Impact: 29.1)
    * *Intent:* """test #7244"""
  * `go` **(Many-Argument Workhorses)** (Impact: 28.9)
  * `assert_row_keys` **(Defensive Guards)** (Impact: 19.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 130 instances
* *Api Near Db Sink:* 174 instances
* *State Mutation (weighted view):* 1657
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 119`, Structural Keywords (return/def/void/export) `structural_boundaries: 893`, Calls & Signatures With Arguments `args: 512`, Function Declarations `func_start: 430`, Class / Struct Declarations `class_start: 53`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 51`, State Mutation `state_mutation: 1397`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 460`, Imports & Includes `import: 92`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 142`, Documentation Blocks `doc: 108`, Test Assertions `test: 400`, Resource Cleanup (close/free/dispose) `cleanup: 64`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.341
  * `Betweenness (structural):` 0.021119 | `Closeness (structural):` 0.169127
  * `Imports (Out-Degree: 52):` collections.abc, contextlib, functools, sqlalchemy, sqlalchemy.dialects, sqlalchemy.engine, sqlalchemy.ext.compiler, sqlalchemy.orm...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/test/sql/test_metadata.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.199)
- **Top Global Matches:** file_cluster_15: 8.199, file_cluster_12: 8.914, file_cluster_16: 9.198
- **Magnitude:** 3309.56 | **LOC:** 6288 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **14**; blast radius 0.279; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (31.8%), Connectivity (formerly Api Exposure) (13.3%)
- **Documentation Coverage:** 96.2113% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_table_w_two_same_named_columns` **(Many-Argument Workhorses)** (Impact: 47.5)
  * `test_copy` **(Defensive Guards)** (Impact: 31.8)
  * `test_merge_column` **(Defensive Guards)** (Impact: 29.1)
  * `test_dont_merge_column` **(Many-Argument Workhorses)** (Impact: 22.3)
  * `test_merge_column_identity` **(Many-Argument Workhorses)** (Impact: 21.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 159 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 1452
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 184`, Structural Keywords (return/def/void/export) `structural_boundaries: 1039`, Calls & Signatures With Arguments `args: 459`, Function Declarations `func_start: 444`, Class / Struct Declarations `class_start: 45`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 1134`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 375`
* *Architecture:* Public / Exported Surface `api: 449`, Imports & Includes `import: 77`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 290`, Documentation Blocks `doc: 17`, Test Assertions `test: 387`, Resource Cleanup (close/free/dispose) `cleanup: 66`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.279
  * `Betweenness (structural):` 0.000582 | `Closeness (structural):` 0.005856
  * `Imports (Out-Degree: 28):` contextlib, pickle, sqlalchemy, sqlalchemy.engine, sqlalchemy.engine.default, sqlalchemy.ext.compiler, sqlalchemy.schema, sqlalchemy.sql...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/lib/sqlalchemy/sql/schema.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.6)
- **Top Global Matches:** file_cluster_5: 7.6, file_cluster_12: 9.883, file_cluster_7: 10.889
- **Magnitude:** 3235.66 | **LOC:** 6226 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **368** in-repo importer(s); it depends on **26**; blast radius 14.697; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.5%), Complexity Load (formerly Cognitive Load) (62.8%)
- **Documentation Coverage:** 77.4744% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 196.8)
  * `reflect` **(Many-Argument Workhorses)** (Impact: 91.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 84.7)
  * `_set_parent` **(Many-Argument Workhorses)** (Impact: 74.8)
  * `_merge` **(Many-Argument Workhorses)** (Impact: 66.6)
    * *Intent:* """merge the elements of another column into this one. this is used by ORM pep-593 merge and will li...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 368 instances
* *State Mutation (weighted view):* 1264
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 435`, Structural Keywords (return/def/void/export) `structural_boundaries: 618`, Calls & Signatures With Arguments `args: 203`, Function Declarations `func_start: 198`, Class / Struct Declarations `class_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 189`, State Mutation `state_mutation: 528`, TODO / Stub Markers `planned_debt: 5`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* Public / Exported Surface `api: 103`, Imports & Includes `import: 80`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 125`, Documentation Blocks `doc: 91`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.697
  * `Betweenness (structural):` 0.008431 | `Closeness (structural):` 0.428601
  * `Imports (Out-Degree: 26):` ..engine, ..engine.interfaces, ..engine.reflection, ..event, ..exc, ..inspection, ..sql.selectable, ..util...
  * `Imported By (In-Degree: 368):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/doc/changelog/changelog_07.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.899)
- **Top Global Matches:** file_cluster_13: 6.899, file_cluster_2: 8.395, file_cluster_17: 9.052
- **Magnitude:** 3197.91 | **LOC:** 4932 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **21**; blast radius 0.248; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Debt Markers (formerly Tech Debt) (99.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Api Near Db Sink:* 8 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3413`, Calls & Signatures With Arguments `args: 358`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`, FIXME / HACK Markers `fragile_debt: 246`
* *Architecture:* File & Network I/O `io: 2692`, Public / Exported Surface `api: 1116`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.248
  * `Betweenness (structural):` 0.000221 | `Closeness (structural):` 0.00316
  * `Imports (Out-Degree: 18):` _sphinx_javascript_frameworks_compat.js, changelog.css, clipboard.min.js, copybutton.css, copybutton.js, default.css, docs.css, doctools.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/lib/sqlalchemy/orm/strategies.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 4.245)
- **Top Global Matches:** file_cluster_4: 4.245, file_cluster_6: 10.171, file_cluster_16: 10.344
- **Magnitude:** 3095.52 | **LOC:** 3483 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **29**; blast radius 0.846; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.7%), Complexity Load (formerly Cognitive Load) (66.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_emit_lazyload` **(Many-Argument Workhorses)** (Impact: 127.2)
  * `_create_eager_join` **(Many-Argument Workhorses)** (Impact: 110.7)
  * `_load_for_path` **(Many-Argument Workhorses)** (Impact: 105.4)
  * `_load_for_state` **(Many-Argument Workhorses)** (Impact: 98.9)
  * `setup_query` **(Many-Argument Workhorses)** (Impact: 72.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 357 instances
* *State Mutation (weighted view):* 1203
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 388`, Structural Keywords (return/def/void/export) `structural_boundaries: 325`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 489`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* Public / Exported Surface `api: 60`, Imports & Includes `import: 51`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.846
  * `Betweenness (structural):` 0.000341 | `Closeness (structural):` 0.230891
  * `Imports (Out-Degree: 36):` ..event, ..exc, ..inspect, ..log, ..sql, ..sql.elements, ..sql.selectable, ..util...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/doc/changelog/changelog_12.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.381)
- **Top Global Matches:** file_cluster_13: 7.381, file_cluster_2: 9.093, file_cluster_10: 9.66
- **Magnitude:** 3084.24 | **LOC:** 4122 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **21**; blast radius 0.248; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Connectivity (formerly Api Exposure) (97.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Api Near Db Sink:* 6 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3282`, Calls & Signatures With Arguments `args: 440`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`, FIXME / HACK Markers `fragile_debt: 356`
* *Architecture:* File & Network I/O `io: 3000`, Public / Exported Surface `api: 787`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.248
  * `Betweenness (structural):` 4.8e-05 | `Closeness (structural):` 0.002165
  * `Imports (Out-Degree: 18):` _sphinx_javascript_frameworks_compat.js, changelog.css, clipboard.min.js, copybutton.css, copybutton.js, default.css, docs.css, doctools.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/lib/sqlalchemy/sql/elements.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.463)
- **Top Global Matches:** file_cluster_5: 8.463, file_cluster_7: 11.159, file_cluster_12: 11.445
- **Magnitude:** 3079.68 | **LOC:** 5590 | **CtrlFlow:** 12.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **246** in-repo importer(s); it depends on **29**; blast radius 19.373; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.2%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 89.6124% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 105.8)
  * `_make_proxy` **(Many-Argument Workhorses)** (Impact: 39.0)
  * `_gen_tq_label` **(Many-Argument Workhorses)** (Impact: 38.8)
  * `_compile_w_cache` **(Many-Argument Workhorses)** (Impact: 37.2)
  * `_construct_for_op` **(Many-Argument Workhorses)** (Impact: 30.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 285 instances
* *State Mutation (weighted view):* 1059
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 335`, Structural Keywords (return/def/void/export) `structural_boundaries: 1103`, Calls & Signatures With Arguments `args: 413`, Function Declarations `func_start: 413`, Class / Struct Declarations `class_start: 55`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 365`, State Mutation `state_mutation: 489`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 7`, Duplicated Logic `duplicate_logic: 63`
* *Architecture:* Public / Exported Surface `api: 235`, Imports & Includes `import: 103`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 71`, Documentation Blocks `doc: 104`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 19.373
  * `Betweenness (structural):` 0.007477 | `Closeness (structural):` 0.389953
  * `Imports (Out-Degree: 28):` ..engine, ..engine.interfaces, ..engine.result, ..exc, ..inspection, ..util, ..util.typing, ._typing...
  * `Imported By (In-Degree: 246):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/lib/sqlalchemy/dialects/postgresql/base.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.118)
- **Top Global Matches:** file_cluster_12: 7.118, file_cluster_4: 7.234, file_cluster_15: 8.165
- **Magnitude:** 3024.48 | **LOC:** 5379 | **CtrlFlow:** 13.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **24**; blast radius 0.387; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (91.9%), Complexity Load (formerly Cognitive Load) (88.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 98.3099% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_multi_indexes` **(Many-Argument Workhorses)** (Impact: 98.0)
  * `_reflect_type` **(Many-Argument Workhorses)** (Impact: 89.5)
  * `_split_multihost_from_url` **(Defensive Guards)** (Impact: 56.1)
  * `get_multi_foreign_keys` **(Many-Argument Workhorses)** (Impact: 52.5)
  * `get_column_specification` **(Many-Argument Workhorses)** (Impact: 46.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 383 instances
* *Api Near Db Sink:* 4 instances
* *State Mutation (weighted view):* 1339
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 348`, Structural Keywords (return/def/void/export) `structural_boundaries: 657`, Calls & Signatures With Arguments `args: 195`, Function Declarations `func_start: 194`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, State Mutation `state_mutation: 573`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 172`, Imports & Includes `import: 89`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 24`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.387
  * `Betweenness (structural):` 0.000673 | `Closeness (structural):` 0.116346
  * `Imports (Out-Degree: 30):` ...engine, ...engine.reflection, ...exc, ...schema, ...select, ...sql, ...sql.compiler, ...sql.visitors...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/doc/changelog/changelog_08.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.155)
- **Top Global Matches:** file_cluster_13: 7.155, file_cluster_2: 8.856, file_cluster_10: 9.453
- **Magnitude:** 3013.33 | **LOC:** 3971 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **21**; blast radius 0.248; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Connectivity (formerly Api Exposure) (99.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Api Near Db Sink:* 2 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3162`, Calls & Signatures With Arguments `args: 380`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 297`
* *Architecture:* File & Network I/O `io: 2366`, Public / Exported Surface `api: 831`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.248
  * `Betweenness (structural):` 0.000195 | `Closeness (structural):` 0.002956
  * `Imports (Out-Degree: 18):` _sphinx_javascript_frameworks_compat.js, changelog.css, clipboard.min.js, copybutton.css, copybutton.js, default.css, docs.css, doctools.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/test/dialect/postgresql/test_types.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.906)
- **Top Global Matches:** file_cluster_12: 7.906, file_cluster_15: 8.439, file_cluster_16: 8.828
- **Magnitude:** 2991.4 | **LOC:** 6920 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **24**; blast radius 0.225; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (65.1%), Guard Balance (formerly Safety Score) (56.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (17.3%)
- **Documentation Coverage:** 92.8849% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_type_combinations` **(Many-Argument Workhorses)** (Impact: 35.6)
  * `test_schema_inheritance` **(Many-Argument Workhorses)** (Impact: 33.7)
  * `test_imv_returning_datatypes` **(Many-Argument Workhorses)** (Impact: 25.5)
  * `test_compare_to_string_round_trip` **(Many-Argument Workhorses)** (Impact: 22.1)
  * `test_default_native_inet_types` **(Many-Argument Workhorses)** (Impact: 20.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 137 instances
* *Api Near Db Sink:* 60 instances
* *State Mutation (weighted view):* 1141
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 135`, Structural Keywords (return/def/void/export) `structural_boundaries: 1052`, Calls & Signatures With Arguments `args: 605`, Function Declarations `func_start: 416`, Class / Struct Declarations `class_start: 99`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 44`, State Mutation `state_mutation: 867`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 24`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 427`, Imports & Includes `import: 110`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 106`, Documentation Blocks `doc: 48`, Test Assertions `test: 298`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.225
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 52):` ...engine.test_ddlevents, asyncpg, datetime, decimal, enum, functools, ipaddress, json...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sqlalchemy-2.0.49/doc/changelog/changelog_04.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.629)
- **Top Global Matches:** file_cluster_13: 6.629, file_cluster_2: 8.232, file_cluster_17: 8.87
- **Magnitude:** 2954.71 | **LOC:** 3869 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **21**; blast radius 0.248; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.7%), Debt Markers (formerly Tech Debt) (20.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Api Near Db Sink:* 16 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3087`, Calls & Signatures With Arguments `args: 325`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`, FIXME / HACK Markers `fragile_debt: 28`
* *Architecture:* File & Network I/O `io: 1818`, Public / Exported Surface `api: 1068`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.248
  * `Betweenness (structural):` 0.000273 | `Closeness (structural):` 0.003666
  * `Imports (Out-Degree: 18):` _sphinx_javascript_frameworks_compat.js, changelog.css, clipboard.min.js, copybutton.css, copybutton.js, default.css, docs.css, doctools.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/lib/sqlalchemy/sql/selectable.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.966)
- **Top Global Matches:** file_cluster_5: 7.966, file_cluster_12: 10.657, file_cluster_7: 11.089
- **Magnitude:** 2762.1 | **LOC:** 7266 | **CtrlFlow:** 10.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **295** in-repo importer(s); it depends on **24**; blast radius 12.301; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.5%), Connectivity (formerly Api Exposure) (60.2%), Debt Markers (formerly Tech Debt) (50.2%)
- **Documentation Coverage:** 74.6589% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_generate_columns_plus_names` **(Many-Argument Workhorses)** (Impact: 74.3)
  * `_joincond_scan_left_right` **(Many-Argument Workhorses)** (Impact: 49.9)
  * `_normalize_froms` **(Many-Argument Workhorses)** (Impact: 38.5)
  * `_get_display_froms` **(Many-Argument Workhorses)** (Impact: 35.4)
  * `_anonymous_fromclause` **(Stateful Encapsulated Methods)** (Impact: 28.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 253 instances
* *State Mutation (weighted view):* 936
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 321`, Structural Keywords (return/def/void/export) `structural_boundaries: 909`, Calls & Signatures With Arguments `args: 321`, Function Declarations `func_start: 315`, Class / Struct Declarations `class_start: 48`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 281`, State Mutation `state_mutation: 430`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 22`
* *Architecture:* Public / Exported Surface `api: 222`, Imports & Includes `import: 128`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 148`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.301
  * `Betweenness (structural):` 0.007252 | `Closeness (structural):` 0.401913
  * `Imports (Out-Degree: 25):` ..exc, ..util, ..util.typing, ._typing, .annotation, .base, .cache_key, .coercions...
  * `Imported By (In-Degree: 295):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/lib/sqlalchemy/dialects/oracle/base.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.333)
- **Top Global Matches:** file_cluster_4: 7.333, file_cluster_12: 7.537, file_cluster_16: 7.621
- **Magnitude:** 2753.44 | **LOC:** 3807 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **17**; blast radius 0.356; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.7%), Connectivity (formerly Api Exposure) (80.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 89.313% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_multi_columns` **(Many-Argument Workhorses)** (Impact: 99.8)
  * `get_multi_foreign_keys` **(Many-Argument Workhorses)** (Impact: 87.6)
  * `translate_select_structure` **(Many-Argument Workhorses)** (Impact: 85.3)
  * `get_multi_table_options` **(Many-Argument Workhorses)** (Impact: 54.3)
  * `get_multi_indexes` **(Many-Argument Workhorses)** (Impact: 48.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 358 instances
* *State Mutation (weighted view):* 1226
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 312`, Structural Keywords (return/def/void/export) `structural_boundaries: 444`, Calls & Signatures With Arguments `args: 142`, Function Declarations `func_start: 142`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 510`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 114`, Imports & Includes `import: 59`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 30`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.356
  * `Betweenness (structural):` 0.001497 | `Closeness (structural):` 0.121341
  * `Imports (Out-Degree: 24):` ...Computed, ...engine, ...engine.reflection, ...exc, ...schema, ...sql, ...sql.visitors, ...types...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/test/orm/declarative/test_typed_mapping.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.318)
- **Top Global Matches:** file_cluster_5: 8.318, file_cluster_12: 8.46, file_cluster_4: 9.268
- **Magnitude:** 2718.84 | **LOC:** 4762 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **28**; blast radius 0.236; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (75.6%), Guard Balance (formerly Safety Score) (63.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (28.5%)
- **Documentation Coverage:** 88.1944% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_optional_styles_nested_brackets` **(Many-Argument Workhorses)** (Impact: 78.6)
  * `test_pep695_behavior` **(Many-Argument Workhorses)** (Impact: 59.6)
    * *Intent:* """Issue #11955; later issue #12829"""
  * `test_pep695_literal_defaults_to_enum` **(Many-Argument Workhorses)** (Impact: 58.7)
  * `test_combine_args_from_pep593` **(Many-Argument Workhorses)** (Impact: 50.7)
  * `test_pep586_literal` **(Many-Argument Workhorses)** (Impact: 46.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 230 instances
* *State Mutation (weighted view):* 961
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 369`, Structural Keywords (return/def/void/export) `structural_boundaries: 788`, Calls & Signatures With Arguments `args: 176`, Function Declarations `func_start: 142`, Class / Struct Declarations `class_start: 228`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 93`, State Mutation `state_mutation: 501`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 312`, Imports & Includes `import: 94`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Documentation Blocks `doc: 42`, Test Assertions `test: 122`, Resource Cleanup (close/free/dispose) `cleanup: 50`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.236
  * `Betweenness (structural):` 3.6e-05 | `Closeness (structural):` 0.00104
  * `Imports (Out-Degree: 38):` collections.abc, dataclasses, datetime, decimal, enum, inspect, re, sqlalchemy...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `sqlalchemy-2.0.49/lib/sqlalchemy/orm/mapper.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.714)
- **Top Global Matches:** file_cluster_5: 9.714, file_cluster_4: 10.589, file_cluster_12: 10.902
- **Magnitude:** 2672.88 | **LOC:** 4445 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **63** in-repo importer(s); it depends on **39**; blast radius 3.145; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.3%), Complexity Load (formerly Cognitive Load) (52.5%)
- **Documentation Coverage:** 71.0744% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 174.3)
  * `_configure_property` **(Many-Argument Workhorses)** (Impact: 112.0)
  * `_configure_polymorphic_setter` **(Stateful Encapsulated Methods)** (Impact: 63.5)
    * *Intent:* """Configure an attribute on the mapper representing the 'polymorphic_on' column, if applicable, and...
  * `_configure_inheritance` **(Stateful Encapsulated Methods)** (Impact: 56.2)
    * *Intent:* """Configure settings related to inheriting and/or inherited mappers being present."""
  * `_configure_pks` **(Stateful Encapsulated Methods)** (Impact: 54.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 306 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 1004
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 439`, Structural Keywords (return/def/void/export) `structural_boundaries: 554`, Calls & Signatures With Arguments `args: 143`, Function Declarations `func_start: 142`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 152`, State Mutation `state_mutation: 392`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 90`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 96`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 91`, Documentation Blocks `doc: 70`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.145
  * `Betweenness (structural):` 0.001721 | `Closeness (structural):` 0.259268
  * `Imports (Out-Degree: 42):` ..engine, ..event, ..exc, ..inspection, ..log, ..schema, ..sql, ..sql._typing...
  * `Imported By (In-Degree: 63):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `sqlalchemy-2.0.49/test/ext/mypy/plugin_files/mapped_attr_assign.py` (PYTHON) | Magnitude: 24.64 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 24), Imports & Includes (import: 11), Space Indentation (indent_spaces: 11), Variable Declarations (core_var_decl: 10)
- `sqlalchemy-2.0.49/examples/asyncio/async_orm_writeonly.py` (PYTHON) | Magnitude: 129.02 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 48), Space Indentation (indent_spaces: 46), Async & Concurrency (concurrency: 20), Imports & Includes (import: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `sqlalchemy-2.0.49/test/ext/test_baked.py` (PYTHON) | Magnitude: 763.32 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 790), State Mutation (state_mutation: 246), Variable Declarations (core_var_decl: 214), Structural Keywords (return/def/void/export) (structural_boundaries: 195)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `sqlalchemy-2.0.49/test/ext/mypy/test_mypy_plugin_py3k.py` (PYTHON) | Magnitude: 60.2 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 17)
- `sqlalchemy-2.0.49/lib/sqlalchemy/testing/engines.py` (PYTHON) | Magnitude: 398.2 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 273), Structural Keywords (return/def/void/export) (structural_boundaries: 131), State Mutation (state_mutation: 58), Branches & Conditionals (branch: 51)
- `sqlalchemy-2.0.49/test/orm/declarative/test_abs_import_only.py` (PYTHON) | Magnitude: 30.72 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8)
- `sqlalchemy-2.0.49/examples/dogpile_caching/caching_query.py` (PYTHON) | Magnitude: 116.9 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 97), Structural Keywords (return/def/void/export) (structural_boundaries: 32), State Mutation (state_mutation: 29), Variable Declarations (core_var_decl: 29)
- `sqlalchemy-2.0.49/lib/sqlalchemy/dialects/oracle/vector.py` (PYTHON) | Magnitude: 143.2 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 124), Structural Keywords (return/def/void/export) (structural_boundaries: 49), State Mutation (state_mutation: 27), Variable Declarations (core_var_decl: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `sqlalchemy-2.0.49/test/ext/test_hybrid.py` (PYTHON) | Magnitude: 1002.9 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1298), Structural Keywords (return/def/void/export) (structural_boundaries: 394), Variable Declarations (core_var_decl: 341), State Mutation (state_mutation: 333)
- `sqlalchemy-2.0.49/test/aaa_profiling/test_memusage.py` (PYTHON) | Magnitude: 1107.44 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1456), Structural Keywords (return/def/void/export) (structural_boundaries: 431), Variable Declarations (core_var_decl: 333), State Mutation (state_mutation: 304)
- `sqlalchemy-2.0.49/test/orm/inheritance/test_selects.py` (PYTHON) | Magnitude: 42.62 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 26)
- `sqlalchemy-2.0.49/test/orm/test_selectable.py` (PYTHON) | Magnitude: 31.76 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Imports & Includes (import: 15), Variable Declarations (core_var_decl: 13)
- `sqlalchemy-2.0.49/test/orm/declarative/test_mixin.py` (PYTHON) | Magnitude: 1557.2 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1828), Structural Keywords (return/def/void/export) (structural_boundaries: 776), Variable Declarations (core_var_decl: 527), snake_case Names (design_snake_case: 521)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `sqlalchemy-2.0.49/test/ext/mypy/plugin_files/relationship_err1.py` (PYTHON) | Magnitude: 21.34 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 8), Variable Declarations (core_var_decl: 8), State Mutation (state_mutation: 6)
- `sqlalchemy-2.0.49/lib/sqlalchemy/dialects/postgresql/json.py` (PYTHON) | Magnitude: 108.16 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 101), Space Indentation (indent_spaces: 90), Imports & Includes (import: 28), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 25)
- `sqlalchemy-2.0.49/test/ext/mypy/plugin_files/issue_7321_part2.py` (PYTHON) | Magnitude: 6.84 | Delta: **0.206** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17), Space Indentation (indent_spaces: 10), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 5), Generics & Type Parameters (generics: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `sqlalchemy-2.0.49/test/dialect/mssql/test_deprecations.py` (PYTHON) | Magnitude: 79.64 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 174), Structural Keywords (return/def/void/export) (structural_boundaries: 71), Variable Declarations (core_var_decl: 38), snake_case Names (design_snake_case: 38)
- `sqlalchemy-2.0.49/lib/sqlalchemy/testing/suite/test_insert.py` (PYTHON) | Magnitude: 262.14 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 483), State Mutation (state_mutation: 81), Structural Keywords (return/def/void/export) (structural_boundaries: 79), Variable Declarations (core_var_decl: 78)
- `sqlalchemy-2.0.49/examples/custom_attributes/custom_management.py` (PYTHON) | Magnitude: 63.52 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 57), Imports & Includes (import: 15), State Mutation (state_mutation: 14)
- `sqlalchemy-2.0.49/test/base/test_warnings.py` (PYTHON) | Magnitude: 40.68 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 29), State Mutation (state_mutation: 11), Variable Declarations (core_var_decl: 11)
- `sqlalchemy-2.0.49/examples/dogpile_caching/model.py` (PYTHON) | Magnitude: 64.8 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 39), State Mutation (state_mutation: 31), Variable Declarations (core_var_decl: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `sqlalchemy-2.0.49/lib/sqlalchemy/__init__.py` (PYTHON) | Magnitude: 9.04 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 760), Imports & Includes (import: 254), Space Indentation (indent_spaces: 7), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `sqlalchemy-2.0.49/lib/sqlalchemy/engine/__init__.py` (PYTHON) | Magnitude: 15.9 | Delta: **0.188** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 135), Imports & Includes (import: 45), Documentation Blocks (doc: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `sqlalchemy-2.0.49/test/typing/plain_files/orm/write_only.py` (PYTHON) | Magnitude: 28.76 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 25), Space Indentation (indent_spaces: 24), Imports & Includes (import: 10), State Mutation (state_mutation: 6)
- `sqlalchemy-2.0.49/examples/dogpile_caching/relationship_caching.py` (PYTHON) | Magnitude: 15.44 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Space Indentation (indent_spaces: 11), Imports & Includes (import: 7), Print / Console Output (debug_prints: 2)
- `sqlalchemy-2.0.49/test/typing/plain_files/dialects/sqlite/sqlite_stuff.py` (PYTHON) | Magnitude: 21.36 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Imports & Includes (import: 6), Space Indentation (indent_spaces: 5), State Mutation (state_mutation: 4)
- `sqlalchemy-2.0.49/examples/asyncio/basic.py` (PYTHON) | Magnitude: 80.68 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 23), Space Indentation (indent_spaces: 17), Async & Concurrency (concurrency: 12), Imports & Includes (import: 7)
- `sqlalchemy-2.0.49/test/typing/plain_files/dialects/mysql/mysql_stuff.py` (PYTHON) | Magnitude: 19.28 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 5), Space Indentation (indent_spaces: 5), Variable Declarations (core_var_decl: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `sqlalchemy-2.0.49/lib/sqlalchemy/connectors/pyodbc.py` (PYTHON) | Magnitude: 257.78 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 158), Structural Keywords (return/def/void/export) (structural_boundaries: 67), State Mutation (state_mutation: 51), Branches & Conditionals (branch: 32)
- `sqlalchemy-2.0.49/lib/sqlalchemy/orm/decl_base.py` (PYTHON) | Magnitude: 1554.54 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1505), Structural Keywords (return/def/void/export) (structural_boundaries: 313), Branches & Conditionals (branch: 291), State Mutation (state_mutation: 263)
- `sqlalchemy-2.0.49/lib/sqlalchemy/testing/plugin/pytestplugin.py` (PYTHON) | Magnitude: 969.0 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 535), Structural Keywords (return/def/void/export) (structural_boundaries: 165), State Mutation (state_mutation: 137), Branches & Conditionals (branch: 123)
- `sqlalchemy-2.0.49/lib/sqlalchemy/orm/context.py` (PYTHON) | Magnitude: 2641.38 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2312), State Mutation (state_mutation: 500), Structural Keywords (return/def/void/export) (structural_boundaries: 438), Branches & Conditionals (branch: 382)
- `sqlalchemy-2.0.49/lib/sqlalchemy/sql/compiler.py` (PYTHON) | Magnitude: 7367.1 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5589), State Mutation (state_mutation: 1161), Structural Keywords (return/def/void/export) (structural_boundaries: 1144), Variable Declarations (core_var_decl: 1085)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `sqlalchemy-2.0.49/tools/sync_test_files.py` (PYTHON) | Magnitude: 0.03 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13)
- `sqlalchemy-2.0.49/test/orm/declarative/test_typed_mapping.py` (PYTHON) | Magnitude: 2718.84 | Delta: **0.142** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3570), Structural Keywords (return/def/void/export) (structural_boundaries: 788), Variable Declarations (core_var_decl: 587), snake_case Names (design_snake_case: 512)
- `sqlalchemy-2.0.49/lib/sqlalchemy/util/preloaded.py` (PYTHON) | Magnitude: 69.66 | Delta: **0.165** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 112), Space Indentation (indent_spaces: 81), State Mutation (state_mutation: 42), Imports & Includes (import: 39)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `sqlalchemy-2.0.49/lib/sqlalchemy/util/_has_cy.py` (PYTHON) | Magnitude: 23.0 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 7), Imports & Includes (import: 7)
- `sqlalchemy-2.0.49/lib/sqlalchemy/engine/characteristics.py` (PYTHON) | Magnitude: 58.08 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Public / Exported Surface (api: 16), Calls & Signatures With Arguments (args: 14)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `sqlalchemy-2.0.49/lib/sqlalchemy/util/preloaded.py` -> **Severity: 1.884** (Bridge: 0.0188 * Flux: 100.0%)
- `sqlalchemy-2.0.49/lib/sqlalchemy/sql/sqltypes.py` -> **Severity: 1.552** (Bridge: 0.0155 * Flux: 99.9998%)
- `sqlalchemy-2.0.49/lib/sqlalchemy/orm/descriptor_props.py` -> **Severity: 0.954** (Bridge: 0.0095 * Flux: 100.0%)
- `sqlalchemy-2.0.49/lib/sqlalchemy/orm/session.py` -> **Severity: 0.87** (Bridge: 0.0087 * Flux: 99.9989%)
- `sqlalchemy-2.0.49/lib/sqlalchemy/sql/schema.py` -> **Severity: 0.843** (Bridge: 0.0084 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `sqlalchemy-2.0.49/lib/sqlalchemy/sql/schema.py` -> **Severity: 31.923** (Embedded: 0.4286 * Error Risk: 74.4815%)
- `sqlalchemy-2.0.49/lib/sqlalchemy/sql/elements.py` -> **Severity: 31.196** (Embedded: 0.39 * Error Risk: 80.0%)
- `sqlalchemy-2.0.49/lib/sqlalchemy/util/langhelpers.py` -> **Severity: 29.797** (Embedded: 0.3571 * Error Risk: 83.4405%)
- `sqlalchemy-2.0.49/lib/sqlalchemy/sql/selectable.py` -> **Severity: 29.136** (Embedded: 0.4019 * Error Risk: 72.4932%)
- `sqlalchemy-2.0.49/lib/sqlalchemy/util/typing.py` -> **Severity: 28.127** (Embedded: 0.3516 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `sqlalchemy-2.0.49/lib/sqlalchemy/util/_collections.py` -> **Severity: 4961.512** (Blast Radius: 56.703 * Doc Risk: 87.5%)
- `sqlalchemy-2.0.49/lib/sqlalchemy/util/typing.py` -> **Severity: 3761.377** (Blast Radius: 40.4 * Doc Risk: 93.1034%)
- `sqlalchemy-2.0.49/lib/sqlalchemy/util/compat.py` -> **Severity: 3621.38** (Blast Radius: 51.734 * Doc Risk: 70.0%)
- `sqlalchemy-2.0.49/lib/sqlalchemy/exc.py` -> **Severity: 2927.0** (Blast Radius: 29.27 * Doc Risk: 100.0%)
- `sqlalchemy-2.0.49/lib/sqlalchemy/util/langhelpers.py` -> **Severity: 1739.226** (Blast Radius: 23.452 * Doc Risk: 74.1611%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 1548 literal sites + 28 sites through wrappers = 1576

- `_immutable_fn` (function, panics_and_aborts, primitive): 10 call sites in 1 files -- `sqlalchemy-2.0.49/lib/sqlalchemy/cyextension/immutabledict.pyx`
- `_no_negative_indexes` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `sqlalchemy-2.0.49/lib/sqlalchemy/orm/util.py`
- `set_default_schema_on_connection` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `sqlalchemy-2.0.49/lib/sqlalchemy/testing/provision.py`
- `warn` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `sqlalchemy-2.0.49/lib/sqlalchemy/orm/descriptor_props.py`
- `boom` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `sqlalchemy-2.0.49/test/dialect/postgresql/test_dialect.py`
- `_readonly_fn` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `sqlalchemy-2.0.49/lib/sqlalchemy/cyextension/immutabledict.pyx`
- `_unexpected_kw` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `sqlalchemy-2.0.49/lib/sqlalchemy/sql/_typing.py`
- `_unsupported_impl` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `sqlalchemy-2.0.49/lib/sqlalchemy/sql/default_comparator.py`
- `as_` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `sqlalchemy-2.0.49/lib/sqlalchemy/sql/operators.py`
- `async_meth_raise` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `sqlalchemy-2.0.49/test/base/test_concurrency_py3k.py`
- `drop_db` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `sqlalchemy-2.0.49/lib/sqlalchemy/testing/provision.py`
- `from_` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `sqlalchemy-2.0.49/lib/sqlalchemy/sql/operators.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 114479 call pairs -- scoped 60.7%, unique 0.0%, ambiguous 25.1%, external 14.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 114036 | 60.9% | 0.0% | 25.2% | 13.9% |
| javascript | 443 | 16.0% | 0.0% | 0.9% | 83.1% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 573 source files by call graph, 0 headers by include count, 298 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `sqlalchemy-2.0.49/lib/sqlalchemy/sql/schema.py` | 302 (+60 possible) | 2189 | 365 |
| `sqlalchemy-2.0.49/lib/sqlalchemy/testing/assertions.py` | 220 (+4 possible) | 9558 | 4694 |
| `sqlalchemy-2.0.49/lib/sqlalchemy/sql/sqltypes.py` | 209 (+24 possible) | 1022 | 89 |
| `sqlalchemy-2.0.49/lib/sqlalchemy/orm/_orm_constructors.py` | 187 (+24 possible) | 1989 | 195 |
| `sqlalchemy-2.0.49/lib/sqlalchemy/orm/session.py` | 148 (+22 possible) | 511 | 1018 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| typing_extensions | 7 | 7 | 0 |
| greenlet | 4 | 4 | 0 |
| dogpile | 3 | 5 | 0 |
| nox | 2 | 2 | 0 |
| patch | 2 | 2 | 0 |
| pytest | 2 | 2 | 0 |
| Cython | 1 | 2 | 0 |
| black | 1 | 4 | 0 |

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
