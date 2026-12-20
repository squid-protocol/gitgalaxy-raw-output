# ARCHITECTURAL_BRIEF: jaraco-functools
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
- **Scope:** 12 analyzed artifact(s), 629 LOC.
- **Load-bearing artifact:** `jaraco_functools-4.4.0/jaraco/functools/__init__.py` -- 3 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `jaraco_functools-4.4.0/test_functools.py` -- pulls in 13 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `jaraco_functools-4.4.0/jaraco/functools/__init__.py` at magnitude 260.32 (structural weight, not risk).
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
| Total Artifacts | 31 |
| Analyzed Artifacts (Scanned) | 12 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 19 |
| Total LOC | 629 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 38.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.0 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.0 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 5 | 519 | 41.7% |
| PLAINTEXT | 4 | 0 | 33.3% |
| YAML | 2 | 110 | 16.7% |
| MARKDOWN | 1 | 0 | 8.3% |

## 4.1 SOURCE ENCODINGS
All 12 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 58%, Declarative / Non-Code 8%, Generic / Templated Code Files 8%, Interface Declarations Files 8%, Large Core Modules (2) 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 7 | 58.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 5 | 41.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 19*

**Composition by Extension & Reason:**
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.rst`: 4x Excluded (Unsupported Extension: '.rst')
- `.ini`: 3x Excluded (Unsupported Extension: '.ini')
- `.toml`: 3x Excluded (Unsupported Extension: '.toml')
- `.yaml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 45.3 | 14.7 | 8.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 50.5 | 56.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 47.8 | 37.8 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 24.2 | 2.3 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 71.1 | 21.6 | 5.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 69.3 | 99.2 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 47.7 | 48.8 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 9 | 3 | 2 | `jaraco_functools-4.4.0/docs/conf.py` |
| cleanup | 6 | 2 | 1 | `jaraco_functools-4.4.0/test_functools.py` |
| guards | 49 | 4 | 14 | `jaraco_functools-4.4.0/test_functools.py` |
| danger | 21 | 5 | 2 | `jaraco_functools-4.4.0/jaraco/functools/__init__.pyi` |
| concurrency | 4 | 3 | 1 | `jaraco_functools-4.4.0/jaraco/functools/__init__.pyi` |
| connectivity | 105 | 4 | 33 | `jaraco_functools-4.4.0/jaraco/functools/__init__.py` |
| io | 3 | 1 | 0 | `jaraco_functools-4.4.0/.github/workflows/main.yml` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 6 | 2 | 2 | `jaraco_functools-4.4.0/test_functools.py` |
| serialization | 0 | 0 | 0 | - |
| regex | 1 | 1 | 0 | `jaraco_functools-4.4.0/conftest.py` |
| events | 0 | 0 | 0 | - |
| tests | 40 | 1 | 0 | `jaraco_functools-4.4.0/test_functools.py` |
| docs | 36 | 4 | 8 | `jaraco_functools-4.4.0/jaraco/functools/__init__.py` |
| debt | 8 | 4 | 2 | `jaraco_functools-4.4.0/.github/workflows/main.yml` |
| mutation | 204 | 6 | 67 | `jaraco_functools-4.4.0/test_functools.py` |
| dead_code | 22 | 2 | 1 | `jaraco_functools-4.4.0/test_functools.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `jaraco_functools-4.4.0/.github/workflows/main.yml` (Hits: 3)
- `jaraco_functools-4.4.0/.github/FUNDING.yml` (Hits: 0)
- `jaraco_functools-4.4.0/SECURITY.md` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`jaraco_functools-4.4.0/jaraco/functools/__init__.py`) — 3 inbound connections
2. **FUNDING.yml** (`jaraco_functools-4.4.0/.github/FUNDING.yml`) — 0 inbound connections
3. **main.yml** (`jaraco_functools-4.4.0/.github/workflows/main.yml`) — 0 inbound connections
4. **SECURITY.md** (`jaraco_functools-4.4.0/SECURITY.md`) — 0 inbound connections
5. **conftest.py** (`jaraco_functools-4.4.0/conftest.py`) — 0 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_functools.py** (`jaraco_functools-4.4.0/test_functools.py`) — 13 outbound dependencies
2. **__init__.py** (`jaraco_functools-4.4.0/jaraco/functools/__init__.py`) — 11 outbound dependencies
3. **__init__.pyi** (`jaraco_functools-4.4.0/jaraco/functools/__init__.pyi`) — 5 outbound dependencies
4. **main.yml** (`jaraco_functools-4.4.0/.github/workflows/main.yml`) — 3 outbound dependencies
5. **conftest.py** (`jaraco_functools-4.4.0/conftest.py`) — 3 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_special_method_cache` **(Stateful Encapsulated Methods)** (@ `jaraco_functools-4.4.0/jaraco/functools/__init__.py`) -> Impact: **8.4** | LOC: 29
  * *Intent:* """ Because Python treats special methods differently, it's not possible to use instance attributes to implement the cached methods. Instead, install ...
- `retry_call` **(Defensive Guards)** (@ `jaraco_functools-4.4.0/jaraco/functools/__init__.py`) -> Impact: **7.5** | LOC: 15
  * *Intent:* """ Given a callable func, trap the indicated exceptions for up to 'retries' times, invoking cleanup on the exception. On the final attempt, allow any...
