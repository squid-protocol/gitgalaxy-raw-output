# ARCHITECTURAL_BRIEF: httpx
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
- **Scope:** 63 analyzed artifact(s), 12217 LOC.
- **Load-bearing artifact:** `httpx-0.28.1/httpx/_models.py` -- 33 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `httpx-0.28.1/httpx/_client.py` -- pulls in 23 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `httpx-0.28.1/httpx/_models.py` at magnitude 1206.56 (structural weight, not risk).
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
| Total Artifacts | 70 |
| Analyzed Artifacts (Scanned) | 63 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 7 |
| Total LOC | 12217 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 90.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2191 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3912 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 27.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.0989 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 60 | 12217 | 95.2% |
| MARKDOWN | 3 | 0 | 4.8% |

## 4.1 SOURCE ENCODINGS
All 63 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 43%, Large Core Modules (3) 19%, Data / Markup / Trivial 13%, Parameter Forwarders Files 6%, Type Conversions Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 60 | 95.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 3 | 4.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 7*

**Composition by Extension & Reason:**
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.json`: 1x Excluded (Massive Static Asset Blob: 9747 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 97.2 | 29.0 | 30.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 48.5 | 49.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 97.2 | 4.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.6 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 78.6 | 24.6 | 12.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 35.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 32.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 6.7 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 79.2 | 95.2 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 298 | 36 | 15 | `httpx-0.28.1/tests/models/test_url.py` |
| cleanup | 325 | 35 | 14 | `httpx-0.28.1/tests/client/test_auth.py` |
| guards | 1776 | 49 | 78 | `httpx-0.28.1/tests/models/test_url.py` |
| danger | 353 | 46 | 14 | `httpx-0.28.1/httpx/_models.py` |
| concurrency | 787 | 31 | 56 | `httpx-0.28.1/tests/client/test_auth.py` |
| connectivity | 1092 | 55 | 43 | `httpx-0.28.1/tests/models/test_responses.py` |
| io | 947 | 42 | 40 | `httpx-0.28.1/tests/models/test_responses.py` |
| crypto | 11 | 8 | 1 | `httpx-0.28.1/httpx/_auth.py` |
| ipc | 0 | 0 | 0 | - |
| time | 9 | 4 | 0 | `httpx-0.28.1/httpx/_client.py` |
| serialization | 27 | 6 | 0 | `httpx-0.28.1/tests/models/test_requests.py` |
| regex | 26 | 5 | 0 | `httpx-0.28.1/httpx/_urlparse.py` |
| events | 90 | 10 | 2 | `httpx-0.28.1/tests/conftest.py` |
| tests | 883 | 34 | 39 | `httpx-0.28.1/tests/models/test_responses.py` |
| docs | 300 | 39 | 12 | `httpx-0.28.1/httpx/_models.py` |
| debt | 61 | 13 | 3 | `httpx-0.28.1/httpx/_main.py` |
| mutation | 6063 | 55 | 208 | `httpx-0.28.1/httpx/_client.py` |
| dead_code | 552 | 32 | 27 | `httpx-0.28.1/tests/models/test_responses.py` |
| credential | 5 | 3 | 0 | `httpx-0.28.1/tests/models/test_cookies.py` |
| threat | 6 | 4 | 0 | `httpx-0.28.1/tests/models/test_url.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 3 | 1 | 0 | `httpx-0.28.1/httpx/_multipart.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **2.3333**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.1538**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `httpx-0.28.1/tests/models/test_responses.py` (Hits: 102)
- `httpx-0.28.1/tests/client/test_auth.py` (Hits: 88)
- `httpx-0.28.1/tests/models/test_url.py` (Hits: 82)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **_models.py** (`httpx-0.28.1/httpx/_models.py`) — 33 inbound connections
2. **__init__.py** (`httpx-0.28.1/httpx/__init__.py`) — 32 inbound connections
3. **_urls.py** (`httpx-0.28.1/httpx/_urls.py`) — 22 inbound connections
4. **_client.py** (`httpx-0.28.1/httpx/_client.py`) — 19 inbound connections
5. **_types.py** (`httpx-0.28.1/httpx/_types.py`) — 12 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **_client.py** (`httpx-0.28.1/httpx/_client.py`) — 23 outbound dependencies
2. **_main.py** (`httpx-0.28.1/httpx/_main.py`) — 18 outbound dependencies
3. **_models.py** (`httpx-0.28.1/httpx/_models.py`) — 18 outbound dependencies
4. **__init__.py** (`httpx-0.28.1/httpx/__init__.py`) — 14 outbound dependencies
5. **default.py** (`httpx-0.28.1/httpx/_transports/default.py`) — 14 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `urlparse` **(Many-Argument Workhorses)** (@ `httpx-0.28.1/httpx/_urlparse.py`) -> Impact: **86.3** | LOC: 133
  * *Intent:* # Initial basic checks on allowable URLs. # --------------------------------------- # Hard limit the maximum allowable URL length. if len(url) > MAX_U...
- `main` **(Many-Argument Workhorses)** (@ `httpx-0.28.1/httpx/_main.py`) -> Impact: **45.2** | LOC: 55
- `__init__` **(Many-Argument Workhorses)** (@ `httpx-0.28.1/httpx/_config.py`) -> Impact: **41.9** | LOC: 45
- `redirects` **(Compute Cores)** (@ `httpx-0.28.1/tests/client/test_redirects.py`) -> Impact: **40.7** | LOC: 106
- `__init__` **(Many-Argument Workhorses)** (@ `httpx-0.28.1/httpx/_client.py`) -> Impact: **36.0** | LOC: 78
- `__init__` **(Many-Argument Workhorses)** (@ `httpx-0.28.1/httpx/_client.py`) -> Impact: **36.0** | LOC: 78
- `__init__` **(Stateful Encapsulated Methods)** (@ `httpx-0.28.1/httpx/_urls.py`) -> Impact: **33.9** | LOC: 37
- `__init__` **(Many-Argument Workhorses)** (@ `httpx-0.28.1/httpx/_models.py`) -> Impact: **31.7** | LOC: 57
- `create_ssl_context` **(Many-Argument Workhorses)** (@ `httpx-0.28.1/httpx/_config.py`) -> Impact: **30.4** | LOC: 47
- `trace` **(Many-Argument Workhorses)** (@ `httpx-0.28.1/httpx/_main.py`) -> Impact: **29.9** | LOC: 37

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `httpx-0.28.1/httpx` | 17 | 5110.72 | 38.4% | 15.47% |
| `httpx-0.28.1/tests/client` | 11 | 2530.86 | 27.48% | 0.0% |
| `httpx-0.28.1/tests` | 18 | 2376.7 | 17.56% | 0.0% |
| `httpx-0.28.1/tests/models` | 8 | 1445.56 | 21.83% | 0.0% |
| `httpx-0.28.1/httpx/_transports` | 6 | 543.56 | 49.28% | 0.0% |
| `httpx-0.28.1` | 3 | 26.58 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `httpx-0.28.1/httpx/_exceptions.py` -> **97.2034%** Exposure
- `httpx-0.28.1/httpx/_auth.py` -> **89.0811%** Exposure
- `httpx-0.28.1/httpx/_decoders.py` -> **39.3199%** Exposure
- `httpx-0.28.1/httpx/_urls.py` -> **37.3818%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `httpx-0.28.1/httpx/_auth.py` -> **100.0%** Exposure
- `httpx-0.28.1/httpx/_config.py` -> **100.0%** Exposure
- `httpx-0.28.1/httpx/_content.py` -> **100.0%** Exposure
- `httpx-0.28.1/httpx/_decoders.py` -> **100.0%** Exposure
- `httpx-0.28.1/httpx/_models.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `httpx-0.28.1/tests/models/test_responses.py` -> **71** Orphaned Functions | **4** Duplicates
- `httpx-0.28.1/tests/models/test_url.py` -> **69** Orphaned Functions | **0** Duplicates
- `httpx-0.28.1/tests/client/test_auth.py` -> **37** Orphaned Functions | **0** Duplicates
- `httpx-0.28.1/tests/client/test_client.py` -> **33** Orphaned Functions | **2** Duplicates
- `httpx-0.28.1/tests/test_content.py` -> **27** Orphaned Functions | **4** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `3` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `266` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `httpx-0.28.1/httpx/_models.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.681)
- **Top Global Matches:** file_cluster_5: 6.681, file_cluster_12: 7.387, file_cluster_7: 9.786
- **Magnitude:** 1206.56 | **LOC:** 1278 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **33** in-repo importer(s); it depends on **18**; blast radius 163.488; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (98.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.5%)
- **Documentation Coverage:** 52.795% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 31.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 24.3)
  * `delete` **(Many-Argument Workhorses)** (Impact: 23.5)
  * `get` **(Many-Argument Workhorses)** (Impact: 23.2)
  * `__init__` **(Defensive Guards)** (Impact: 18.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 146 instances
* *Async & Concurrency (weighted view):* 70
* *State Mutation (weighted view):* 474
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 182`, Structural Keywords (return/def/void/export) `structural_boundaries: 229`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 95`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, State Mutation `state_mutation: 182`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 67`, Async & Concurrency `concurrency: 15`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Documentation Blocks `doc: 51`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 163.488
  * `Betweenness (structural):` 0.058029 | `Closeness (structural):` 0.605735
  * `Imports (Out-Degree: 8):` ._content, ._decoders, ._exceptions, ._multipart, ._status_codes, ._types, ._urls, ._utils...
  * `Imported By (In-Degree: 33):` (Excluded from Brief to save tokens)

