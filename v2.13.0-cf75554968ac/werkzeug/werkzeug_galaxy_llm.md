# ARCHITECTURAL_BRIEF: werkzeug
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
- **Scope:** 198 analyzed artifact(s), 22367 LOC.
- **Load-bearing artifact:** `werkzeug-3.1.8/src/werkzeug/wrappers/__init__.py` -- 33 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `werkzeug-3.1.8/src/werkzeug/serving.py` -- pulls in 33 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `werkzeug-3.1.8/src/werkzeug/test.py` at magnitude 1129.14 (structural weight, not risk).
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
| Total Artifacts | 266 |
| Analyzed Artifacts (Scanned) | 198 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 68 |
| Total LOC | 22367 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 74.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.404 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0523 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 21.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.6567 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 12 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 134 | 20978 | 67.7% |
| HTML | 41 | 757 | 20.7% |
| PLAINTEXT | 7 | 0 | 3.5% |
| CSS | 7 | 597 | 3.5% |
| XML | 4 | 0 | 2.0% |
| MARKDOWN | 3 | 0 | 1.5% |
| MAKEFILE | 1 | 9 | 0.5% |
| BATCH | 1 | 26 | 0.5% |

## 4.1 SOURCE ENCODINGS
All 198 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 35%, Large Core Modules (3) 18%, Parameter Forwarders Files 15%, Large Core Modules (2) 13%, Declarative / Non-Code 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 188 | 94.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 10 | 5.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 68*