- `method_cache` **(Many-Argument Workhorses)** (@ `jaraco_functools-4.4.0/jaraco/functools/__init__.py`) -> Impact: **7.4** | LOC: 79
  * *Intent:* """ Wrap lru_cache to support storing the cache data in the object instances. Abstracts the common paradigm where the method explicitly saves an under...
- `assign_params` **(Compute Cores)** (@ `jaraco_functools-4.4.0/jaraco/functools/__init__.py`) -> Impact: **6.7** | LOC: 30
  * *Intent:* """ Assign parameters from namespace where func solicits. >>> def func(x, y=3): ... print(x, y) >>> assigned = assign_params(func, dict(x=2, z=4)) >>>...
- `proxy` **(Compute Cores)** (@ `jaraco_functools-4.4.0/jaraco/functools/__init__.py`) -> Impact: **6.4** | LOC: 8
- `attempt` **(Generic / Templated Code)** (@ `jaraco_functools-4.4.0/test_functools.py`) -> Impact: **5.5** | LOC: 6
- `test_function_throttled` **(Defensive Guards)** (@ `jaraco_functools-4.4.0/test_functools.py`) -> Impact: **5.4** | LOC: 23
  * *Intent:* """ Ensure the throttler actually throttles calls. """
- `once` **(Compute Cores)** (@ `jaraco_functools-4.4.0/jaraco/functools/__init__.py`) -> Impact: **4.8** | LOC: 40
  * *Intent:* """ Decorate func so it's only ever called the first time. This decorator can ensure that an expensive or non-idempotent function will not be expensiv...
- `bypass_when` **(Parameter Forwarders)** (@ `jaraco_functools-4.4.0/jaraco/functools/__init__.py`) -> Impact: **4.7** | LOC: 24
  * *Intent:* """ Decorate a function to return its parameter when ``check``. >>> bypassed = [] # False >>> @bypass_when(bypassed) ... def double(x): ... return x *...
- `__init__` **(Type Conversions)** (@ `jaraco_functools-4.4.0/jaraco/functools/__init__.py`) -> Impact: **4.3** | LOC: 6

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Generic / Templated Code**: generic / type-parameterized (templated) function
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Parameter Forwarders**: thin, many-argument glue that forwards to other code
  * **Stateful Encapsulated Methods**: n/a
  * **Type Conversions**: cast- and conversion-heavy function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `jaraco_functools-4.4.0/jaraco/functools` | 2 | 349.04 | 22.65% | 48.91% |