### `httpx-0.28.1/httpx/_client.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.658)
- **Top Global Matches:** file_cluster_12: 6.658, file_cluster_16: 7.733, file_cluster_5: 8.173
- **Magnitude:** 1087.58 | **LOC:** 2020 | **CtrlFlow:** 8.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **23**; blast radius 20.507; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (60.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 77.3438% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 36.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 36.0)
  * `_send_handling_redirects` **(Stateful Encapsulated Methods)** (Impact: 19.7)
  * `_send_handling_redirects` **(Stateful Encapsulated Methods)** (Impact: 19.7)
  * `build_request` **(Many-Argument Workhorses)** (Impact: 16.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 21 instances
* *Amplified Cascading Flux:* 78 instances
* *Async & Concurrency (weighted view):* 156
* *State Mutation (weighted view):* 308
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 101`, Structural Keywords (return/def/void/export) `structural_boundaries: 253`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 152`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 55`, Async & Concurrency `concurrency: 51`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 49`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.507
  * `Betweenness (structural):` 0.036943 | `Closeness (structural):` 0.387097
  * `Imports (Out-Degree: 12):` .__version__, ._auth, ._config, ._decoders, ._exceptions, ._models, ._status_codes, ._transports.base...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `httpx-0.28.1/tests/client/test_auth.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.12)
- **Top Global Matches:** file_cluster_12: 8.12, file_cluster_5: 9.31, file_cluster_13: 10.076
- **Magnitude:** 844.4 | **LOC:** 773 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 3.203; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.4%), Complexity Load (formerly Cognitive Load) (35.7%)
- **Documentation Coverage:** 78.4946% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `challenge_send` **(Compute Cores)** (Impact: 8.2)
  * `test_digest_auth` **(Defensive Guards)** (Impact: 7.5)
  * `test_digest_auth_no_specified_qop` **(Defensive Guards)** (Impact: 4.4)
  * `auth_flow` **(Generic / Templated Code)** (Impact: 4.1)
  * `__call__` **(Parameter Forwarders)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 76 instances
* *Amplified Cascading Flux:* 17 instances
* *Async & Concurrency (weighted view):* 465
* *State Mutation (weighted view):* 212
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 276`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 178`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* File & Network I/O `io: 88`, Public / Exported Surface `api: 48`, Async & Concurrency `concurrency: 85`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 102`, Documentation Blocks `doc: 15`, Test Assertions `test: 74`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 43`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.203
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` ..common, anyio, hashlib, httpx, netrc, os, pytest, sys...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpx-0.28.1/tests/models/test_responses.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.256)
- **Top Global Matches:** file_cluster_12: 8.256, file_cluster_13: 9.142, file_cluster_11: 9.396
- **Magnitude:** 781.36 | **LOC:** 1038 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 3.203; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (44.7%), Guard Balance (formerly Safety Score) (38.2%)
- **Documentation Coverage:** 89.6774% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_aiter_raw_with_chunksize` **(Defensive Guards)** (Impact: 4.8)
  * `test_aiter_bytes_with_chunk_size` **(Defensive Guards)** (Impact: 4.6)
  * `test_aiter_text_with_chunk_size` **(Defensive Guards)** (Impact: 4.6)
  * `test_raise_for_status` **(Defensive Guards)** (Impact: 3.8)
  * `test_cannot_read_after_stream_consumed` **(I/O & Config Routines)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Race Conditions:* 40 instances
* *Amplified Cascading Flux:* 55 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 243
* *State Mutation (weighted view):* 300
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 293`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 78`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 190`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 71`
* *Architecture:* File & Network I/O `io: 102`, Public / Exported Surface `api: 78`, Async & Concurrency `concurrency: 43`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 172`, Documentation Blocks `doc: 8`, Test Assertions `test: 115`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.203
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` chardet, httpx, json, pickle, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpx-0.28.1/tests/client/test_async_client.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.501)
- **Top Global Matches:** file_cluster_12: 9.501, file_cluster_13: 9.912, file_cluster_0: 10.4
- **Magnitude:** 581.14 | **LOC:** 376 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 3.203; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.1%), Guard Balance (formerly Safety Score) (33.7%)
- **Documentation Coverage:** 97.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_raise_for_status` **(Defensive Guards)** (Impact: 6.3)
  * `test_context_managed_transport_and_mount` **(Annotated & Test Methods)** (Impact: 2.9)
  * `test_cancellation_during_stream` **(Annotated & Test Methods)** (Impact: 2.9)
    * *Intent:* """ If any BaseException is raised during streaming the response, then the stream should be closed. ...
  * `test_context_managed_transport` **(Annotated & Test Methods)** (Impact: 2.5)
  * `response_with_cancel_during_stream` **(Generic / Templated Code)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 65 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 414
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 193`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 46`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* File & Network I/O `io: 35`, Public / Exported Surface `api: 37`, Async & Concurrency `concurrency: 89`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 1`, Test Assertions `test: 62`, Resource Cleanup (close/free/dispose) `cleanup: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.203
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, datetime, httpx, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpx-0.28.1/tests/test_content.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.9)
- **Top Global Matches:** file_cluster_12: 7.9, file_cluster_5: 9.13, file_cluster_7: 10.281
- **Magnitude:** 489.98 | **LOC:** 519 | **CtrlFlow:** 5.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 3.203; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (29.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_aiterator_content` **(Defensive Guards)** (Impact: 5.7)
  * `test_multipart_multiple_files_single_input_content` **(I/O & Config Routines)** (Impact: 4.4)
  * `test_bytes_content` **(Defensive Guards)** (Impact: 4.2)
  * `test_multipart_data_and_files_content` **(Defensive Guards)** (Impact: 4.2)
  * `test_multipart_files_content` **(Defensive Guards)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 38 instances
* *Amplified Cascading Flux:* 33 instances
* *Async & Concurrency (weighted view):* 233
* *State Mutation (weighted view):* 143
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 77`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* File & Network I/O `io: 29`, Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 43`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 150`, Test Assertions `test: 56`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.203
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` httpx, io, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpx-0.28.1/tests/test_asgi.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.831)
- **Top Global Matches:** file_cluster_13: 8.831, file_cluster_15: 9.608, file_cluster_11: 10.281
- **Magnitude:** 481.04 | **LOC:** 225 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 3.203; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (52.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.8%)
- **Documentation Coverage:** 95.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_body` **(Many-Argument Workhorses)** (Impact: 5.1)
  * `echo_body` **(Parameter Forwarders)** (Impact: 4.5)
  * `echo_headers` **(Type Conversions)** (Impact: 4.5)
  * `test_asgi_disconnect_after_response_complete` **(Annotated & Test Methods)** (Impact: 3.6)
  * `hello_world` **(Type Conversions)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 55 instances
* *Amplified Cascading Flux:* 10 instances
* *Async & Concurrency (weighted view):* 338
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`
* *Risk/State:* State Mutation `state_mutation: 55`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* File & Network I/O `io: 27`, Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 63`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 1`, Test Assertions `test: 27`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.203
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` httpx, json, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpx-0.28.1/httpx/_urlparse.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.882)
- **Top Global Matches:** file_cluster_4: 5.882, file_cluster_6: 10.767, file_cluster_15: 10.828
- **Magnitude:** 371.0 | **LOC:** 528 | **CtrlFlow:** 31.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 35.789; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.4%), Complexity Load (formerly Cognitive Load) (65.3%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `urlparse` **(Many-Argument Workhorses)** (Impact: 86.3)
    * *Intent:* # Initial basic checks on allowable URLs. # --------------------------------------- # Hard limit the...
  * `validate_path` **(Compute Cores)** (Impact: 17.1)
    * *Intent:* """ Path validation rules that depend on if the URL contains a scheme or authority component. See ht...
  * `normalize_path` **(Compute Cores)** (Impact: 15.6)
    * *Intent:* """ Drop "." and ".." segments from a URL path. For example: normalize_path("/path/./to/somewhere/.....
  * `encode_host` **(Defensive Guards)** (Impact: 9.3)
  * `quote` **(Compute Cores)** (Impact: 8.5)
    * *Intent:* """ Use percent-encoding to quote a string, omitting existing '%xx' escape sequences. See: https://w...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 174
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 72`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 35.789
  * `Betweenness (structural):` 0.003261 | `Closeness (structural):` 0.332923
  * `Imports (Out-Degree: 1):` ._exceptions, __future__, idna, ipaddress, re, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `httpx-0.28.1/tests/client/test_redirects.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.8)