**Composition by Extension & Reason:**
- `.rst`: 40x Excluded (Unsupported Extension: '.rst')
- `.png`: 17x Excluded (Explicitly Denied Extension: '.png')
- `.http`: 6x Excluded (Unsupported Extension: '.http')
- `no_extension`: 1x Unsupported Format (.undeterminable)
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 88.5 | 20.4 | 7.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 87.4 | 36.0 | 45.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 12.2 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 99.3 | 21.5 | 8.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 22.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 7.3 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 47.2 | 50.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 340 | 66 | 6 | `werkzeug-3.1.8/tests/test_datastructures.py` |
| cleanup | 329 | 44 | 3 | `werkzeug-3.1.8/tests/test_datastructures.py` |
| guards | 2718 | 93 | 27 | `werkzeug-3.1.8/tests/test_datastructures.py` |
| danger | 594 | 80 | 9 | `werkzeug-3.1.8/src/werkzeug/datastructures/structures.py` |
| concurrency | 143 | 28 | 1 | `werkzeug-3.1.8/tests/test_local.py` |
| connectivity | 2272 | 150 | 28 | `werkzeug-3.1.8/tests/test_datastructures.py` |
| io | 374 | 68 | 7 | `werkzeug-3.1.8/tests/test_wsgi.py` |
| crypto | 15 | 5 | 0 | `werkzeug-3.1.8/src/werkzeug/serving.py` |
| ipc | 9 | 3 | 0 | `werkzeug-3.1.8/tests/conftest.py` |
| time | 66 | 20 | 0 | `werkzeug-3.1.8/tests/test_http.py` |
| serialization | 17 | 11 | 0 | `werkzeug-3.1.8/tests/test_datastructures.py` |
| regex | 69 | 15 | 0 | `werkzeug-3.1.8/src/werkzeug/http.py` |
| events | 54 | 7 | 0 | `werkzeug-3.1.8/tests/test_routing.py` |
| tests | 930 | 27 | 4 | `werkzeug-3.1.8/tests/test_routing.py` |
| docs | 722 | 106 | 10 | `werkzeug-3.1.8/src/werkzeug/test.py` |
| debt | 90 | 24 | 1 | `werkzeug-3.1.8/src/werkzeug/datastructures/structures.py` |
| mutation | 9728 | 158 | 128 | `werkzeug-3.1.8/tests/test_routing.py` |
| dead_code | 603 | 40 | 3 | `werkzeug-3.1.8/tests/test_routing.py` |
| credential | 2 | 2 | 0 | `werkzeug-3.1.8/src/werkzeug/http.py` |
| threat | 2 | 1 | 0 | `werkzeug-3.1.8/examples/cupoftee/network.py` |
| ml_ai | 4 | 2 | 0 | `werkzeug-3.1.8/src/werkzeug/local.py` |
| ui | 33 | 15 | 0 | `werkzeug-3.1.8/examples/coolmagic/utils.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `werkzeug-3.1.8/tests/test_wsgi.py` (Hits: 31)
- `werkzeug-3.1.8/src/werkzeug/serving.py` (Hits: 27)
- `werkzeug-3.1.8/tests/test_test.py` (Hits: 24)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`werkzeug-3.1.8/src/werkzeug/wrappers/__init__.py`) — 33 inbound connections
2. **exceptions.py** (`werkzeug-3.1.8/src/werkzeug/exceptions.py`) — 32 inbound connections
3. **response.py** (`werkzeug-3.1.8/src/werkzeug/wrappers/response.py`) — 29 inbound connections
4. **__init__.py** (`werkzeug-3.1.8/src/werkzeug/datastructures/__init__.py`) — 27 inbound connections
5. **http.py** (`werkzeug-3.1.8/src/werkzeug/http.py`) — 27 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **serving.py** (`werkzeug-3.1.8/src/werkzeug/serving.py`) — 33 outbound dependencies
2. **test.py** (`werkzeug-3.1.8/src/werkzeug/test.py`) — 25 outbound dependencies
3. **utils.py** (`werkzeug-3.1.8/src/werkzeug/utils.py`) — 23 outbound dependencies
4. **test_serving.py** (`werkzeug-3.1.8/tests/test_serving.py`) — 22 outbound dependencies
5. **shared_data.py** (`werkzeug-3.1.8/src/werkzeug/middleware/shared_data.py`) — 17 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Many-Argument Workhorses)** (@ `werkzeug-3.1.8/src/werkzeug/test.py`) -> Impact: **143.5** | LOC: 97
- `send_file` **(Many-Argument Workhorses)** (@ `werkzeug-3.1.8/src/werkzeug/utils.py`) -> Impact: **140.6** | LOC: 217
- `match` **(Many-Argument Workhorses)** (@ `werkzeug-3.1.8/src/werkzeug/routing/matcher.py`) -> Impact: **107.1** | LOC: 134
- `dump_cookie` **(Many-Argument Workhorses)** (@ `werkzeug-3.1.8/src/werkzeug/http.py`) -> Impact: **72.5** | LOC: 153
- `build` **(Many-Argument Workhorses)** (@ `werkzeug-3.1.8/src/werkzeug/routing/map.py`) -> Impact: **67.3** | LOC: 101
- `is_resource_modified` **(Many-Argument Workhorses)** (@ `werkzeug-3.1.8/src/werkzeug/sansio/http.py`) -> Impact: **67.1** | LOC: 77
- `match` **(Many-Argument Workhorses)** (@ `werkzeug-3.1.8/src/werkzeug/routing/map.py`) -> Impact: **66.9** | LOC: 173
- `_match` **(Many-Argument Workhorses)** (@ `werkzeug-3.1.8/src/werkzeug/routing/matcher.py`) -> Impact: **66.4** | LOC: 88
- `proxy_to` **(Many-Argument Workhorses)** (@ `werkzeug-3.1.8/src/werkzeug/middleware/http_proxy.py`) -> Impact: **64.2** | LOC: 121
- `__init__` **(Many-Argument Workhorses)** (@ `werkzeug-3.1.8/src/werkzeug/serving.py`) -> Impact: **59.1** | LOC: 102

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `werkzeug-3.1.8/src/werkzeug` | 15 | 5764.56 | 36.19% | 0.54% |
| `werkzeug-3.1.8/tests` | 17 | 4396.66 | 21.08% | 0.0% |
| `werkzeug-3.1.8/src/werkzeug/datastructures` | 11 | 2544.74 | 36.18% | 46.8% |
| `werkzeug-3.1.8/src/werkzeug/routing` | 6 | 2006.96 | 39.54% | 0.0% |
| `werkzeug-3.1.8/src/werkzeug/sansio` | 6 | 1201.64 | 36.31% | 4.81% |
| `werkzeug-3.1.8/src/werkzeug/middleware` | 7 | 930.42 | 42.3% | 0.0% |
| `werkzeug-3.1.8/src/werkzeug/wrappers` | 3 | 703.0 | 29.98% | 2.88% |
| `werkzeug-3.1.8/examples/simplewiki` | 6 | 431.38 | 28.57% | 0.0% |
| `werkzeug-3.1.8/examples/cupoftee` | 6 | 397.98 | 51.25% | 0.0% |
| `werkzeug-3.1.8/examples` | 11 | 393.6 | 30.13% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `werkzeug-3.1.8/src/werkzeug/datastructures/mixins.py` -> **100.0%** Exposure
- `werkzeug-3.1.8/src/werkzeug/datastructures/structures.py` -> **99.9999%** Exposure
- `werkzeug-3.1.8/src/werkzeug/datastructures/auth.py` -> **99.9918%** Exposure
- `werkzeug-3.1.8/src/werkzeug/datastructures/range.py` -> **99.9901%** Exposure
- `werkzeug-3.1.8/src/werkzeug/datastructures/accept.py` -> **94.9539%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `werkzeug-3.1.8/docs/conf.py` -> **100.0%** Exposure
- `werkzeug-3.1.8/src/werkzeug/_internal.py` -> **100.0%** Exposure
- `werkzeug-3.1.8/src/werkzeug/_reloader.py` -> **100.0%** Exposure
- `werkzeug-3.1.8/src/werkzeug/datastructures/accept.py` -> **100.0%** Exposure
- `werkzeug-3.1.8/src/werkzeug/datastructures/cache_control.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `werkzeug-3.1.8/tests/test_routing.py` -> **82** Orphaned Functions | **2** Duplicates
- `werkzeug-3.1.8/tests/test_wrappers.py` -> **81** Orphaned Functions | **0** Duplicates
- `werkzeug-3.1.8/tests/test_datastructures.py` -> **62** Orphaned Functions | **0** Duplicates
- `werkzeug-3.1.8/tests/test_http.py` -> **60** Orphaned Functions | **0** Duplicates
- `werkzeug-3.1.8/tests/test_local.py` -> **58** Orphaned Functions | **2** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `710` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `werkzeug-3.1.8/src/werkzeug/test.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.845)
- **Top Global Matches:** file_cluster_12: 7.845, file_cluster_5: 8.511, file_cluster_4: 8.986
- **Magnitude:** 1129.14 | **LOC:** 1465 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **25**; blast radius 15.671; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.3%), Connectivity (formerly Api Exposure) (59.7%)
- **Documentation Coverage:** 52.0325% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 143.5)
  * `stream_encode_multipart` **(Many-Argument Workhorses)** (Impact: 46.9)
  * `open` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `resolve_redirect` **(Many-Argument Workhorses)** (Impact: 27.1)
  * `run_wsgi_app` **(Many-Argument Workhorses)** (Impact: 23.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 144 instances
* *State Mutation (weighted view):* 494
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 134`, Structural Keywords (return/def/void/export) `structural_boundaries: 233`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 206`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 54`, Imports & Includes `import: 48`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 60`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.671
  * `Betweenness (structural):` 0.0133 | `Closeness (structural):` 0.225608
  * `Imports (Out-Degree: 14):` ._internal, .datastructures, .http, .sansio.multipart, .urls, .utils, .wrappers.request, .wrappers.response...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `werkzeug-3.1.8/src/werkzeug/http.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.335)