| `jaraco_functools-4.4.0` | 3 | 156.34 | 16.41% | 45.92% |
| `jaraco_functools-4.4.0/docs` | 1 | 29.9 | 0.0% | 0.0% |
| `jaraco_functools-4.4.0/.github/workflows` | 1 | 14.28 | 8.54% | 98.76% |
| `jaraco_functools-4.4.0/.github` | 1 | 10.52 | 0.0% | 0.0% |
| `jaraco_functools-4.4.0/jaraco.functools.egg-info` | 4 | 4.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `jaraco_functools-4.4.0/test_functools.py` -> **99.9998%** Exposure
- `jaraco_functools-4.4.0/.github/workflows/main.yml` -> **98.7639%** Exposure
- `jaraco_functools-4.4.0/jaraco/functools/__init__.pyi` -> **88.1269%** Exposure
- `jaraco_functools-4.4.0/conftest.py` -> **37.7541%** Exposure
- `jaraco_functools-4.4.0/jaraco/functools/__init__.py` -> **9.6985%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `jaraco_functools-4.4.0/jaraco/functools/__init__.py` -> **99.9982%** Exposure
- `jaraco_functools-4.4.0/docs/conf.py` -> **99.9849%** Exposure
- `jaraco_functools-4.4.0/test_functools.py` -> **99.9831%** Exposure
- `jaraco_functools-4.4.0/conftest.py` -> **99.1837%** Exposure
- `jaraco_functools-4.4.0/jaraco/functools/__init__.pyi` -> **69.9148%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `jaraco_functools-4.4.0/test_functools.py` -> **21** Orphaned Functions | **2** Duplicates
- `jaraco_functools-4.4.0/.github/workflows/main.yml` -> **0** Orphaned Functions | **3** Duplicates
- `jaraco_functools-4.4.0/jaraco/functools/__init__.pyi` -> **0** Orphaned Functions | **2** Duplicates
- `jaraco_functools-4.4.0/conftest.py` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `36` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `jaraco_functools-4.4.0/jaraco/functools/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.727)
- **Top Global Matches:** file_cluster_15: 7.727, file_cluster_12: 7.788, file_cluster_13: 8.202
- **Magnitude:** 260.32 | **LOC:** 723 | **CtrlFlow:** 7.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 243.986; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (71.1%), Guard Balance (formerly Safety Score) (60.0%)
- **Documentation Coverage:** 49.5238% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_special_method_cache` **(Stateful Encapsulated Methods)** (Impact: 8.4)
    * *Intent:* """ Because Python treats special methods differently, it's not possible to use instance attributes ...
  * `retry_call` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* """ Given a callable func, trap the indicated exceptions for up to 'retries' times, invoking cleanup...
  * `method_cache` **(Many-Argument Workhorses)** (Impact: 7.4)
    * *Intent:* """ Wrap lru_cache to support storing the cache data in the object instances. Abstracts the common p...
  * `assign_params` **(Compute Cores)** (Impact: 6.7)
    * *Intent:* """ Assign parameters from namespace where func solicits. >>> def func(x, y=3): ... print(x, y) >>> ...
  * `proxy` **(Compute Cores)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 15 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 62
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 32`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 26`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 243.986
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.272727
  * `Imports (Out-Degree: 0):` __future__, collections.abc, functools, inspect, itertools, more_itertools, operator, time...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `jaraco_functools-4.4.0/test_functools.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.777)
- **Top Global Matches:** file_cluster_13: 7.777, file_cluster_12: 8.414, file_cluster_15: 8.523
- **Magnitude:** 139.32 | **LOC:** 250 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 68.729; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.1%)
- **Documentation Coverage:** 48.7578% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `attempt` **(Generic / Templated Code)** (Impact: 5.5)
  * `test_function_throttled` **(Defensive Guards)** (Impact: 5.4)
    * *Intent:* """ Ensure the throttler actually throttles calls. """
  * `test_special_methods` **(Annotated & Test Methods)** (Impact: 2.8)
    * *Intent:* """ Test method_cache with __getitem__ and __getattr__. """
  * `test_deepcopy` **(Annotated & Test Methods)** (Impact: 2.3)
    * *Intent:* """ A deepcopy of an object with a method cache should still succeed. """
  * `test_non_data_property` **(Annotated & Test Methods)** (Impact: 2.2)
    * *Intent:* """ A non-data property also does not work because the property gets replaced with a method. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 36`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 8`, Test Assertions `test: 35`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 68.729
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, copy, functools, itertools, jaraco.classes, jaraco.functools, os, platform...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jaraco_functools-4.4.0/jaraco/functools/__init__.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.699)
- **Top Global Matches:** file_cluster_5: 8.699, file_cluster_7: 12.089, file_cluster_14: 12.736
- **Magnitude:** 88.72 | **LOC:** 124 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 68.729; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (88.1%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (69.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compose` **(Generic / Templated Code)** (Impact: 2.6)
  * `retry_call` **(Generic / Templated Code)** (Impact: 2.5)
  * `compose` **(Generic / Templated Code)** (Impact: 2.3)
  * `retry` **(Generic / Templated Code)** (Impact: 2.2)
  * `invoke` **(Generic / Templated Code)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 9`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 5`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 68.729
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` collections.abc, functools, operator, typing, typing_extensions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jaraco_functools-4.4.0/docs/conf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.258)
- **Top Global Matches:** file_cluster_12: 6.258, file_cluster_7: 7.214, file_cluster_2: 7.304
- **Magnitude:** 29.9 | **LOC:** 63 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 68.729; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 14`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 68.729
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jaraco_functools-4.4.0/conftest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.359)
- **Top Global Matches:** file_cluster_11: 5.359, file_cluster_15: 7.004, file_cluster_2: 7.177
- **Magnitude:** 16.02 | **LOC:** 25 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 68.729; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Guard Balance (formerly Safety Score) (56.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 35.58% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `patch_for_issue_12` **(I/O & Config Routines)** (Impact: 3.7)
    * *Intent:* """ Issue #12 revealed that Python 3.7.3 had a subtle change in the C implementation of functools th...
  * `pytest_configure` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 68.729
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` jaraco.functools, re, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jaraco_functools-4.4.0/.github/workflows/main.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.576)
- **Top Global Matches:** file_cluster_11: 5.576, file_cluster_2: 6.02, file_cluster_15: 6.816
- **Magnitude:** 14.28 | **LOC:** 132 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 68.729; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.8%), Guard Balance (formerly Safety Score) (53.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (15.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Install build dependencies` **(I/O & Config Routines)** (Impact: 3.4)
  * `Run` **(Interface Declarations)** (Impact: 1.2)
  * `Install tox` **(I/O & Config Routines)** (Impact: 1.1)
  * `Run` **(I/O & Config Routines)** (Impact: 1.1)
  * `Install tox` **(I/O & Config Routines)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 2`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 68.729
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` checkout@v4, setup-python@v5, v1
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jaraco_functools-4.4.0/.github/FUNDING.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 10.52 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 68.729
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jaraco_functools-4.4.0/SECURITY.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 4 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 68.729
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jaraco_functools-4.4.0/jaraco.functools.egg-info/SOURCES.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 29 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 68.729
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jaraco_functools-4.4.0/jaraco.functools.egg-info/dependency_links.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 68.729
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jaraco_functools-4.4.0/jaraco.functools.egg-info/requires.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 32 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 68.729
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jaraco_functools-4.4.0/jaraco.functools.egg-info/top_level.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 68.729
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `jaraco_functools-4.4.0/jaraco/functools/__init__.py` (PYTHON) | Magnitude: 260.32 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 143), Structural Keywords (return/def/void/export) (structural_boundaries: 112), Calls & Signatures With Arguments (args: 52), Function Declarations (func_start: 48)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `jaraco_functools-4.4.0/jaraco/functools/__init__.py` -> **Severity: 16.366** (Embedded: 0.2727 * Error Risk: 60.0086%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `jaraco_functools-4.4.0/jaraco/functools/__init__.py` -> **Severity: 12083.114** (Blast Radius: 243.986 * Doc Risk: 49.5238%)
- `jaraco_functools-4.4.0/jaraco/functools/__init__.pyi` -> **Severity: 6872.9** (Blast Radius: 68.729 * Doc Risk: 100.0%)
- `jaraco_functools-4.4.0/test_functools.py` -> **Severity: 3351.075** (Blast Radius: 68.729 * Doc Risk: 48.7578%)
- `jaraco_functools-4.4.0/conftest.py` -> **Severity: 2445.378** (Blast Radius: 68.729 * Doc Risk: 35.58%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 149 call pairs -- scoped 30.2%, unique 0.0%, ambiguous 0.0%, external 69.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 149 | 30.2% | 0.0% | 0.0% | 69.8% |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| more_itertools | 1 | 1 | 0 |
| pytest | 1 | 1 | 0 |
| typing_extensions | 1 | 1 | 0 |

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