- **Top Global Matches:** file_cluster_12: 8.8, file_cluster_15: 9.23, file_cluster_11: 9.413
- **Magnitude:** 367.48 | **LOC:** 448 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 3.203; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.0%), Guard Balance (formerly Safety Score) (52.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (44.3%)
- **Documentation Coverage:** 90.625% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `redirects` **(Compute Cores)** (Impact: 40.7)
  * `cookie_sessions` **(Compute Cores)** (Impact: 10.0)
  * `test_redirect_cookie_behavior` **(Defensive Guards)** (Impact: 2.5)
  * `handle_request` **(Type Conversions)** (Impact: 1.9)
  * `test_next_request` **(Defensive Guards)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 45 instances
* *Async & Concurrency (weighted view):* 30
* *State Mutation (weighted view):* 204
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 114`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* File & Network I/O `io: 79`, Public / Exported Surface `api: 33`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 78`, Documentation Blocks `doc: 3`, Test Assertions `test: 39`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.203
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` httpx, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpx-0.28.1/tests/conftest.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.126)
- **Top Global Matches:** file_cluster_12: 8.126, file_cluster_15: 9.448, file_cluster_5: 9.632
- **Magnitude:** 350.02 | **LOC:** 288 | **CtrlFlow:** 8.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 3.203; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (63.9%), Guard Balance (formerly Safety Score) (63.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 95.4545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `app` **(Defensive Guards)** (Impact: 18.9)
  * `watch_restarts` **(Defensive Guards)** (Impact: 4.9)
  * `echo_body` **(Parameter Forwarders)** (Impact: 4.8)
  * `echo_binary` **(Parameter Forwarders)** (Impact: 4.8)
  * `clean_environ` **(I/O & Config Routines)** (Impact: 4.7)
    * *Intent:* """Keeps os.environ clean for every test without having to mock os.environ"""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 23 instances
* *Amplified Cascading Flux:* 21 instances
* *Async & Concurrency (weighted view):* 169
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 88`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 34`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 54`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Test Assertions `test: 8`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.203
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` asyncio, cryptography.hazmat.backends, cryptography.hazmat.primitives.serialization, httpx, json, os, pytest, tests.concurrency...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpx-0.28.1/httpx/_urls.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.288)
- **Top Global Matches:** file_cluster_5: 7.288, file_cluster_12: 9.248, file_cluster_7: 9.256
- **Magnitude:** 334.14 | **LOC:** 642 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **9**; blast radius 105.404; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.5%), Guard Balance (formerly Safety Score) (71.2%)
- **Documentation Coverage:** 37.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 33.9)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 26.4)
  * `__repr__` **(Compute Cores)** (Impact: 14.0)
  * `raw_path` **(Compute Cores)** (Impact: 5.0)
    * *Intent:* """ The complete URL path and query string as raw bytes. Used as the target when constructing HTTP r...
  * `multi_items` **(Generic / Templated Code)** (Impact: 4.9)
    * *Intent:* """ Return all items in the query params. Allow duplicate keys to occur. Usage: q = httpx.QueryParam...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 98
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 46`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 43`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 30`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 105.404
  * `Betweenness (structural):` 0.017173 | `Closeness (structural):` 0.507127
  * `Imports (Out-Degree: 3):` ._types, ._urlparse, ._utils, __future__, collections, idna, typing, urllib.parse...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `httpx-0.28.1/httpx/_main.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.694)
- **Top Global Matches:** file_cluster_12: 6.694, file_cluster_5: 8.278, file_cluster_15: 9.133
- **Magnitude:** 316.88 | **LOC:** 507 | **CtrlFlow:** 11.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 5.57; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Many-Argument Workhorses)** (Impact: 45.2)
  * `trace` **(Many-Argument Workhorses)** (Impact: 29.9)
  * `format_certificate` **(Defensive Guards)** (Impact: 14.9)
  * `format_request_headers` **(Compute Cores)** (Impact: 9.2)
  * `print_response` **(Defensive Guards)** (Impact: 7.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 42 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 145
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 61`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 14`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.57
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.27871
  * `Imports (Out-Degree: 4):` ._client, ._exceptions, ._models, ._status_codes, __future__, click, functools, httpcore...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `httpx-0.28.1/httpx/_decoders.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.858)