- **Top Global Matches:** file_cluster_4: 8.335, file_cluster_12: 8.69, file_cluster_5: 8.931
- **Magnitude:** 935.14 | **LOC:** 1444 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **14**; blast radius 76.061; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (79.6%), Connectivity (formerly Api Exposure) (62.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 53.8462% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dump_cookie` **(Many-Argument Workhorses)** (Impact: 72.5)
  * `parse_options_header` **(Compute Cores)** (Impact: 37.3)
    * *Intent:* """Parse a header that consists of a value with ``key=value`` parameters separated by semicolons ``;...
  * `parse_range_header` **(Defensive Guards)** (Impact: 27.1)
  * `parse_list_header` **(Compute Cores)** (Impact: 19.9)
    * *Intent:* """Parse a header value that consists of a list of comma separated items according to `RFC 9110 <htt...
  * `parse_accept_header` **(Many-Argument Workhorses)** (Impact: 19.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 157 instances
* *State Mutation (weighted view):* 485
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 141`, Structural Keywords (return/def/void/export) `structural_boundaries: 177`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 171`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 41`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 33`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 76.061
  * `Betweenness (structural):` 0.010484 | `Closeness (structural):` 0.28953
  * `Imports (Out-Degree: 7):` ._internal, .datastructures, .sansio, __future__, _typeshed.wsgi, datetime, email.utils, enum...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `werkzeug-3.1.8/src/werkzeug/serving.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.692)
- **Top Global Matches:** file_cluster_4: 7.692, file_cluster_12: 8.049, file_cluster_5: 9.597
- **Magnitude:** 813.86 | **LOC:** 1127 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **33**; blast radius 6.802; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.0%), Connectivity (formerly Api Exposure) (64.7%)
- **Documentation Coverage:** 81.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 59.1)
  * `run_wsgi` **(Defensive Guards)** (Impact: 45.5)
  * `run_simple` **(Many-Argument Workhorses)** (Impact: 45.4)
  * `make_environ` **(Compute Cores)** (Impact: 25.2)
  * `readinto` **(Stateful Encapsulated Methods)** (Impact: 19.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 116 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 380
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 101`, Structural Keywords (return/def/void/export) `structural_boundaries: 182`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 148`
* *Architecture:* File & Network I/O `io: 27`, Public / Exported Surface `api: 38`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.802
  * `Betweenness (structural):` 0.006094 | `Closeness (structural):` 0.082234
  * `Imports (Out-Degree: 7):` ._internal, ._reloader, .debug, .debug.tbtools, .exceptions, .http, .middleware.shared_data, .urls...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `werkzeug-3.1.8/src/werkzeug/datastructures/structures.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.309)
- **Top Global Matches:** file_cluster_5: 7.309, file_cluster_7: 10.884, file_cluster_12: 11.153
- **Magnitude:** 811.86 | **LOC:** 1240 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **10**; blast radius 52.402; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (87.1%), Guard Balance (formerly Safety Score) (80.0%)
- **Documentation Coverage:** 74.8899% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Defensive Guards)** (Impact: 20.6)
  * `__eq__` **(Defensive Guards)** (Impact: 16.8)
  * `iter_multi_items` **(Defensive Guards)** (Impact: 12.4)
  * `items` **(Type Conversions)** (Impact: 11.0)
  * `get` **(Defensive Guards)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 219
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 314`, Calls & Signatures With Arguments `args: 134`, Function Declarations `func_start: 134`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 70`, State Mutation `state_mutation: 81`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 30`
* *Architecture:* Public / Exported Surface `api: 101`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 48`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 52.402
  * `Betweenness (structural):` 0.005989 | `Closeness (structural):` 0.277949
  * `Imports (Out-Degree: 4):` .._internal, ..exceptions, ..http, .mixins, __future__, collections.abc, copy, typing...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `werkzeug-3.1.8/src/werkzeug/routing/rules.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.504)
- **Top Global Matches:** file_cluster_5: 8.504, file_cluster_12: 10.336, file_cluster_4: 11.057
- **Magnitude:** 786.84 | **LOC:** 928 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **12**; blast radius 7.968; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.2%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 68.8525% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_compile_builder` **(Stateful Encapsulated Methods)** (Impact: 56.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 44.1)
  * `_parse_rule` **(Many-Argument Workhorses)** (Impact: 35.8)
  * `suitable_for` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `get_rules` **(Defensive Guards)** (Impact: 15.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 125 instances
* *State Mutation (weighted view):* 409
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 159`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.968
  * `Betweenness (structural):` 0.002461 | `Closeness (structural):` 0.106231
  * `Imports (Out-Degree: 6):` ..datastructures, ..urls, .converters, .map, __future__, ast, dataclasses, re...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `werkzeug-3.1.8/src/werkzeug/routing/map.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.882)
