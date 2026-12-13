# ARCHITECTURAL_BRIEF: python-multipart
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
- **Scope:** 41 analyzed artifact(s), 2266 LOC.
- **Load-bearing artifact:** `python_multipart-0.0.22/python_multipart/exceptions.py` -- 4 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `python_multipart-0.0.22/tests/test_multipart.py` -- pulls in 17 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `python_multipart-0.0.22/python_multipart/multipart.py` at magnitude 1434.84 (structural weight, not risk).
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
| Total Artifacts | 71 |
| Analyzed Artifacts (Scanned) | 41 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 30 |
| Total LOC | 2266 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 57.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2574 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1798 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.5217 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 5 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| YAML | 26 | 161 | 63.4% |
| PYTHON | 12 | 2105 | 29.3% |
| MARKDOWN | 2 | 0 | 4.9% |
| PLAINTEXT | 1 | 0 | 2.4% |

## 4.1 SOURCE ENCODINGS
All 41 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 83%, Declarative / Non-Code 5%, Large Core Modules (2) 5%, Generic / Templated Code Files 2%, Large Core Modules (3) 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 38 | 92.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 3 | 7.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 30*

**Composition by Extension & Reason:**
- `.http`: 26x Excluded (Unsupported Extension: '.http')
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 48.5 | 4.8 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 81.9 | 17.2 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 5.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.5 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 65.4 | 6.8 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 10.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 9.8 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 34 | 5 | 1 | `python_multipart-0.0.22/python_multipart/multipart.py` |
| cleanup | 52 | 4 | 0 | `python_multipart-0.0.22/tests/test_multipart.py` |
| guards | 106 | 6 | 4 | `python_multipart-0.0.22/python_multipart/multipart.py` |
| danger | 117 | 8 | 2 | `python_multipart-0.0.22/python_multipart/multipart.py` |
| concurrency | 3 | 1 | 0 | `python_multipart-0.0.22/tests/test_multipart.py` |
| connectivity | 251 | 7 | 6 | `python_multipart-0.0.22/tests/test_multipart.py` |
| io | 129 | 4 | 0 | `python_multipart-0.0.22/tests/test_multipart.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 1 | 1 | 0 | `python_multipart-0.0.22/tests/test_multipart.py` |
| regex | 1 | 1 | 0 | `python_multipart-0.0.22/tests/compat.py` |
| events | 30 | 1 | 0 | `python_multipart-0.0.22/python_multipart/multipart.py` |
| tests | 252 | 2 | 0 | `python_multipart-0.0.22/tests/test_multipart.py` |
| docs | 71 | 5 | 1 | `python_multipart-0.0.22/python_multipart/multipart.py` |
| debt | 47 | 3 | 0 | `python_multipart-0.0.22/tests/test_multipart.py` |
| mutation | 1063 | 12 | 10 | `python_multipart-0.0.22/python_multipart/multipart.py` |
| dead_code | 85 | 2 | 0 | `python_multipart-0.0.22/tests/test_multipart.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `python_multipart-0.0.22/tests/test_multipart.py` (Hits: 114)
- `python_multipart-0.0.22/python_multipart/multipart.py` (Hits: 9)
- `python_multipart-0.0.22/python_multipart/decoders.py` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **exceptions.py** (`python_multipart-0.0.22/python_multipart/exceptions.py`) — 4 inbound connections
2. **multipart.py** (`python_multipart-0.0.22/python_multipart/multipart.py`) — 4 inbound connections
3. **decoders.py** (`python_multipart-0.0.22/python_multipart/decoders.py`) — 3 inbound connections
4. **__init__.py** (`python_multipart-0.0.22/python_multipart/__init__.py`) — 1 inbound connections
5. **compat.py** (`python_multipart-0.0.22/tests/compat.py`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_multipart.py** (`python_multipart-0.0.22/tests/test_multipart.py`) — 17 outbound dependencies
2. **multipart.py** (`python_multipart-0.0.22/python_multipart/multipart.py`) — 14 outbound dependencies
3. **compat.py** (`python_multipart-0.0.22/tests/compat.py`) — 8 outbound dependencies
4. **__init__.py** (`python_multipart-0.0.22/multipart/__init__.py`) — 5 outbound dependencies
5. **decoders.py** (`python_multipart-0.0.22/python_multipart/decoders.py`) — 4 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_internal_write` **(Many-Argument Workhorses)** (@ `python_multipart-0.0.22/python_multipart/multipart.py`) -> Impact: **161.0** | LOC: 420
  * *Intent:* # Get values from locals. boundary = self.boundary # Get our state, flags and index. These are persisted between calls to # this function. state = sel...
- `__init__` **(Many-Argument Workhorses)** (@ `python_multipart-0.0.22/python_multipart/multipart.py`) -> Impact: **101.2** | LOC: 234
- `_internal_write` **(Many-Argument Workhorses)** (@ `python_multipart-0.0.22/python_multipart/multipart.py`) -> Impact: **58.9** | LOC: 137
- `data_callback` **(Many-Argument Workhorses)** (@ `python_multipart-0.0.22/python_multipart/multipart.py`) -> Impact: **25.9** | LOC: 38
  * *Intent:* # Helper function that makes calling a callback with data easier. The # 'remaining' parameter will callback from the marked value until the # end of t...
- `_get_disk_file` **(Stateful Encapsulated Methods)** (@ `python_multipart-0.0.22/python_multipart/multipart.py`) -> Impact: **18.5** | LOC: 59
  * *Intent:* """This function is responsible for getting a file object on-disk for us."""
- `__new__` **(Many-Argument Workhorses)** (@ `python_multipart-0.0.22/tests/compat.py`) -> Impact: **18.1** | LOC: 49
- `parse_form` **(Many-Argument Workhorses)** (@ `python_multipart-0.0.22/python_multipart/multipart.py`) -> Impact: **17.1** | LOC: 48
- `callback` **(Many-Argument Workhorses)** (@ `python_multipart-0.0.22/python_multipart/multipart.py`) -> Impact: **16.1** | LOC: 29
- `test_request_body_fuzz` **(I/O & Config Routines)** (@ `python_multipart-0.0.22/tests/test_multipart.py`) -> Impact: **14.9** | LOC: 71
  * *Intent:* """ This test randomly fuzzes the request body to ensure that no strange exceptions are raised and we don't end up in a strange state. The fuzzing con...
- `parse_options_header` **(Defensive Guards)** (@ `python_multipart-0.0.22/python_multipart/multipart.py`) -> Impact: **14.8** | LOC: 41
  * *Intent:* # fmt: on """Parses a Content-Type header into a value in the following format: (content_type, {parameters})."""

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `python_multipart-0.0.22/python_multipart` | 4 | 1579.6 | 20.93% | 47.51% |
| `python_multipart-0.0.22/tests` | 4 | 999.94 | 19.82% | 0.0% |
| `python_multipart-0.0.22/tests/test_data/http` | 26 | 338.22 | 0.0% | 0.0% |
| `python_multipart-0.0.22/multipart` | 4 | 54.98 | 4.64% | 0.0% |
| `python_multipart-0.0.22` | 3 | 3.86 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `python_multipart-0.0.22/python_multipart/decoders.py` -> **99.9994%** Exposure
- `python_multipart-0.0.22/python_multipart/multipart.py` -> **90.0446%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `python_multipart-0.0.22/python_multipart/decoders.py` -> **100.0%** Exposure
- `python_multipart-0.0.22/python_multipart/multipart.py` -> **100.0%** Exposure
- `python_multipart-0.0.22/multipart/__init__.py` -> **98.2014%** Exposure
- `python_multipart-0.0.22/python_multipart/__init__.py` -> **83.2018%** Exposure
- `python_multipart-0.0.22/python_multipart/exceptions.py` -> **16.7982%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `python_multipart-0.0.22/tests/test_multipart.py` -> **84** Orphaned Functions | **10** Duplicates
- `python_multipart-0.0.22/python_multipart/multipart.py` -> **0** Orphaned Functions | **10** Duplicates
- `python_multipart-0.0.22/python_multipart/decoders.py` -> **0** Orphaned Functions | **4** Duplicates
- `python_multipart-0.0.22/tests/test_file.py` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `49` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `python_multipart-0.0.22/python_multipart/multipart.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.203)
- **Top Global Matches:** file_cluster_12: 8.203, file_cluster_5: 8.516, file_cluster_4: 10.153
- **Magnitude:** 1434.84 | **LOC:** 1875 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **14**; blast radius 81.755; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (90.0%), Guard Balance (formerly Safety Score) (81.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 53.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_internal_write` **(Many-Argument Workhorses)** (Impact: 161.0)
    * *Intent:* # Get values from locals. boundary = self.boundary # Get our state, flags and index. These are persi...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 101.2)
  * `_internal_write` **(Many-Argument Workhorses)** (Impact: 58.9)
  * `data_callback` **(Many-Argument Workhorses)** (Impact: 25.9)
    * *Intent:* # Helper function that makes calling a callback with data easier. The # 'remaining' parameter will c...
  * `_get_disk_file` **(Stateful Encapsulated Methods)** (Impact: 18.5)
    * *Intent:* """This function is responsible for getting a file object on-disk for us."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 188 instances
* *State Mutation (weighted view):* 695
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 164`, Structural Keywords (return/def/void/export) `structural_boundaries: 198`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 319`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 76`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 45`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 81.755
  * `Betweenness (structural):` 0.005128 | `Closeness (structural):` 0.104167
  * `Imports (Out-Degree: 2):` .decoders, .exceptions, __future__, collections.abc, email.message, enum, io, logging...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `python_multipart-0.0.22/tests/test_multipart.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.887)