- **Top Global Matches:** file_cluster_12: 6.858, file_cluster_5: 8.104, file_cluster_15: 8.643
- **Magnitude:** 290.84 | **LOC:** 394 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 22.025; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (67.0%), Connectivity (formerly Api Exposure) (60.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 98.1132% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decode` **(Compute Cores)** (Impact: 15.7)
    * *Intent:* # See https://docs.python.org/3/library/stdtypes.html#str.splitlines NEWLINE_CHARS = "\n\r\x0b\x0c\x...
  * `decode` **(Compute Cores)** (Impact: 15.0)
  * `decode` **(Compute Cores)** (Impact: 15.0)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `decode` **(Defensive Guards)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 53`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 33`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.369601
  * `Imports (Out-Degree: 1):` ._exceptions, __future__, brotli, brotlicffi, codecs, io, typing, zlib...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `httpx-0.28.1/httpx/_auth.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.162)
- **Top Global Matches:** file_cluster_16: 7.162, file_cluster_0: 7.182, file_cluster_12: 8.378
- **Magnitude:** 287.44 | **LOC:** 349 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **12**; blast radius 33.168; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (91.6%), Debt Markers (formerly Tech Debt) (89.1%), Guard Balance (formerly Safety Score) (77.0%)
- **Documentation Coverage:** 92.5926% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `auth_flow` **(Stateful Encapsulated Methods)** (Impact: 15.4)
  * `_build_auth_header` **(Many-Argument Workhorses)** (Impact: 14.3)
  * `_parse_challenge` **(Stateful Encapsulated Methods)** (Impact: 10.4)
  * `_resolve_qop` **(Stateful Encapsulated Methods)** (Impact: 8.6)
  * `sync_auth_flow` **(Defensive Guards)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 42 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 153
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 69`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 33.168
  * `Betweenness (structural):` 0.000945 | `Closeness (structural):` 0.396481
  * `Imports (Out-Degree: 3):` ._exceptions, ._models, ._utils, __future__, base64, hashlib, netrc, os...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `httpx-0.28.1/httpx/_multipart.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.166)