- **Top Global Matches:** file_cluster_4: 7.882, file_cluster_6: 9.633, file_cluster_12: 13.243
- **Magnitude:** 655.62 | **LOC:** 929 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **17**; blast radius 12.177; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 70.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build` **(Many-Argument Workhorses)** (Impact: 67.3)
  * `match` **(Many-Argument Workhorses)** (Impact: 66.9)
  * `bind_to_environ` **(Many-Argument Workhorses)** (Impact: 41.2)
  * `_partial_build` **(Many-Argument Workhorses)** (Impact: 26.5)
  * `bind` **(Many-Argument Workhorses)** (Impact: 21.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 84 instances
* *State Mutation (weighted view):* 272
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 154`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 104`
* *Architecture:* Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 18`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.177
  * `Betweenness (structural):` 0.006598 | `Closeness (structural):` 0.112768
  * `Imports (Out-Degree: 11):` .._internal, ..datastructures, ..exceptions, ..urls, ..wrappers.request, ..wsgi, .converters, .exceptions...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `werkzeug-3.1.8/tests/test_datastructures.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.563)
- **Top Global Matches:** file_cluster_12: 7.563, file_cluster_15: 7.774, file_cluster_13: 8.812
- **Magnitude:** 628.62 | **LOC:** 1298 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 1.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.4%), Guard Balance (formerly Safety Score) (28.6%), Connectivity (formerly Api Exposure) (12.8%)
- **Documentation Coverage:** 97.6471% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_basic_interface` **(Defensive Guards)** (Impact: 10.4)
  * `test_pickle` **(Defensive Guards)** (Impact: 6.9)
  * `test_ordered_interface` **(Defensive Guards)** (Impact: 6.1)
  * `create_instance` **(Compute Cores)** (Impact: 4.8)
  * `test_slicing` **(Type Conversions)** (Impact: 4.7)
    * *Intent:* # there's nothing wrong with these being native strings # Headers doesn't care about the data types ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 22 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 294
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 531`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 250`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 62`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 106`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 324`, Documentation Blocks `doc: 2`, Test Assertions `test: 126`, Immutability (const/readonly/final) `immutability_locks: 23`, Resource Cleanup (close/free/dispose) `cleanup: 52`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` __future__, contextlib, copy, io, pickle, pytest, tempfile, typing...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `werkzeug-3.1.8/tests/test_test.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.103)
- **Top Global Matches:** file_cluster_15: 7.103, file_cluster_13: 7.783, file_cluster_12: 7.922
- **Magnitude:** 596.38 | **LOC:** 928 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 1.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.3%), Complexity Load (formerly Cognitive Load) (37.5%), Connectivity (formerly Api Exposure) (13.4%)
- **Documentation Coverage:** 95.6522% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_follow_redirect_body` **(Defensive Guards)** (Impact: 9.8)
  * `test_run_wsgi_apps` **(Defensive Guards)** (Impact: 9.1)
  * `app` **(Defensive Guards)** (Impact: 7.7)
  * `redirect_with_get_app` **(Compute Cores)** (Impact: 7.6)
  * `app` **(Compute Cores)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 255
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 359`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 193`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 52`
* *Architecture:* File & Network I/O `io: 24`, Public / Exported Surface `api: 96`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 175`, Documentation Blocks `doc: 4`, Test Assertions `test: 70`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` functools, io, json, pytest, sys, werkzeug.datastructures, werkzeug.formparser, werkzeug.test...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `werkzeug-3.1.8/tests/test_routing.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.885)
- **Top Global Matches:** file_cluster_15: 7.885, file_cluster_11: 7.926, file_cluster_12: 8.444
- **Magnitude:** 584.18 | **LOC:** 1557 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 1.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (33.4%), Complexity Load (formerly Cognitive Load) (21.1%), Connectivity (formerly Api Exposure) (12.5%)
- **Documentation Coverage:** 95.7895% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_build_values_dict` **(Defensive Guards)** (Impact: 6.8)
  * `test_build_values_multidict` **(Defensive Guards)** (Impact: 6.8)
  * `test_no_memory_leak_from_Rule_builder` **(Defensive Guards)** (Impact: 5.8)
    * *Intent:* """See #1520"""
  * `test_long_build` **(Defensive Guards)** (Impact: 4.8)
  * `test_basic_routing` **(Defensive Guards)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 266
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 480`, Calls & Signatures With Arguments `args: 106`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 246`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 82`
* *Architecture:* Public / Exported Surface `api: 98`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 275`, Documentation Blocks `doc: 4`, Test Assertions `test: 160`, Resource Cleanup (close/free/dispose) `cleanup: 50`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` gc, pytest, typing, uuid, werkzeug, werkzeug.datastructures, werkzeug.exceptions, werkzeug.test...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `werkzeug-3.1.8/tests/test_wrappers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.709)
- **Top Global Matches:** file_cluster_12: 6.709, file_cluster_15: 7.681, file_cluster_11: 7.865
- **Magnitude:** 559.4 | **LOC:** 1382 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 1.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (30.6%), Complexity Load (formerly Cognitive Load) (24.2%), Connectivity (formerly Api Exposure) (12.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_new_response_iterator_behavior` **(Defensive Guards)** (Impact: 4.8)
  * `test_base_response` **(Defensive Guards)** (Impact: 4.3)
  * `test_common_response_descriptors` **(Defensive Guards)** (Impact: 4.3)
  * `test_base_request` **(Defensive Guards)** (Impact: 3.2)
  * `test_type_forcing` **(Defensive Guards)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 260
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 528`, Calls & Signatures With Arguments `args: 105`, Function Declarations `func_start: 95`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 244`, Unreferenced Definitions `unreferenced_by_name: 81`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 100`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 322`, Test Assertions `test: 99`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` contextlib, datetime, io, json, os, pytest, werkzeug, werkzeug.datastructures...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `werkzeug-3.1.8/src/werkzeug/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.263)
- **Top Global Matches:** file_cluster_4: 8.263, file_cluster_12: 9.186, file_cluster_5: 10.313
- **Magnitude:** 518.0 | **LOC:** 685 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **23**; blast radius 20.993; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.9%), Connectivity (formerly Api Exposure) (64.1%)
- **Documentation Coverage:** 79.0698% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send_file` **(Many-Argument Workhorses)** (Impact: 140.6)
  * `find_modules` **(Many-Argument Workhorses)** (Impact: 15.6)
  * `__get__` **(Compute Cores)** (Impact: 15.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 13.4)
  * `send_from_directory` **(Many-Argument Workhorses)** (Impact: 10.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 75 instances
* *State Mutation (weighted view):* 234
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 84`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 18`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.993
  * `Betweenness (structural):` 0.010628 | `Closeness (structural):` 0.252681
  * `Imports (Out-Degree: 9):` ._internal, .datastructures, .exceptions, .security, .wrappers, .wrappers.request, .wrappers.response, .wsgi...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `werkzeug-3.1.8/tests/test_local.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.703)