- **Top Global Matches:** file_cluster_12: 7.887, file_cluster_5: 8.467, file_cluster_7: 9.362
- **Magnitude:** 890.94 | **LOC:** 1429 | **CtrlFlow:** 5.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 18.229; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (60.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.2%), Connectivity (formerly Api Exposure) (13.7%)
- **Documentation Coverage:** 92.029% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_request_body_fuzz` **(I/O & Config Routines)** (Impact: 14.9)
    * *Intent:* """ This test randomly fuzzes the request body to ensure that no strange exceptions are raised and w...
  * `test_http` **(Defensive Guards)** (Impact: 14.4)
    * *Intent:* # Firstly, create our parser with the given boundary. boundary = param["result"]["boundary"] if isin...
  * `test_feed_single_bytes` **(Compute Cores)** (Impact: 12.4)
    * *Intent:* """ This test parses multipart bodies 1 byte at a time. """
  * `test_request_body_fuzz_random_data` **(Defensive Guards)** (Impact: 8.9)
    * *Intent:* """ This test will fuzz the multipart parser with some number of iterations of randomly-generated da...
  * `assert_file` **(Many-Argument Workhorses)** (Impact: 7.8)
    * *Intent:* # Find this file. found = None for f in self.files: if f.field_name == field_name: found = f break #...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 70 instances
* *State Mutation (weighted view):* 382
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 246`, Calls & Signatures With Arguments `args: 138`, Function Declarations `func_start: 138`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 43`, State Mutation `state_mutation: 242`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 10`, Unreferenced Definitions `unreferenced_by_name: 84`
* *Architecture:* File & Network I/O `io: 114`, Public / Exported Surface `api: 149`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 11`, Test Assertions `test: 251`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .compat, __future__, collections.abc, io, logging, os, pytest, python_multipart.decoders...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/python_multipart/decoders.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.963)
- **Top Global Matches:** file_cluster_15: 5.963, file_cluster_11: 8.13, file_cluster_2: 8.482
- **Magnitude:** 102.68 | **LOC:** 186 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 72.341; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (67.4%), Connectivity (formerly Api Exposure) (58.5%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write` **(Defensive Guards)** (Impact: 10.4)
    * *Intent:* """Takes any input data provided, decodes it as base64, and passes it on to the underlying object. I...
  * `write` **(Compute Cores)** (Impact: 10.0)
    * *Intent:* """Takes any input data provided, decodes it as quoted-printable, and passes it on to the underlying...
  * `finalize` **(Defensive Guards)** (Impact: 5.1)
    * *Intent:* """Finalize this object. This should be called when no more data should be written to the stream. Th...
  * `finalize` **(Defensive Guards)** (Impact: 5.0)
    * *Intent:* """Finalize this object. This should be called when no more data should be written to the stream. Th...
  * `close` **(Defensive Guards)** (Impact: 3.1)
    * *Intent:* """Close this decoder. If the underlying object has a `close()` method, this function will call it. ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 18`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 10`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 72.341
  * `Betweenness (structural):` 0.000641 | `Closeness (structural):` 0.102083
  * `Imports (Out-Degree: 1):` .exceptions, base64, binascii, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `python_multipart-0.0.22/tests/compat.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.741)
- **Top Global Matches:** file_cluster_5: 8.741, file_cluster_7: 11.009, file_cluster_14: 11.205
- **Magnitude:** 91.6 | **LOC:** 118 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 22.103; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (46.5%), Complexity Load (formerly Cognitive Load) (42.0%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__new__` **(Many-Argument Workhorses)** (Impact: 18.1)
  * `ensure_in_path` **(Stateful Encapsulated Methods)** (Impact: 6.9)
    * *Intent:* """ Ensure that a given path is in the sys.path array """
  * `parametrize` **(Generic / Templated Code)** (Impact: 5.9)
    * *Intent:* # We don't use the pytest parametrizing function, since it seems to break # with unittest.TestCase s...
  * `create_new_func` **(Generic / Templated Code)** (Impact: 2.6)
    * *Intent:* # Create a replacement function.
  * `_samefile` **(Stateful Encapsulated Methods)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.103
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 0):` __future__, collections.abc, functools, os, re, sys, types, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `python_multipart-0.0.22/multipart/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 4.7)
- **Top Global Matches:** file_cluster_7: 4.7, file_cluster_12: 8.544, file_cluster_14: 8.72
- **Magnitude:** 23.42 | **LOC:** 25 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 18.229; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.2%), Guard Balance (formerly Safety Score) (54.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (18.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 4`
* *Architecture:* Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` importlib.util, pathlib, python_multipart, sys, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/python_multipart/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.004)
- **Top Global Matches:** file_cluster_2: 2.004, file_cluster_17: 4.332, file_cluster_13: 5.29
- **Magnitude:** 21.44 | **LOC:** 26 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 33.724; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.2%), Guard Balance (formerly Safety Score) (53.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 33.724
  * `Betweenness (structural):` 0.001923 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 1):` .multipart
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `python_multipart-0.0.22/python_multipart/exceptions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.558)
- **Top Global Matches:** file_cluster_2: 4.558, file_cluster_17: 5.426, file_cluster_13: 5.932
- **Magnitude:** 20.64 | **LOC:** 35 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 133.832; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (65.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.9%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 6`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 133.832
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.135
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `python_multipart-0.0.22/tests/test_data/http/mixed_plain_and_base64_encoding.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.012)
- **Top Global Matches:** file_cluster_2: 2.012, file_cluster_17: 4.946, file_cluster_13: 6.222
- **Magnitude:** 15.36 | **LOC:** 19 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/tests/test_data/http/multiple_files.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.101)
- **Top Global Matches:** file_cluster_2: 2.101, file_cluster_17: 4.93, file_cluster_13: 6.263
- **Magnitude:** 15.24 | **LOC:** 14 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/tests/test_data/http/single_field_single_file.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.115)
- **Top Global Matches:** file_cluster_2: 2.115, file_cluster_17: 5.0, file_cluster_13: 6.251
- **Magnitude:** 15.22 | **LOC:** 14 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/tests/test_data/http/multiple_fields.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.131)
- **Top Global Matches:** file_cluster_2: 2.131, file_cluster_17: 4.943, file_cluster_13: 6.272
- **Magnitude:** 15.2 | **LOC:** 11 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/tests/test_data/http/almost_match_boundary.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.197)
- **Top Global Matches:** file_cluster_2: 2.197, file_cluster_17: 4.973, file_cluster_13: 6.293
- **Magnitude:** 13.64 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/tests/test_data/http/base64_encoding.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.18)
- **Top Global Matches:** file_cluster_2: 2.18, file_cluster_17: 5.025, file_cluster_13: 6.272
- **Magnitude:** 13.64 | **LOC:** 8 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/tests/test_data/http/header_with_number.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.197)
- **Top Global Matches:** file_cluster_2: 2.197, file_cluster_17: 4.973, file_cluster_13: 6.293
- **Magnitude:** 13.64 | **LOC:** 8 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/tests/test_data/http/quoted_printable_encoding.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.197)
- **Top Global Matches:** file_cluster_2: 2.197, file_cluster_17: 4.973, file_cluster_13: 6.293
- **Magnitude:** 13.64 | **LOC:** 8 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/tests/test_data/http/single_file.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.18)
- **Top Global Matches:** file_cluster_2: 2.18, file_cluster_17: 5.025, file_cluster_13: 6.272
- **Magnitude:** 13.64 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/tests/test_data/http/utf8_filename.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.197)
- **Top Global Matches:** file_cluster_2: 2.197, file_cluster_17: 4.973, file_cluster_13: 6.293
- **Magnitude:** 13.64 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/tests/test_data/http/almost_match_boundary_without_CR.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.228)
- **Top Global Matches:** file_cluster_2: 2.228, file_cluster_17: 4.987, file_cluster_13: 6.303
- **Magnitude:** 13.12 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/tests/test_data/http/almost_match_boundary_without_LF.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.228)
- **Top Global Matches:** file_cluster_2: 2.228, file_cluster_17: 4.987, file_cluster_13: 6.303
- **Magnitude:** 13.12 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/tests/test_data/http/almost_match_boundary_without_final_hyphen.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.228)
- **Top Global Matches:** file_cluster_2: 2.228, file_cluster_17: 4.987, file_cluster_13: 6.303
- **Magnitude:** 13.12 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/tests/test_data/http/single_field.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.228)
- **Top Global Matches:** file_cluster_2: 2.228, file_cluster_17: 4.987, file_cluster_13: 6.303
- **Magnitude:** 13.12 | **LOC:** 7 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/tests/test_data/http/single_field_blocks.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.228)
- **Top Global Matches:** file_cluster_2: 2.228, file_cluster_17: 4.987, file_cluster_13: 6.303
- **Magnitude:** 13.12 | **LOC:** 7 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/tests/test_data/http/single_field_longer.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.228)
- **Top Global Matches:** file_cluster_2: 2.228, file_cluster_17: 4.987, file_cluster_13: 6.303
- **Magnitude:** 13.12 | **LOC:** 7 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/tests/test_data/http/single_field_with_leading_newlines.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.228)
- **Top Global Matches:** file_cluster_2: 2.228, file_cluster_17: 4.987, file_cluster_13: 6.303
- **Magnitude:** 13.12 | **LOC:** 7 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_multipart-0.0.22/tests/test_data/http/CRLF_in_header.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.377)
- **Top Global Matches:** file_cluster_2: 2.377, file_cluster_17: 5.057, file_cluster_13: 6.354
- **Magnitude:** 11.56 | **LOC:** 4 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.229
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

*No file sits within 2% of a second archetype -- no mixed-responsibility candidates.*

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `python_multipart-0.0.22/python_multipart/multipart.py` -> **Severity: 0.513** (Bridge: 0.0051 * Flux: 100.0%)
- `python_multipart-0.0.22/python_multipart/__init__.py` -> **Severity: 0.16** (Bridge: 0.0019 * Flux: 83.2018%)
- `python_multipart-0.0.22/python_multipart/decoders.py` -> **Severity: 0.064** (Bridge: 0.0006 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `python_multipart-0.0.22/python_multipart/multipart.py` -> **Severity: 8.536** (Embedded: 0.1042 * Error Risk: 81.9475%)
- `python_multipart-0.0.22/python_multipart/decoders.py` -> **Severity: 6.884** (Embedded: 0.1021 * Error Risk: 67.4386%)
- `python_multipart-0.0.22/python_multipart/exceptions.py` -> **Severity: 6.731** (Embedded: 0.135 * Error Risk: 49.8571%)
- `python_multipart-0.0.22/tests/compat.py` -> **Severity: 2.008** (Embedded: 0.025 * Error Risk: 80.3302%)
- `python_multipart-0.0.22/python_multipart/__init__.py` -> **Severity: 1.339** (Embedded: 0.025 * Error Risk: 53.5654%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `python_multipart-0.0.22/python_multipart/multipart.py` -> **Severity: 4379.73** (Blast Radius: 81.755 * Doc Risk: 53.5714%)
- `python_multipart-0.0.22/python_multipart/decoders.py` -> **Severity: 2411.364** (Blast Radius: 72.341 * Doc Risk: 33.3333%)
- `python_multipart-0.0.22/tests/compat.py` -> **Severity: 2026.109** (Blast Radius: 22.103 * Doc Risk: 91.6667%)
- `python_multipart-0.0.22/tests/test_file.py` -> **Severity: 1822.9** (Blast Radius: 18.229 * Doc Risk: 100.0%)
- `python_multipart-0.0.22/tests/test_multipart.py` -> **Severity: 1677.597** (Blast Radius: 18.229 * Doc Risk: 92.029%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 695 call pairs -- scoped 27.5%, unique 0.0%, ambiguous 15.3%, external 57.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 695 | 27.5% | 0.0% | 15.3% | 57.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 5 source files by call graph, 0 headers by include count, 36 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `python_multipart-0.0.22/python_multipart/decoders.py` | 2 | 5 | 2 |
| `python_multipart-0.0.22/python_multipart/multipart.py` | 2 | 53 | 54 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 1 | 1 | 0 |
| yaml | 1 | 1 | 0 |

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