- **Top Global Matches:** file_cluster_12: 7.166, file_cluster_5: 8.132, file_cluster_16: 8.64
- **Magnitude:** 261.94 | **LOC:** 301 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 25.447; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.6%), Complexity Load (formerly Cognitive Load) (53.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 89.1892% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 26.4)
  * `_iter_fields` **(Stateful Encapsulated Methods)** (Impact: 14.7)
  * `__init__` **(Defensive Guards)** (Impact: 10.7)
  * `get_multipart_boundary_from_content_type` **(Compute Cores)** (Impact: 9.1)
  * `render_headers` **(Stateful Encapsulated Methods)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 118
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 48`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.447
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.363441
  * `Imports (Out-Degree: 2):` ._types, ._utils, __future__, io, mimetypes, os, pathlib, re...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `httpx-0.28.1/tests/models/test_url.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 9.323)
- **Top Global Matches:** file_cluster_11: 9.323, file_cluster_15: 9.394, file_cluster_13: 9.54
- **Magnitude:** 260.52 | **LOC:** 864 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 3.203; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (20.4%), Connectivity (formerly Api Exposure) (12.6%), Complexity Load (formerly Cognitive Load) (8.1%)
- **Documentation Coverage:** 79.7101% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_url_join_rfc3986` **(Defensive Guards)** (Impact: 3.7)
    * *Intent:* """ URL joining tests, as-per reference examples in RFC 3986. https://tools.ietf.org/html/rfc3986#se...
  * `test_idna_url` **(Defensive Guards)** (Impact: 3.0)
  * `test_path_query_fragment` **(Defensive Guards)** (Impact: 2.7)
  * `test_url_set` **(Defensive Guards)** (Impact: 2.6)
    * *Intent:* """ Ensure that `httpx.URL` instances can be used in sets. """
  * `test_url_username_and_password` **(Defensive Guards)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 291`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 78`, Unreferenced Definitions `unreferenced_by_name: 69`
* *Architecture:* File & Network I/O `io: 82`, Public / Exported Surface `api: 70`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 184`, Documentation Blocks `doc: 14`, Test Assertions `test: 96`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.203
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` httpx, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpx-0.28.1/httpx/_config.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.995)
- **Top Global Matches:** file_cluster_12: 6.995, file_cluster_15: 7.694, file_cluster_0: 8.93
- **Magnitude:** 251.04 | **LOC:** 249 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **9**; blast radius 36.03; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.6%), Complexity Load (formerly Cognitive Load) (64.1%), Connectivity (formerly Api Exposure) (54.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 41.9)
  * `create_ssl_context` **(Many-Argument Workhorses)** (Impact: 30.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 10.9)
  * `__eq__` **(Defensive Guards)** (Impact: 9.1)
  * `__eq__` **(Defensive Guards)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 121
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 47`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 36.03
  * `Betweenness (structural):` 0.00063 | `Closeness (structural):` 0.407597
  * `Imports (Out-Degree: 3):` ._models, ._types, ._urls, __future__, certifi, os, ssl, typing...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `httpx-0.28.1/tests/client/test_client.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.384)
- **Top Global Matches:** file_cluster_15: 8.384, file_cluster_12: 8.422, file_cluster_11: 8.919
- **Magnitude:** 233.4 | **LOC:** 463 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 3.203; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (35.3%), Complexity Load (formerly Cognitive Load) (29.0%), Concurrency Surface (formerly Concurrency) (14.6%)
- **Documentation Coverage:** 97.8261% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_raise_for_status` **(Defensive Guards)** (Impact: 6.3)
  * `test_stream_iterator` **(Defensive Guards)** (Impact: 3.3)
  * `test_raw_iterator` **(Defensive Guards)** (Impact: 3.3)
  * `echo_raw_headers` **(Parameter Forwarders)** (Impact: 3.1)
  * `test_context_managed_transport_and_mount` **(Interface Declarations)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 88
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 203`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 76`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 33`
* *Architecture:* File & Network I/O `io: 49`, Public / Exported Surface `api: 45`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 76`, Documentation Blocks `doc: 1`, Test Assertions `test: 45`, Resource Cleanup (close/free/dispose) `cleanup: 36`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.203
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, chardet, datetime, httpx, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpx-0.28.1/httpx/_content.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.724)
- **Top Global Matches:** file_cluster_5: 6.724, file_cluster_12: 8.777, file_cluster_0: 10.665
- **Magnitude:** 223.06 | **LOC:** 241 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 22.939; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (78.0%), Guard Balance (formerly Safety Score) (71.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encode_request` **(Many-Argument Workhorses)** (Impact: 21.2)
  * `encode_content` **(Defensive Guards)** (Impact: 14.1)
  * `encode_response` **(Many-Argument Workhorses)** (Impact: 12.2)
  * `__iter__` **(Stateful Encapsulated Methods)** (Impact: 10.6)
  * `__aiter__` **(Stateful Encapsulated Methods)** (Impact: 10.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 20 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 45`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.939
  * `Betweenness (structural):` 0.001562 | `Closeness (structural):` 0.396481
  * `Imports (Out-Degree: 4):` ._exceptions, ._multipart, ._types, ._utils, __future__, inspect, json, typing...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `httpx-0.28.1/tests/test_decoders.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.692)
- **Top Global Matches:** file_cluster_11: 8.692, file_cluster_13: 8.841, file_cluster_0: 8.883
- **Magnitude:** 204.98 | **LOC:** 356 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 3.203; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.4%), Complexity Load (formerly Cognitive Load) (44.9%)
- **Documentation Coverage:** 92.5926% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_text_decoder_with_autodetect` **(Defensive Guards)** (Impact: 6.2)
  * `iterator` **(Generic / Templated Code)** (Impact: 2.2)
  * `test_zstd_multiframe` **(I/O & Config Routines)** (Impact: 2.0)
    * *Intent:* # test inspired by urllib3 test suite data = ( # Zstandard frame zstd.compress(b"foo") # skippable f...
  * `test_multi_with_identity` **(I/O & Config Routines)** (Impact: 2.0)
  * `test_streaming_text_decoder` **(Generic / Templated Code)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 40
* *State Mutation (weighted view):* 83
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 77`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* File & Network I/O `io: 37`, Public / Exported Surface `api: 27`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 2`, Test Assertions `test: 36`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.203
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, chardet, httpx, io, pytest, typing, zlib, zstandard
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpx-0.28.1/httpx/_transports/default.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.291)
- **Top Global Matches:** file_cluster_12: 7.291, file_cluster_0: 7.99, file_cluster_5: 8.201
- **Magnitude:** 187.38 | **LOC:** 407 | **CtrlFlow:** 6.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **14**; blast radius 5.603; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.8%), Concurrency Surface (formerly Concurrency) (86.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `map_httpcore_exceptions` **(Defensive Guards)** (Impact: 8.2)
  * `handle_request` **(Defensive Guards)** (Impact: 3.2)
  * `handle_async_request` **(Defensive Guards)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 17
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.603
  * `Betweenness (structural):` 0.008047 | `Closeness (structural):` 0.24592
  * `Imports (Out-Degree: 7):` .._config, .._exceptions, .._models, .._types, .._urls, .base, __future__, contextlib...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `httpx-0.28.1/tests/test_multipart.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.97)
- **Top Global Matches:** file_cluster_12: 6.97, file_cluster_7: 8.672, file_cluster_5: 8.889
- **Magnitude:** 186.54 | **LOC:** 470 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 3.203; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (10.4%)
- **Documentation Coverage:** 92.1569% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multipart_encode` **(Type Conversions)** (Impact: 3.5)
  * `test_multipart` **(Defensive Guards)** (Impact: 3.0)
  * `test_multipart_encode_non_seekable_filelike` **(I/O & Config Routines)** (Impact: 3.0)
    * *Intent:* """ Test that special readable but non-seekable filelike objects are supported. In this case uploads...
  * `test_multipart_encode_files_guesses_correct_content_type` **(Defensive Guards)** (Impact: 2.8)
  * `test_multipart_file_tuple_headers` **(Defensive Guards)** (Impact: 2.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 99`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* File & Network I/O `io: 47`, Public / Exported Surface `api: 27`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 2`, Test Assertions `test: 34`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.203
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, httpx, io, pytest, tempfile, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpx-0.28.1/httpx/_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.459)
- **Top Global Matches:** file_cluster_12: 7.459, file_cluster_5: 7.492, file_cluster_7: 8.312
- **Magnitude:** 173.36 | **LOC:** 243 | **CtrlFlow:** 30.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **8**; blast radius 77.52; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (73.0%), Guard Balance (formerly Safety Score) (72.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 73.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Compute Cores)** (Impact: 18.8)
  * `get_environment_proxies` **(I/O & Config Routines)** (Impact: 15.3)
    * *Intent:* """Gets proxy information from the environment"""
  * `matches` **(Compute Cores)** (Impact: 14.5)
  * `primitive_value_to_str` **(Type Conversions)** (Impact: 6.3)
    * *Intent:* """ Coerce a primitive data type into a string value. Note that we prefer JSON-style 'true'/'false' ...
  * `to_bytes` **(Defensive Guards)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 77.52
  * `Betweenness (structural):` 0.001111 | `Closeness (structural):` 0.411442
  * `Imports (Out-Degree: 2):` ._types, ._urls, __future__, ipaddress, os, re, typing, urllib.request
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `httpx-0.28.1/httpx/_transports/asgi.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.026)
- **Top Global Matches:** file_cluster_5: 7.026, file_cluster_7: 10.058, file_cluster_12: 10.137
- **Magnitude:** 163.32 | **LOC:** 188 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 4.695; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.9%), Guard Balance (formerly Safety Score) (73.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_async_request` **(Defensive Guards)** (Impact: 23.5)
  * `send` **(Defensive Guards)** (Impact: 9.5)
  * `__init__` **(Generic / Templated Code)** (Impact: 3.0)
  * `is_running_trio` **(Defensive Guards)** (Impact: 2.6)
  * `receive` **(Defensive Guards)** (Impact: 2.6)
    * *Intent:* # ASGI callables.
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 46
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.695
  * `Betweenness (structural):` 0.00063 | `Closeness (structural):` 0.198925
  * `Imports (Out-Degree: 3):` .._models, .._types, .base, __future__, asyncio, sniffio, trio, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `httpx-0.28.1/tests/models/test_requests.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.586)
- **Top Global Matches:** file_cluster_5: 8.586, file_cluster_12: 9.208, file_cluster_7: 11.003
- **Magnitude:** 159.36 | **LOC:** 242 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 3.203; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.2%), Guard Balance (formerly Safety Score) (32.4%)
- **Documentation Coverage:** 96.7213% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_aread_and_stream_data` **(Annotated & Test Methods)** (Impact: 2.5)
    * *Intent:* # Ensure a request may still be streamed if it has been read. # Needed for cases such as authenticat...
  * `test_ignore_transfer_encoding_header_if_content_length_exists` **(Defensive Guards)** (Impact: 1.8)
    * *Intent:* """ `Transfer-Encoding` should be ignored if `Content-Length` has been set explicitly. See https://g...
  * `test_request_async_streaming_content_picklable` **(Annotated & Test Methods)** (Impact: 1.8)
  * `test_request_generator_content_picklable` **(Annotated & Test Methods)** (Impact: 1.8)
  * `test_url` **(Defensive Guards)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 34
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 45`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* File & Network I/O `io: 32`, Public / Exported Surface `api: 31`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 1`, Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.203
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` httpx, pickle, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `httpx-0.28.1/tests/models/test_url.py` (PYTHON) | Magnitude: 260.52 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 480), Structural Keywords (return/def/void/export) (structural_boundaries: 291), Defensive Checks (assert/try/guards) (safety: 184), Test Assertions (test: 96)
- `httpx-0.28.1/tests/test_decoders.py` (PYTHON) | Magnitude: 204.98 | Delta: **0.149** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 212), Variable Declarations (core_var_decl: 108), snake_case Names (design_snake_case: 108), Structural Keywords (return/def/void/export) (structural_boundaries: 77)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `httpx-0.28.1/httpx/_utils.py` (PYTHON) | Magnitude: 173.36 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Branches & Conditionals (branch: 31), State Mutation (state_mutation: 26)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `httpx-0.28.1/tests/client/test_client.py` (PYTHON) | Magnitude: 233.4 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 274), Structural Keywords (return/def/void/export) (structural_boundaries: 203), Variable Declarations (core_var_decl: 78), snake_case Names (design_snake_case: 78)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `httpx-0.28.1/httpx/_auth.py` (PYTHON) | Magnitude: 287.44 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 193), State Mutation (state_mutation: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 64), Variable Declarations (core_var_decl: 52)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `httpx-0.28.1/httpx/_models.py` -> **Severity: 5.803** (Bridge: 0.058 * Flux: 100.0%)
- `httpx-0.28.1/httpx/_client.py` -> **Severity: 3.687** (Bridge: 0.0369 * Flux: 99.7957%)
- `httpx-0.28.1/httpx/__init__.py` -> **Severity: 3.602** (Bridge: 0.1136 * Flux: 31.7053%)
- `httpx-0.28.1/httpx/_urls.py` -> **Severity: 1.717** (Bridge: 0.0172 * Flux: 99.9998%)
- `httpx-0.28.1/httpx/_types.py` -> **Severity: 1.344** (Bridge: 0.0135 * Flux: 99.8309%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `httpx-0.28.1/httpx/_models.py` -> **Severity: 44.508** (Embedded: 0.6057 * Error Risk: 73.4781%)
- `httpx-0.28.1/httpx/__init__.py` -> **Severity: 39.816** (Embedded: 0.4977 * Error Risk: 80.0%)
- `httpx-0.28.1/httpx/_urls.py` -> **Severity: 36.1** (Embedded: 0.5071 * Error Risk: 71.1855%)
- `httpx-0.28.1/httpx/_types.py` -> **Severity: 35.79** (Embedded: 0.4543 * Error Risk: 78.7805%)
- `httpx-0.28.1/httpx/_status_codes.py` -> **Severity: 31.555** (Embedded: 0.4119 * Error Risk: 76.6124%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `httpx-0.28.1/httpx/_exceptions.py` -> **Severity: 9066.7** (Blast Radius: 90.667 * Doc Risk: 100.0%)
- `httpx-0.28.1/httpx/_types.py` -> **Severity: 8827.2** (Blast Radius: 117.696 * Doc Risk: 75.0%)
- `httpx-0.28.1/httpx/_models.py` -> **Severity: 8631.349** (Blast Radius: 163.488 * Doc Risk: 52.795%)
- `httpx-0.28.1/httpx/_utils.py` -> **Severity: 5684.797** (Blast Radius: 77.52 * Doc Risk: 73.3333%)
- `httpx-0.28.1/httpx/_urls.py` -> **Severity: 3981.931** (Blast Radius: 105.404 * Doc Risk: 37.7778%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 23 literal sites + 2 sites through wrappers = 25

- `print_request_headers` (function, debug_prints, primitive): 2 call sites in 1 files -- `httpx-0.28.1/httpx/_main.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3310 call pairs -- scoped 49.4%, unique 0.0%, ambiguous 7.3%, external 43.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 3310 | 49.4% | 0.0% | 7.3% | 43.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 54 source files by call graph, 0 headers by include count, 9 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `httpx-0.28.1/httpx/_models.py` | 28 (+9 possible) | 308 | 279 |
| `httpx-0.28.1/httpx/_urls.py` | 23 (+5 possible) | 160 | 267 |
| `httpx-0.28.1/httpx/_client.py` | 18 (+4 possible) | 201 | 213 |
| `httpx-0.28.1/httpx/_decoders.py` | 16 | 45 | 176 |
| `httpx-0.28.1/httpx/_utils.py` | 7 | 27 | 247 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 27 | 27 | 0 |
| httpcore | 4 | 4 | 0 |
| chardet | 3 | 3 | 0 |
| _typeshed | 2 | 3 | 0 |
| certifi | 2 | 2 | 0 |
| click | 2 | 2 | 0 |
| idna | 2 | 2 | 0 |
| sniffio | 2 | 2 | 0 |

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