- **Top Global Matches:** file_cluster_12: 6.703, file_cluster_7: 9.409, file_cluster_15: 9.642
- **Magnitude:** 500.08 | **LOC:** 616 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 1.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.9%), Guard Balance (formerly Safety Score) (37.0%)
- **Documentation Coverage:** 98.4848% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_basic_local` **(Callbacks & Closures)** (Impact: 5.3)
  * `test_proxy_aiter` **(Interface Declarations)** (Impact: 4.3)
  * `test_proxy_numeric` **(Defensive Guards)** (Impact: 4.0)
  * `test_proxy_attributes` **(Defensive Guards)** (Impact: 4.0)
  * `__round__` **(Parameter Forwarders)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 25 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 158
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 275`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 113`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 58`
* *Architecture:* Public / Exported Surface `api: 59`, Async & Concurrency `concurrency: 33`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 125`, Documentation Blocks `doc: 1`, Test Assertions `test: 41`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` asyncio, contextvars, copy, math, operator, pytest, threading, time...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `werkzeug-3.1.8/src/werkzeug/datastructures/headers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.21)
- **Top Global Matches:** file_cluster_5: 6.21, file_cluster_12: 9.417, file_cluster_7: 10.806
- **Magnitude:** 442.02 | **LOC:** 663 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **11**; blast radius 29.853; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.4%), Connectivity (formerly Api Exposure) (60.5%)
- **Documentation Coverage:** 74.0385% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Many-Argument Workhorses)** (Impact: 28.2)
  * `set` **(Many-Argument Workhorses)** (Impact: 19.8)
    * *Intent:* """Remove all header tuples for `key` and add a new one. The newly added key either appears at the e...
  * `getlist` **(Many-Argument Workhorses)** (Impact: 13.8)
  * `__setitem__` **(Defensive Guards)** (Impact: 10.6)
  * `extend` **(Generic / Templated Code)** (Impact: 9.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 152`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 45`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 22`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 29.853
  * `Betweenness (structural):` 0.002143 | `Closeness (structural):` 0.268291
  * `Imports (Out-Degree: 5):` .._internal, ..exceptions, ..http, .mixins, .structures, __future__, _typeshed.wsgi, collections.abc...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `werkzeug-3.1.8/src/werkzeug/wrappers/response.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.986)
- **Top Global Matches:** file_cluster_5: 6.986, file_cluster_12: 7.631, file_cluster_0: 10.004
- **Magnitude:** 439.4 | **LOC:** 839 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); it depends on **16**; blast radius 24.801; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.4%), Connectivity (formerly Api Exposure) (64.6%)
- **Documentation Coverage:** 54.4304% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_wsgi_headers` **(Many-Argument Workhorses)** (Impact: 33.5)
    * *Intent:* """This is automatically called right before the response is started and returns headers modified fo...
  * `make_conditional` **(Many-Argument Workhorses)** (Impact: 26.2)
  * `_process_range_request` **(Many-Argument Workhorses)** (Impact: 20.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 13.0)
  * `get_app_iter` **(Compute Cores)** (Impact: 11.7)
    * *Intent:* """Returns the application iterator for the given environ. Depending on the request method and the c...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 156
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 66`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 37`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 27`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 24.801
  * `Betweenness (structural):` 0.015178 | `Closeness (structural):` 0.275743
  * `Imports (Out-Degree: 12):` .._internal, ..datastructures, ..exceptions, ..http, ..sansio.response, ..test, ..urls, ..utils...
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

### `werkzeug-3.1.8/src/werkzeug/sansio/response.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.858)
- **Top Global Matches:** file_cluster_15: 6.858, file_cluster_13: 7.803, file_cluster_16: 7.858
- **Magnitude:** 436.5 | **LOC:** 764 | **CtrlFlow:** 13.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 8.821; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (65.9%), Guard Balance (formerly Safety Score) (64.7%)
- **Documentation Coverage:** 64.557% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 25.8)
  * `_set_property` **(Stateful Encapsulated Methods)** (Impact: 13.2)
  * `_clean_status` **(Stateful Encapsulated Methods)** (Impact: 10.1)
  * `www_authenticate` **(Type Conversions)** (Impact: 9.7)
  * `retry_after` **(Defensive Guards)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 172
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 78`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.821
  * `Betweenness (structural):` 0.002007 | `Closeness (structural):` 0.225608
  * `Imports (Out-Degree: 9):` ..datastructures, ..datastructures.cache_control, ..http, ..utils, __future__, datetime, http, typing
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `werkzeug-3.1.8/src/werkzeug/_reloader.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.094)
- **Top Global Matches:** file_cluster_5: 8.094, file_cluster_12: 8.49, file_cluster_4: 9.736
- **Magnitude:** 392.84 | **LOC:** 466 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **15**; blast radius 2.636; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (92.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.6%)
- **Documentation Coverage:** 65.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_find_stat_paths` **(Stateful Encapsulated Methods)** (Impact: 19.8)
  * `_get_args_for_reloading` **(I/O & Config Routines)** (Impact: 18.9)
    * *Intent:* """Determine how the script was executed, and return the args needed to execute it again in a new pr...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 14.2)
  * `_find_common_roots` **(Stateful Encapsulated Methods)** (Impact: 11.1)
  * `__init__` **(Generic / Templated Code)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 62 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 192
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 68`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.636
  * `Betweenness (structural):` 0.000151 | `Closeness (structural):` 0.052063
  * `Imports (Out-Degree: 2):` ._internal, __future__, fnmatch, itertools, os, pathlib, signal, subprocess...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `werkzeug-3.1.8/src/werkzeug/wsgi.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.571)
- **Top Global Matches:** file_cluster_5: 6.571, file_cluster_12: 6.703, file_cluster_7: 8.922
- **Magnitude:** 344.26 | **LOC:** 610 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **8**; blast radius 21.791; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.5%), Connectivity (formerly Api Exposure) (55.9%)
- **Documentation Coverage:** 71.9298% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_input_stream` **(Many-Argument Workhorses)** (Impact: 19.3)
  * `readinto` **(Defensive Guards)** (Impact: 16.2)
  * `get_current_url` **(Many-Argument Workhorses)** (Impact: 11.6)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 10.9)
  * `_next` **(Stateful Encapsulated Methods)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 153
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 59`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 24`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 16`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.791
  * `Betweenness (structural):` 0.004846 | `Closeness (structural):` 0.255468
  * `Imports (Out-Degree: 3):` .exceptions, .sansio, .sansio.utils, __future__, _typeshed.wsgi, functools, io, typing
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `werkzeug-3.1.8/src/werkzeug/local.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.947)
- **Top Global Matches:** file_cluster_5: 6.947, file_cluster_12: 7.709, file_cluster_0: 9.576
- **Magnitude:** 341.6 | **LOC:** 654 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **9**; blast radius 7.248; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 75.4098% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 27.3)
  * `__get__` **(Defensive Guards)** (Impact: 13.3)
  * `__init__` **(Generic / Templated Code)** (Impact: 11.4)
  * `__init__` **(Type Conversions)** (Impact: 7.5)
  * `__delattr__` **(Type Conversions)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 179
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 131`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 18`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.248
  * `Betweenness (structural):` 0.001818 | `Closeness (structural):` 0.159375
  * `Imports (Out-Degree: 2):` .wsgi, __future__, _typeshed.wsgi, contextvars, copy, functools, math, operator...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `werkzeug-3.1.8/src/werkzeug/exceptions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.404)
- **Top Global Matches:** file_cluster_0: 6.404, file_cluster_15: 7.494, file_cluster_12: 7.862
- **Magnitude:** 334.66 | **LOC:** 906 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **32** in-repo importer(s); it depends on **11**; blast radius 46.241; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (92.9%), Guard Balance (formerly Safety Score) (66.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_headers` **(Generic / Templated Code)** (Impact: 8.9)
  * `__call__` **(Defensive Guards)** (Impact: 7.3)
  * `get_response` **(Many-Argument Workhorses)** (Impact: 7.2)
  * `__init__` **(Compute Cores)** (Impact: 7.1)
  * `get_description` **(Generic / Templated Code)** (Impact: 6.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 38`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 99`
* *Architecture:* Public / Exported Surface `api: 52`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 48`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 46.241
  * `Betweenness (structural):` 0.013772 | `Closeness (structural):` 0.307466
  * `Imports (Out-Degree: 7):` ._internal, .datastructures, .http, .sansio.response, .wrappers.request, .wrappers.response, __future__, _typeshed.wsgi...
  * `Imported By (In-Degree: 32):` (Excluded from Brief to save tokens)

### `werkzeug-3.1.8/src/werkzeug/sansio/multipart.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.348)
- **Top Global Matches:** file_cluster_8: 8.348, file_cluster_6: 9.736, file_cluster_4: 17.832
- **Magnitude:** 334.34 | **LOC:** 332 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 3.567; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `next_event` **(Stateful Encapsulated Methods)** (Impact: 36.7)
  * `send_event` **(Defensive Guards)** (Impact: 29.3)
  * `_parse_data` **(Stateful Encapsulated Methods)** (Impact: 19.6)
  * `_last_partial_boundary_index` **(Stateful Encapsulated Methods)** (Impact: 9.8)
    * *Intent:* # Find the last index following which a partial boundary # could be present in the data. This will b...
  * `receive_data` **(Compute Cores)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 58 instances
* *State Mutation (weighted view):* 200
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 84`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.567
  * `Betweenness (structural):` 0.000226 | `Closeness (structural):` 0.167439
  * `Imports (Out-Degree: 4):` ..datastructures, ..exceptions, ..http, __future__, dataclasses, enum, re, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `werkzeug-3.1.8/tests/test_http.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.938)
- **Top Global Matches:** file_cluster_13: 7.938, file_cluster_15: 7.998, file_cluster_11: 8.788
- **Magnitude:** 327.06 | **LOC:** 821 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 1.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (23.0%), Complexity Load (formerly Cognitive Load) (15.0%), Connectivity (formerly Api Exposure) (12.4%)
- **Documentation Coverage:** 98.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_cache_control_header` **(Defensive Guards)** (Impact: 9.8)
  * `test_accept_invalid_float` **(Annotated & Test Methods)** (Impact: 4.7)
  * `test_authorization_header` **(Defensive Guards)** (Impact: 4.2)
  * `test_if_range_parsing` **(Defensive Guards)** (Impact: 4.2)
  * `test_range_parsing` **(Defensive Guards)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 121
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 339`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 111`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 60`
* *Architecture:* Public / Exported Surface `api: 63`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 234`, Documentation Blocks `doc: 1`, Test Assertions `test: 78`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` base64, datetime, pytest, urllib.parse, werkzeug, werkzeug._internal, werkzeug.datastructures, werkzeug.test
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `werkzeug-3.1.8/src/werkzeug/routing/matcher.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.123)
- **Top Global Matches:** file_cluster_8: 8.123, file_cluster_6: 17.727, file_cluster_3: 20.578
- **Magnitude:** 306.54 | **LOC:** 203 | **CtrlFlow:** 33.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 3.107; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.5%), Complexity Load (formerly Cognitive Load) (73.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `match` **(Many-Argument Workhorses)** (Impact: 107.1)
  * `_match` **(Many-Argument Workhorses)** (Impact: 66.4)
  * `add` **(Compute Cores)** (Impact: 12.9)
  * `update` **(Stateful Encapsulated Methods)** (Impact: 4.9)
    * *Intent:* # For every state the dynamic transitions should be sorted by # the weight of the transition state =...
  * `_update_state` **(Encapsulated Accessors)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 37`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.107
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.073299
  * `Imports (Out-Degree: 3):` .converters, .exceptions, .rules, __future__, dataclasses, re, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `werkzeug-3.1.8/src/werkzeug/formparser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.626)
- **Top Global Matches:** file_cluster_12: 6.626, file_cluster_5: 7.901, file_cluster_15: 9.191
- **Magnitude:** 275.46 | **LOC:** 431 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 9.057; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.1%), Complexity Load (formerly Cognitive Load) (51.6%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 30.1)
  * `parse` **(Many-Argument Workhorses)** (Impact: 16.6)
  * `_parse_urlencoded` **(Stateful Encapsulated Methods)** (Impact: 10.8)
  * `default_stream_factory` **(Type Conversions)** (Impact: 9.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 9.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 55`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 12`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.057
  * `Betweenness (structural):` 0.000941 | `Closeness (structural):` 0.192486
  * `Imports (Out-Degree: 8):` ._internal, .datastructures, .exceptions, .http, .sansio.multipart, .wsgi, __future__, _typeshed.wsgi...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `werkzeug-3.1.8/src/werkzeug/datastructures/accept.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.321)
- **Top Global Matches:** file_cluster_5: 6.321, file_cluster_12: 8.59, file_cluster_0: 10.182
- **Magnitude:** 271.28 | **LOC:** 351 | **CtrlFlow:** 27.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 5.117; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (95.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.1%)
- **Documentation Coverage:** 59.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_value_matches` **(Stateful Encapsulated Methods)** (Impact: 31.9)
    * *Intent:* # item comes from the client, can't match if it's invalid. if "/" not in item: return False # value ...
  * `best_match` **(Many-Argument Workhorses)** (Impact: 18.4)
  * `best_match` **(Many-Argument Workhorses)** (Impact: 15.3)
  * `__init__` **(Defensive Guards)** (Impact: 7.7)
  * `index` **(Defensive Guards)** (Impact: 7.7)
    * *Intent:* """Get the position of an entry or raise :exc:`ValueError`. :param key: The key to be looked up. .. ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 82
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 28`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.196848
  * `Imports (Out-Degree: 1):` .structures, __future__, codecs, collections.abc, re, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `werkzeug-3.1.8/src/werkzeug/middleware/lint.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.857)
- **Top Global Matches:** file_cluster_12: 6.857, file_cluster_5: 7.796, file_cluster_15: 8.752
- **Magnitude:** 260.76 | **LOC:** 440 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 1.836; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.7%), Complexity Load (formerly Cognitive Load) (51.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_start_response` **(Many-Argument Workhorses)** (Impact: 36.1)
  * `close` **(Compute Cores)** (Impact: 22.2)
  * `check_environ` **(Compute Cores)** (Impact: 17.7)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 14.7)
  * `check_headers` **(Compute Cores)** (Impact: 13.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 32`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 22`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.836
  * `Betweenness (structural):` 0.000169 | `Closeness (structural):` 0.005076
  * `Imports (Out-Degree: 4):` ..datastructures, ..http, ..wsgi, __future__, _typeshed.wsgi, types, typing, urllib.parse...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `werkzeug-3.1.8/src/werkzeug/middleware/profiler.py` (PYTHON) | Magnitude: 69.18 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Variable Declarations (core_var_decl: 21), snake_case Names (design_snake_case: 19)
- `werkzeug-3.1.8/examples/manage-plnt.py` (PYTHON) | Magnitude: 43.92 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Variable Declarations (core_var_decl: 24), snake_case Names (design_snake_case: 24)
- `werkzeug-3.1.8/src/werkzeug/routing/exceptions.py` (PYTHON) | Magnitude: 92.54 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 46), State Mutation (state_mutation: 21), Imports & Includes (import: 12)
- `werkzeug-3.1.8/examples/webpylike/webpylike.py` (PYTHON) | Magnitude: 49.86 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 24), State Mutation (state_mutation: 10), Imports & Includes (import: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `werkzeug-3.1.8/examples/shortly/templates/short_link_details.html` (HTML) | Magnitude: 15.26 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Server Response Boundaries (ssr_boundaries: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 9), File & Network I/O (io: 4)
- `werkzeug-3.1.8/examples/cupoftee/templates/layout.html` (HTML) | Magnitude: 15.4 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), File & Network I/O (io: 9), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)
- `werkzeug-3.1.8/tests/test_http.py` (PYTHON) | Magnitude: 327.06 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 651), Structural Keywords (return/def/void/export) (structural_boundaries: 339), Defensive Checks (assert/try/guards) (safety: 234), Variable Declarations (core_var_decl: 151)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `werkzeug-3.1.8/tests/test_routing.py` (PYTHON) | Magnitude: 584.18 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1127), Structural Keywords (return/def/void/export) (structural_boundaries: 480), Variable Declarations (core_var_decl: 447), snake_case Names (design_snake_case: 446)
- `werkzeug-3.1.8/tests/test_internal.py` (PYTHON) | Magnitude: 10.64 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Defensive Checks (assert/try/guards) (safety: 8), State Mutation (state_mutation: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `werkzeug-3.1.8/tests/res/index.html` (HTML) | Magnitude: 14.68 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 2), Variable Declarations (core_var_decl: 2), snake_case Names (design_snake_case: 2)
- `werkzeug-3.1.8/examples/cupoftee/templates/serverlist.html` (HTML) | Magnitude: 17.24 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Server Response Boundaries (ssr_boundaries: 30), Calls & Signatures With Arguments (args: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `werkzeug-3.1.8/examples/cupoftee/db.py` (PYTHON) | Magnitude: 60.36 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 31), State Mutation (state_mutation: 11), Calls & Signatures With Arguments (args: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `werkzeug-3.1.8/src/werkzeug/wrappers/request.py` -> **Severity: 2.095** (Bridge: 0.0209 * Flux: 99.9987%)
- `werkzeug-3.1.8/src/werkzeug/wrappers/response.py` -> **Severity: 1.518** (Bridge: 0.0152 * Flux: 100.0%)
- `werkzeug-3.1.8/src/werkzeug/exceptions.py` -> **Severity: 1.377** (Bridge: 0.0138 * Flux: 99.9999%)
- `werkzeug-3.1.8/src/werkzeug/test.py` -> **Severity: 1.33** (Bridge: 0.0133 * Flux: 100.0%)
- `werkzeug-3.1.8/src/werkzeug/utils.py` -> **Severity: 1.063** (Bridge: 0.0106 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `werkzeug-3.1.8/src/werkzeug/http.py` -> **Severity: 23.046** (Embedded: 0.2895 * Error Risk: 79.5965%)
- `werkzeug-3.1.8/src/werkzeug/datastructures/structures.py` -> **Severity: 22.236** (Embedded: 0.2779 * Error Risk: 80.0%)
- `werkzeug-3.1.8/src/werkzeug/_internal.py` -> **Severity: 20.541** (Embedded: 0.2907 * Error Risk: 70.6486%)
- `werkzeug-3.1.8/src/werkzeug/exceptions.py` -> **Severity: 20.507** (Embedded: 0.3075 * Error Risk: 66.6952%)
- `werkzeug-3.1.8/src/werkzeug/utils.py` -> **Severity: 19.936** (Embedded: 0.2527 * Error Risk: 78.8992%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `werkzeug-3.1.8/src/werkzeug/_internal.py` -> **Severity: 6080.003** (Blast Radius: 75.392 * Doc Risk: 80.6452%)
- `werkzeug-3.1.8/src/werkzeug/datastructures/__init__.py` -> **Severity: 4293.8** (Blast Radius: 42.938 * Doc Risk: 100.0%)
- `werkzeug-3.1.8/src/werkzeug/exceptions.py` -> **Severity: 4203.728** (Blast Radius: 46.241 * Doc Risk: 90.9091%)
- `werkzeug-3.1.8/src/werkzeug/http.py` -> **Severity: 4095.596** (Blast Radius: 76.061 * Doc Risk: 53.8462%)
- `werkzeug-3.1.8/src/werkzeug/datastructures/structures.py` -> **Severity: 3924.381** (Blast Radius: 52.402 * Doc Risk: 74.8899%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 199 literal sites + 2 sites through wrappers = 201

- `do_something` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `werkzeug-3.1.8/tests/test_debug.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 5731 call pairs -- scoped 41.8%, unique 0.0%, ambiguous 14.4%, external 43.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 5731 | 41.8% | 0.0% | 14.4% | 43.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 116 source files by call graph, 0 headers by include count, 82 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `werkzeug-3.1.8/src/werkzeug/datastructures/mixins.py` | 45 (+1 possible) | 87 | 266 |
| `werkzeug-3.1.8/src/werkzeug/http.py` | 24 (+1 possible) | 104 | 128 |
| `werkzeug-3.1.8/src/werkzeug/routing/rules.py` | 24 | 96 | 26 |
| `werkzeug-3.1.8/src/werkzeug/datastructures/structures.py` | 20 (+5 possible) | 44 | 66 |
| `werkzeug-3.1.8/src/werkzeug/test.py` | 20 (+29 possible) | 109 | 125 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 22 | 22 | 0 |
| _typeshed | 20 | 20 | 0 |
| click | 8 | 8 | 0 |
| IPython | 7 | 14 | 0 |
| jinja2 | 7 | 7 | 0 |
| sqlalchemy | 7 | 11 | 0 |
| typing_extensions | 7 | 7 | 0 |
| markupsafe | 5 | 5 | 0 |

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
