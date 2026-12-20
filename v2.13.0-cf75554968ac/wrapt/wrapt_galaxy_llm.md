# ARCHITECTURAL_BRIEF: wrapt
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
- **Scope:** 115 analyzed artifact(s), 11562 LOC.
- **Load-bearing artifact:** `wrapt-2.1.2/src/wrapt/__init__.py` -- 63 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `wrapt-2.1.2/README.md` -- pulls in 16 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `wrapt-2.1.2/src/wrapt/_wrappers.c` at magnitude 1957.16 (structural weight, not risk).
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
| Total Artifacts | 126 |
| Analyzed Artifacts (Scanned) | 115 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 11 |
| Total LOC | 11562 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 91.3% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3295 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4483 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.0975 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 79 | 8584 | 68.7% |
| PLAINTEXT | 34 | 0 | 29.6% |
| MARKDOWN | 1 | 0 | 0.9% |
| C | 1 | 2978 | 0.9% |

## 4.1 SOURCE ENCODINGS
All 115 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 37%, Parameter Forwarders Files 28%, Generic / Templated Code Files 17%, Encapsulated Accessors Files 8%, Large Core Modules (3) 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 80 | 69.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 35 | 30.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 11*

**Composition by Extension & Reason:**
- `no_extension`: 3x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.out`: 2x Excluded (Saturation: Line 2 exceeds 500 chars)
- `.rst`: 1x Excluded (Unsupported Extension: '.rst')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 84.1 | 16.1 | 3.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 94.1 | 57.3 | 56.8 | 80.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 2.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 7.2 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 11.4 | 8.8 | 5.6 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 6.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 13.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 57.9 | 1.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 73.5 | 90.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 105 | 17 | 1 | `wrapt-2.1.2/tests/core/test_object_proxy.py` |
| cleanup | 100 | 19 | 2 | `wrapt-2.1.2/tests/core/test_object_proxy.py` |
| guards | 840 | 42 | 19 | `wrapt-2.1.2/tests/core/test_object_proxy.py` |
| danger | 643 | 58 | 9 | `wrapt-2.1.2/src/wrapt/_wrappers.c` |
| concurrency | 48 | 12 | 1 | `wrapt-2.1.2/tests/core/test_auto_object_proxy.py` |
| connectivity | 1509 | 75 | 30 | `wrapt-2.1.2/tests/core/test_object_proxy.py` |
| io | 6 | 1 | 0 | `wrapt-2.1.2/tests/conftest.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 4 | 1 | 0 | `wrapt-2.1.2/tests/conftest.py` |
| time | 0 | 0 | 0 | - |
| serialization | 3 | 1 | 0 | `wrapt-2.1.2/tests/core/test_pickle.py` |
| regex | 26 | 2 | 0 | `wrapt-2.1.2/tests/core/test_object_proxy.py` |
| events | 0 | 0 | 0 | - |
| tests | 2164 | 34 | 46 | `wrapt-2.1.2/tests/core/test_object_proxy.py` |
| docs | 151 | 54 | 3 | `wrapt-2.1.2/tests/core/test_entry_points.py` |
| debt | 432 | 33 | 14 | `wrapt-2.1.2/tests/core/test_object_proxy.py` |
| mutation | 3890 | 77 | 70 | `wrapt-2.1.2/tests/core/test_object_proxy.py` |
| dead_code | 559 | 45 | 12 | `wrapt-2.1.2/tests/core/test_object_proxy.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 6 | 2 | 0 | `wrapt-2.1.2/src/wrapt/wrappers.py` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `wrapt-2.1.2/tests/conftest.py` (Hits: 6)
- `wrapt-2.1.2/MANIFEST.in` (Hits: 0)
- `wrapt-2.1.2/src/wrapt.egg-info/SOURCES.txt` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`wrapt-2.1.2/src/wrapt/__init__.py`) — 63 inbound connections
2. **patches.py** (`wrapt-2.1.2/src/wrapt/patches.py`) — 19 inbound connections
3. **__wrapt__.py** (`wrapt-2.1.2/src/wrapt/__wrapt__.py`) — 9 inbound connections
4. **decorators.py** (`wrapt-2.1.2/src/wrapt/decorators.py`) — 7 inbound connections
5. **proxies.py** (`wrapt-2.1.2/src/wrapt/proxies.py`) — 7 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **README.md** (`wrapt-2.1.2/README.md`) — 16 outbound dependencies
2. **conftest.py** (`wrapt-2.1.2/tests/conftest.py`) — 9 outbound dependencies
3. **test_entry_points.py** (`wrapt-2.1.2/tests/core/test_entry_points.py`) — 8 outbound dependencies
4. **test_object_proxy.py** (`wrapt-2.1.2/tests/core/test_object_proxy.py`) — 8 outbound dependencies
5. **test_post_import_hooks.py** (`wrapt-2.1.2/tests/core/test_post_import_hooks.py`) — 8 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `WraptFunctionWrapperBase_descr_get` **(Stateful Encapsulated Methods)** (@ `wrapt-2.1.2/src/wrapt/_wrappers.c`) -> Impact: **65.2** | LOC: 145
  * *Intent:* /* ------------------------------------------------------------------------- */
- `decorator` **(Many-Argument Workhorses)** (@ `wrapt-2.1.2/src/wrapt/decorators.py`) -> Impact: **62.2** | LOC: 261
  * *Intent:* # Decorator for creating other decorators. This decorator and the # wrappers which they use are designed to properly preserve any name # attributes, f...
- `WraptBoundFunctionWrapper_call` **(Many-Argument Workhorses)** (@ `wrapt-2.1.2/src/wrapt/_wrappers.c`) -> Impact: **60.1** | LOC: 203
  * *Intent:* /* ------------------------------------------------------------------------- */
- `WraptFunctionWrapper_init` **(Stateful Encapsulated Methods)** (@ `wrapt-2.1.2/src/wrapt/_wrappers.c`) -> Impact: **59.9** | LOC: 118
  * *Intent:* /* ------------------------------------------------------------------------- */
- `__wrapped_setattr_fixups__` **(Defensive Guards)** (@ `wrapt-2.1.2/src/wrapt/proxies.py`) -> Impact: **51.7** | LOC: 73
  * *Intent:* """Adjusts special dunder methods on the class as needed based on the wrapped object, when `__wrapped__` is changed. """
- `__new__` **(Many-Argument Workhorses)** (@ `wrapt-2.1.2/src/wrapt/proxies.py`) -> Impact: **50.8** | LOC: 56
  * *Intent:* """Injects special dunder methods into a dynamically created subclass as needed based on the wrapped object. """
- `WraptFunctionWrapperBase_call` **(Stateful Encapsulated Methods)** (@ `wrapt-2.1.2/src/wrapt/_wrappers.c`) -> Impact: **44.5** | LOC: 91
  * *Intent:* /* ------------------------------------------------------------------------- */
- `__new__` **(Compute Cores)** (@ `wrapt-2.1.2/src/wrapt/proxies.py`) -> Impact: **44.2** | LOC: 53
  * *Intent:* """Injects special dunder methods into a dynamically created subclass as needed based on the wrapped object. """
- `_wrapper` **(Many-Argument Workhorses)** (@ `wrapt-2.1.2/src/wrapt/decorators.py`) -> Impact: **39.7** | LOC: 167
  * *Intent:* # The wrapper has been provided so return the final decorator. # The decorator is itself one of our function wrappers so we # can determine when it is...
- `formatargspec` **(Many-Argument Workhorses)** (@ `wrapt-2.1.2/src/wrapt/arguments.py`) -> Impact: **39.6** | LOC: 44

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `wrapt-2.1.2/tests/core` | 36 | 5295.52 | 20.08% | 0.0% |
| `wrapt-2.1.2/src/wrapt` | 11 | 3967.44 | 44.41% | 17.03% |
| `wrapt-2.1.2/tests/mypy` | 60 | 603.18 | 0.12% | 0.0% |
| `wrapt-2.1.2/tests` | 1 | 123.86 | 26.26% | 0.0% |
| `wrapt-2.1.2` | 3 | 43.28 | 13.97% | 0.0% |
| `wrapt-2.1.2/src/wrapt.egg-info` | 4 | 5.48 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `wrapt-2.1.2/src/wrapt/__init__.pyi` -> **99.9876%** Exposure
- `wrapt-2.1.2/src/wrapt/wrappers.py` -> **46.029%** Exposure
- `wrapt-2.1.2/src/wrapt/patches.py` -> **12.6549%** Exposure
- `wrapt-2.1.2/src/wrapt/importer.py` -> **10.7052%** Exposure
- `wrapt-2.1.2/src/wrapt/decorators.py` -> **9.8475%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `wrapt-2.1.2/setup.py` -> **100.0%** Exposure
- `wrapt-2.1.2/src/wrapt/decorators.py` -> **100.0%** Exposure
- `wrapt-2.1.2/src/wrapt/importer.py` -> **100.0%** Exposure
- `wrapt-2.1.2/src/wrapt/arguments.py` -> **100.0%** Exposure
- `wrapt-2.1.2/src/wrapt/patches.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `wrapt-2.1.2/tests/core/test_object_proxy.py` -> **161** Orphaned Functions | **88** Duplicates
- `wrapt-2.1.2/tests/core/test_function_wrapper.py` -> **30** Orphaned Functions | **50** Duplicates
- `wrapt-2.1.2/tests/core/test_inplace_operators.py` -> **67** Orphaned Functions | **2** Duplicates
- `wrapt-2.1.2/tests/core/test_monkey_patching.py` -> **20** Orphaned Functions | **23** Duplicates
- `wrapt-2.1.2/tests/core/test_inner_classmethod.py` -> **20** Orphaned Functions | **22** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `251` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `wrapt-2.1.2/src/wrapt/_wrappers.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.667)
- **Top Global Matches:** file_cluster_12: 8.667, file_cluster_7: 9.479, file_cluster_5: 10.354
- **Magnitude:** 1957.16 | **LOC:** 4098 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 3.342; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WraptFunctionWrapperBase_descr_get` **(Stateful Encapsulated Methods)** (Impact: 65.2)
    * *Intent:* /* ------------------------------------------------------------------------- */
  * `WraptBoundFunctionWrapper_call` **(Many-Argument Workhorses)** (Impact: 60.1)
    * *Intent:* /* ------------------------------------------------------------------------- */
  * `WraptFunctionWrapper_init` **(Stateful Encapsulated Methods)** (Impact: 59.9)
    * *Intent:* /* ------------------------------------------------------------------------- */
  * `WraptFunctionWrapperBase_call` **(Stateful Encapsulated Methods)** (Impact: 44.5)
    * *Intent:* /* ------------------------------------------------------------------------- */
  * `WraptObjectProxy_raw_init` **(Stateful Encapsulated Methods)** (Impact: 30.1)
    * *Intent:* /* ------------------------------------------------------------------------- */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 216 instances
* *State Mutation (weighted view):* 655
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 471`, Structural Keywords (return/def/void/export) `structural_boundaries: 366`, Calls & Signatures With Arguments `args: 149`, Function Declarations `func_start: 114`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 155`, State Mutation `state_mutation: 223`, Commented-Out Code `dead_code: 13`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Python.h, structmember.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wrapt-2.1.2/tests/core/test_object_proxy.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.325)
- **Top Global Matches:** file_cluster_12: 8.325, file_cluster_7: 10.422, file_cluster_5: 10.756
- **Magnitude:** 1551.26 | **LOC:** 2694 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 3.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.5%), Complexity Load (formerly Cognitive Load) (42.5%), Concurrency Surface (formerly Concurrency) (26.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_class_properties` **(Annotated & Test Methods)** (Impact: 3.9)
  * `test_attribute_lookup_value_exception` **(Annotated & Test Methods)** (Impact: 3.8)
  * `test_class_object_qualname` **(Defensive Guards)** (Impact: 3.4)
    * *Intent:* # Test preservation of class __qualname__ attribute. target = objects.Target wrapper = wrapt.ObjectP...
  * `test_function_object_qualname` **(Defensive Guards)** (Impact: 3.4)
    * *Intent:* # Test preservation of function __qualname__ attribute. target = objects.target wrapper = wrapt.Obje...
  * `test_iteration` **(Compute Cores)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 6 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 22
* *State Mutation (weighted view):* 537
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 613`, Calls & Signatures With Arguments `args: 295`, Function Declarations `func_start: 295`, Class / Struct Declarations `class_start: 98`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 50`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 525`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 88`, Unreferenced Definitions `unreferenced_by_name: 161`
* *Architecture:* Public / Exported Surface `api: 356`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 153`, Test Assertions `test: 614`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` asyncio, decimal, fractions, re, sys, types, unittest, wrapt
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wrapt-2.1.2/src/wrapt/wrappers.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.492)
- **Top Global Matches:** file_cluster_12: 6.492, file_cluster_15: 8.371, file_cluster_16: 8.922
- **Magnitude:** 649.58 | **LOC:** 985 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 58.143; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.1%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.3%)
- **Documentation Coverage:** 94.5946% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 34.9)
    * *Intent:* """ Initialize the `FunctionWrapper` with the `wrapped` callable, the `wrapper` function, and an opt...
  * `__call__` **(Many-Argument Workhorses)** (Impact: 26.0)
  * `__setattr__` **(Defensive Guards)** (Impact: 18.2)
  * `__get__` **(Many-Argument Workhorses)** (Impact: 17.8)
    * *Intent:* # This method is actually doing double duty for both unbound and bound # derived wrapper classes. It...
  * `__call__` **(Stateful Encapsulated Methods)** (Impact: 15.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 277`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 118`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 57`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 100`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 58.143
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.213077
  * `Imports (Out-Degree: 0):` inspect, operator, sys
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `wrapt-2.1.2/tests/core/test_inplace_operators.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.164)
- **Top Global Matches:** file_cluster_15: 7.164, file_cluster_13: 7.388, file_cluster_11: 8.124
- **Magnitude:** 444.0 | **LOC:** 825 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 3.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.5%), Complexity Load (formerly Cognitive Load) (40.4%), Connectivity (formerly Api Exposure) (12.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_inplace_matmul` **(Parameter Forwarders)** (Impact: 4.3)
  * `test_inplace_matmul_immutable` **(Parameter Forwarders)** (Impact: 4.3)
  * `__eq__` **(Defensive Guards)** (Impact: 3.7)
  * `__eq__` **(Defensive Guards)** (Impact: 3.7)
  * `test_inplace_add_integer` **(Annotated & Test Methods)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 208
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 159`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 202`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 67`
* *Architecture:* Public / Exported Surface `api: 71`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 313`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` unittest, wrapt
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wrapt-2.1.2/src/wrapt/proxies.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.831)
- **Top Global Matches:** file_cluster_4: 7.831, file_cluster_6: 7.876, file_cluster_12: 14.626
- **Magnitude:** 369.14 | **LOC:** 352 | **CtrlFlow:** 46.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **4**; blast radius 36.793; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 32.3529% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__wrapped_setattr_fixups__` **(Defensive Guards)** (Impact: 51.7)
    * *Intent:* """Adjusts special dunder methods on the class as needed based on the wrapped object, when `__wrappe...
  * `__new__` **(Many-Argument Workhorses)** (Impact: 50.8)
    * *Intent:* """Injects special dunder methods into a dynamically created subclass as needed based on the wrapped...
  * `__new__` **(Compute Cores)** (Impact: 44.2)
    * *Intent:* """Injects special dunder methods into a dynamically created subclass as needed based on the wrapped...
  * `lazy_import` **(Stateful Encapsulated Methods)** (Impact: 13.2)
    * *Intent:* """Lazily imports the module `name`, returning a `LazyObjectProxy` which will import the module when...
  * `__init__` **(Parameter Forwarders)** (Impact: 4.5)
    * *Intent:* """Initialize the object proxy with wrapped object as `None` but due to presence of special `__wrapp...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 52 instances
* *State Mutation (weighted view):* 157
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 53`
* *Architecture:* Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 36.793
  * `Betweenness (structural):` 0.002193 | `Closeness (structural):` 0.304973
  * `Imports (Out-Degree: 3):` .__wrapt__, .decorators, collections.abc, types
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `wrapt-2.1.2/tests/core/test_function_wrapper.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.148)
- **Top Global Matches:** file_cluster_12: 8.148, file_cluster_13: 8.794, file_cluster_11: 9.719
- **Magnitude:** 356.96 | **LOC:** 599 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 3.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.7%), Connectivity (formerly Api Exposure) (12.1%), Complexity Load (formerly Cognitive Load) (7.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_boolean_dynamic_guard_on_decorator` **(Annotated & Test Methods)** (Impact: 3.1)
  * `test_guard_on_instancemethod` **(Annotated & Test Methods)** (Impact: 3.1)
  * `test_re_bind_after_none` **(Defensive Guards)** (Impact: 3.1)
  * `test_double_binding` **(Defensive Guards)** (Impact: 3.0)
  * `test_function_guard_on_decorator` **(Annotated & Test Methods)** (Impact: 2.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 192`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 58`, Duplicated Logic `duplicate_logic: 50`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Public / Exported Surface `api: 102`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Test Assertions `test: 117`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` unittest, wrapt
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wrapt-2.1.2/tests/core/test_monkey_patching.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.3)
- **Top Global Matches:** file_cluster_7: 7.3, file_cluster_12: 7.952, file_cluster_5: 9.28
- **Magnitude:** 339.62 | **LOC:** 572 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 3.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (20.8%), Connectivity (formerly Api Exposure) (13.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_patch_function_module_name_enabled_callable` **(Annotated & Test Methods)** (Impact: 3.1)
  * `test_transient_function_wrapper_instance_method` **(Annotated & Test Methods)** (Impact: 2.9)
  * `test_function_wrapper_instance_method` **(Annotated & Test Methods)** (Impact: 2.8)
  * `__call__` **(Parameter Forwarders)** (Impact: 2.8)
  * `__call__` **(Annotated & Test Methods)** (Impact: 2.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 118`, Duplicated Logic `duplicate_logic: 23`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 71`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 123`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` sys, unittest, wrapt
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wrapt-2.1.2/src/wrapt/decorators.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.044)
- **Top Global Matches:** file_cluster_12: 8.044, file_cluster_16: 9.213, file_cluster_13: 9.825
- **Magnitude:** 289.6 | **LOC:** 523 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **6**; blast radius 45.086; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.6%), Guard Balance (formerly Safety Score) (68.4%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decorator` **(Many-Argument Workhorses)** (Impact: 62.2)
    * *Intent:* # Decorator for creating other decorators. This decorator and the # wrappers which they use are desi...
  * `_wrapper` **(Many-Argument Workhorses)** (Impact: 39.7)
    * *Intent:* # The wrapper has been provided so return the final decorator. # The decorator is itself one of our ...
  * `_build` **(Many-Argument Workhorses)** (Impact: 17.6)
    * *Intent:* # Helper function for creating wrapper of the appropriate # time when we need it down below.
  * `synchronized` **(Stateful Encapsulated Methods)** (Impact: 13.7)
    * *Intent:* # Decorator for implementing thread synchronization. It can be used as a # decorator, in which case ...
  * `_synchronized_lock` **(Stateful Encapsulated Methods)** (Impact: 5.8)
    * *Intent:* # Following only apply when the lock is being created automatically # based on the context of what w...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 21 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 33`, Commented-Out Code `dead_code: 17`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 3`, Locks & Synchronization `sync_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 45.086
  * `Betweenness (structural):` 0.006877 | `Closeness (structural):` 0.307283
  * `Imports (Out-Degree: 3):` .__wrapt__, .arguments, functools, inspect, sys, threading
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `wrapt-2.1.2/tests/core/test_instancemethod.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.98)
- **Top Global Matches:** file_cluster_12: 7.98, file_cluster_13: 9.127, file_cluster_16: 9.418
- **Magnitude:** 242.16 | **LOC:** 459 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 3.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.8%), Complexity Load (formerly Cognitive Load) (28.1%), Connectivity (formerly Api Exposure) (9.0%)
- **Documentation Coverage:** 92.5926% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_class_object_qualname` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* # Test preservation of instance method __qualname__ attribute. try: __qualname__ = OldClass1o.origin...
  * `test_instance_object_qualname` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* # Test preservation of instance method __qualname__ attribute. try: __qualname__ = OldClass1o().orig...
  * `test_class_object_qualname` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* # Test preservation of instance method __qualname__ attribute. try: __qualname__ = NewClass1o.origin...
  * `test_instance_object_qualname` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* # Test preservation of instance method __qualname__ attribute. try: __qualname__ = NewClass1o().orig...
  * `test_class_call_function_nested` **(Encapsulated Accessors)** (Impact: 2.9)
    * *Intent:* # Test calling instancemethod via class and passing in the class # instance directly. _args = (1, 2)...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 44`, Duplicated Logic `duplicate_logic: 32`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 53`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 4`, Test Assertions `test: 111`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` inspect, types, unittest, wrapt
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wrapt-2.1.2/src/wrapt/importer.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.619)
- **Top Global Matches:** file_cluster_12: 6.619, file_cluster_16: 8.799, file_cluster_15: 9.109
- **Magnitude:** 196.74 | **LOC:** 333 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 33.242; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.5%), Concurrency Surface (formerly Concurrency) (69.1%)
- **Documentation Coverage:** 79.5455% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_spec` **(Many-Argument Workhorses)** (Impact: 13.2)
    * *Intent:* # Since Python 3.4, you are meant to implement find_spec() method # instead of find_module() and sin...
  * `find_module` **(Many-Argument Workhorses)** (Impact: 11.9)
    * *Intent:* # If the module being imported is not one we have registered # post import hooks for, we can return ...
  * `register_post_import_hook` **(Many-Argument Workhorses)** (Impact: 10.8)
    * *Intent:* """ Register a post import hook for the target module `name`. The `hook` function will be called onc...
  * `_self_set_loader` **(Stateful Encapsulated Methods)** (Impact: 8.2)
    * *Intent:* # Set module's loader to self.__wrapped__ unless it's already set to # something else. Import machin...
  * `__init__` **(Defensive Guards)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 26 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 34`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 5`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 33.242
  * `Betweenness (structural):` 0.001417 | `Closeness (structural):` 0.298246
  * `Imports (Out-Degree: 2):` .__wrapt__, importlib.metadata, importlib.util, sys, threading, typing
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `wrapt-2.1.2/tests/core/test_decorators.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.9)
- **Top Global Matches:** file_cluster_13: 6.9, file_cluster_11: 8.089, file_cluster_15: 8.128
- **Magnitude:** 191.28 | **LOC:** 344 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 3.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (20.4%), Connectivity (formerly Api Exposure) (10.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_call_semantics_for_assorted_decorator_use_cases` **(Annotated & Test Methods)** (Impact: 4.6)
  * `test_decorated_function_as_instance_attribute` **(C Struct Operations)** (Impact: 3.5)
  * `test_decorated_function_as_class_attribute` **(Annotated & Test Methods)** (Impact: 3.4)
  * `test_call_semantics_for_assorted_wrapped_descriptor_use_cases` **(Annotated & Test Methods)** (Impact: 3.3)
  * `test_decorated_builtin_as_class_attribute` **(Annotated & Test Methods)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* State Mutation `state_mutation: 57`, Duplicated Logic `duplicate_logic: 17`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` operator, unittest, wrapt
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wrapt-2.1.2/src/wrapt/__init__.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 10.685)
- **Top Global Matches:** file_cluster_14: 10.685, file_cluster_5: 11.525, file_cluster_7: 12.947
- **Magnitude:** 182.82 | **LOC:** 389 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **4**; blast radius 55.848; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (87.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wrap_object` **(Generic / Templated Code)** (Impact: 2.8)
  * `wrap_object_attribute` **(Generic / Templated Code)** (Impact: 2.8)
    * *Intent:* # wrap_object_attribute()
  * `__init__` **(Generic / Templated Code)** (Impact: 2.5)
  * `__exit__` **(Generic / Templated Code)** (Impact: 2.5)
  * `__init__` **(Generic / Templated Code)** (Impact: 2.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 113`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 88`, State Mutation `state_mutation: 15`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 55.848
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.230736
  * `Imports (Out-Degree: 0):` inspect, sys, types, typing
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `wrapt-2.1.2/tests/core/test_inner_classmethod.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.582)
- **Top Global Matches:** file_cluster_12: 8.582, file_cluster_13: 8.767, file_cluster_16: 8.937
- **Magnitude:** 171.18 | **LOC:** 331 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 3.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.2%), Complexity Load (formerly Cognitive Load) (27.1%), Connectivity (formerly Api Exposure) (7.7%)
- **Documentation Coverage:** 94.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_class_object_qualname` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* # Test preservation of instance method __qualname__ attribute. try: __qualname__ = Original.original...
  * `test_instance_object_qualname` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* # Test preservation of instance method __qualname__ attribute. try: __qualname__ = Original().origin...
  * `test_class_call_function_nested_decorators` **(Encapsulated Accessors)** (Impact: 2.8)
    * *Intent:* # Test calling classmethod. _args = (1, 2) _kwargs = {"one": 1, "two": 2} @wrapt.decorator def _deco...
  * `test_instance_call_function_nested_decorators` **(Encapsulated Accessors)** (Impact: 2.8)
    * *Intent:* # Test calling classmethod via class instance. _args = (1, 2) _kwargs = {"one": 1, "two": 2} @wrapt....
  * `test_class_call_function` **(Encapsulated Accessors)** (Impact: 2.7)
    * *Intent:* # Test calling classmethod. _args = (1, 2) _kwargs = {"one": 1, "two": 2} @wrapt.decorator def _deco...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 35`, Duplicated Logic `duplicate_logic: 22`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 2`, Test Assertions `test: 68`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` inspect, types, unittest, wrapt
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wrapt-2.1.2/src/wrapt/patches.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.508)
- **Top Global Matches:** file_cluster_12: 6.508, file_cluster_16: 8.403, file_cluster_15: 8.816
- **Magnitude:** 169.16 | **LOC:** 240 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **3**; blast radius 53.599; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 53.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolve_path` **(Many-Argument Workhorses)** (Impact: 16.4)
    * *Intent:* # Helper functions for applying wrappers to existing functions. """ Resolves the dotted path supplie...
  * `lookup_attribute` **(Compute Cores)** (Impact: 10.8)
    * *Intent:* # We can't just always use getattr() because in doing # that on a class it will cause binding to occ...
  * `_wrapper` **(Stateful Encapsulated Methods)** (Impact: 9.9)
  * `_wrapper` **(Stateful Encapsulated Methods)** (Impact: 9.4)
  * `transient_function_wrapper` **(Stateful Encapsulated Methods)** (Impact: 8.6)
    * *Intent:* """Creates a decorator that patches a target function with a wrapper function, but only for the dura...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 28`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 53.599
  * `Betweenness (structural):` 0.001346 | `Closeness (structural):` 0.335218
  * `Imports (Out-Degree: 1):` .__wrapt__, inspect, sys
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `wrapt-2.1.2/tests/core/test_synchronized_lock.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.941)
- **Top Global Matches:** file_cluster_13: 7.941, file_cluster_15: 8.229, file_cluster_11: 9.293
- **Magnitude:** 151.06 | **LOC:** 311 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 3.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (50.0%), Connectivity (formerly Api Exposure) (10.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_synchronized_outer_classmethod` **(Compute Cores)** (Impact: 14.7)
    * *Intent:* # Prior to Python 3.9 this isn't detected as a class method # call, as the classmethod decorator doe...
  * `test_synchronized_instancemethod` **(I/O & Config Routines)** (Impact: 4.6)
  * `test_synchronized_inner_classmethod` **(Defensive Guards)** (Impact: 4.0)
  * `test_synchronized_type_new_style` **(Defensive Guards)** (Impact: 4.0)
  * `test_synchronized_type_old_style` **(Defensive Guards)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 74
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 50`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 66`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` compat, unittest, wrapt
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wrapt-2.1.2/tests/core/test_entry_points.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.46)
- **Top Global Matches:** file_cluster_12: 7.46, file_cluster_7: 7.68, file_cluster_5: 9.568
- **Magnitude:** 143.42 | **LOC:** 252 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 3.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (79.8%), Guard Balance (formerly Safety Score) (58.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (22.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_threading_safety_with_entry_points` **(Defensive Guards)** (Impact: 5.9)
    * *Intent:* """Test that entry point discovery is thread-safe"""
  * `setup_method` **(Parameter Forwarders)** (Impact: 3.1)
    * *Intent:* """Clean up modules and hooks before each test"""
  * `test_discover_post_import_hooks_python38_style` **(Defensive Guards)** (Impact: 3.1)
    * *Intent:* """Test entry point discovery using Python 3.8-3.9 style entry_points()"""
  * `test_multiple_entry_points_same_group` **(Defensive Guards)** (Impact: 3.0)
    * *Intent:* """Test multiple entry points in the same group"""
  * `test_entry_point_with_different_target_modules` **(Defensive Guards)** (Impact: 3.0)
    * *Intent:* """Test entry points targeting different modules"""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 58`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 10`, Test Assertions `test: 32`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` importlib.metadata, pytest, sys, this, threading, unittest.mock, wrapt, wrapt.importer
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wrapt-2.1.2/tests/core/test_inner_staticmethod.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.376)
- **Top Global Matches:** file_cluster_12: 8.376, file_cluster_13: 8.887, file_cluster_16: 9.181
- **Magnitude:** 141.54 | **LOC:** 279 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 3.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.8%), Complexity Load (formerly Cognitive Load) (27.3%), Connectivity (formerly Api Exposure) (7.9%)
- **Documentation Coverage:** 93.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_class_object_qualname` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* # Test preservation of instance method __qualname__ attribute. try: __qualname__ = Original.original...
  * `test_instance_object_qualname` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* # Test preservation of instance method __qualname__ attribute. try: __qualname__ = Original().origin...
  * `test_class_call_function_nested_decorator` **(Encapsulated Accessors)** (Impact: 2.8)
    * *Intent:* # Test calling staticmethod. _args = (1, 2) _kwargs = {"one": 1, "two": 2} @wrapt.decorator def _dec...
  * `test_instance_call_function_nested_decorator` **(Encapsulated Accessors)** (Impact: 2.8)
    * *Intent:* # Test calling staticmethod via class instance. _args = (1, 2) _kwargs = {"one": 1, "two": 2} @wrapt...
  * `test_class_call_function` **(Encapsulated Accessors)** (Impact: 2.7)
    * *Intent:* # Test calling staticmethod. _args = (1, 2) _kwargs = {"one": 1, "two": 2} @wrapt.decorator def _dec...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 27`, Duplicated Logic `duplicate_logic: 18`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 2`, Test Assertions `test: 58`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` inspect, types, unittest, wrapt
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wrapt-2.1.2/tests/core/test_weak_function_proxy.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.654)
- **Top Global Matches:** file_cluster_12: 7.654, file_cluster_7: 7.866, file_cluster_5: 9.556
- **Magnitude:** 136.26 | **LOC:** 222 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 3.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (13.9%), Connectivity (formerly Api Exposure) (13.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_instancemethod_delete_function` **(Parameter Forwarders)** (Impact: 2.7)
  * `test_instancemethod_delete_function_and_instance` **(Parameter Forwarders)** (Impact: 2.7)
  * `test_classmethod` **(Annotated & Test Methods)** (Impact: 2.7)
  * `test_instancemethod_delete_instance` **(Parameter Forwarders)** (Impact: 2.6)
  * `test_staticmethod` **(Annotated & Test Methods)** (Impact: 2.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 36`, Duplicated Logic `duplicate_logic: 14`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 45`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` gc, unittest, wrapt
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wrapt-2.1.2/tests/core/test_auto_object_proxy.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.609)
- **Top Global Matches:** file_cluster_12: 7.609, file_cluster_15: 7.979, file_cluster_11: 8.113
- **Magnitude:** 134.24 | **LOC:** 185 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 3.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.6%), Guard Balance (formerly Safety Score) (25.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_descriptor` **(Defensive Guards)** (Impact: 5.2)
  * `test_aiter` **(Defensive Guards)** (Impact: 4.4)
  * `__get__` **(Defensive Guards)** (Impact: 4.3)
  * `test_next` **(C Struct Operations)** (Impact: 2.5)
  * `test_await` **(Defensive Guards)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 34
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 25`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Test Assertions `test: 47`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` asyncio, operator, unittest, wrapt
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wrapt-2.1.2/tests/core/test_adapter_py3.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.657)
- **Top Global Matches:** file_cluster_13: 7.657, file_cluster_16: 8.206, file_cluster_15: 9.149
- **Magnitude:** 131.2 | **LOC:** 261 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 3.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (32.2%), Connectivity (formerly Api Exposure) (6.6%)
- **Documentation Coverage:** 89.4737% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_dynamic_adapter_classmethod` **(C Struct Operations)** (Impact: 3.7)
  * `test_dynamic_adapter_instancemethod` **(C Struct Operations)** (Impact: 3.6)
  * `test_dynamic_adapter_function` **(Encapsulated Accessors)** (Impact: 3.2)
  * `_adapter1` **(Encapsulated Accessors)** (Impact: 2.7)
  * `_adapter2` **(Encapsulated Accessors)** (Impact: 2.7)
    * *Intent:* # Can't use a function signature with adapter factory which has # annotations which reference a non ...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 28`, Duplicated Logic `duplicate_logic: 17`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`, Test Assertions `test: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` inspect, types, typing, unittest, wrapt
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wrapt-2.1.2/tests/core/test_update_attributes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.009)
- **Top Global Matches:** file_cluster_13: 7.009, file_cluster_11: 7.102, file_cluster_15: 7.848
- **Magnitude:** 130.06 | **LOC:** 238 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 3.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.6%), Connectivity (formerly Api Exposure) (13.3%), Complexity Load (formerly Cognitive Load) (7.5%)
- **Documentation Coverage:** 94.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_update_qualname_modified_on_original` **(Parameter Forwarders)** (Impact: 2.5)
  * `test_delete_qualname_modified_on_original` **(Parameter Forwarders)** (Impact: 2.4)
  * `test_delete_annotations_modified_on_original` **(Parameter Forwarders)** (Impact: 2.4)
  * `passthru_decorator` **(Annotated & Test Methods)** (Impact: 2.3)
  * `wrapper` **(Parameter Forwarders)** (Impact: 2.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 26`, Duplicated Logic `duplicate_logic: 21`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`, Test Assertions `test: 54`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` unittest, wrapt
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wrapt-2.1.2/tests/core/test_adapter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.885)
- **Top Global Matches:** file_cluster_13: 8.885, file_cluster_16: 8.894, file_cluster_12: 9.193
- **Magnitude:** 125.76 | **LOC:** 232 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 3.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.6%), Complexity Load (formerly Cognitive Load) (42.0%), Connectivity (formerly Api Exposure) (7.5%)
- **Documentation Coverage:** 94.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_object_qualname` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* # Test preservation of function __qualname__ attribute. try: __qualname__ = function1o.__qualname__ ...
  * `test_dynamic_adapter_classmethod` **(C Struct Operations)** (Impact: 3.3)
  * `test_dynamic_adapter_instancemethod` **(C Struct Operations)** (Impact: 3.2)
  * `test_dynamic_adapter_function` **(Encapsulated Accessors)** (Impact: 2.8)
  * `_adapter` **(Encapsulated Accessors)** (Impact: 2.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 2 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 24`, Duplicated Logic `duplicate_logic: 16`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`, Test Assertions `test: 35`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` inspect, types, unittest, wrapt
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wrapt-2.1.2/tests/conftest.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.298)
- **Top Global Matches:** file_cluster_15: 7.298, file_cluster_12: 7.512, file_cluster_9: 9.023
- **Magnitude:** 123.86 | **LOC:** 186 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 3.342; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (66.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (26.3%), Connectivity (formerly Api Exposure) (8.0%)
- **Documentation Coverage:** 72.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pytest_pycollect_makemodule` **(Compute Cores)** (Impact: 15.0)
  * `pytest_collect_file` **(Defensive Guards)** (Impact: 11.5)
    * *Intent:* """ Hook that allows adding our MypyPairCollector when pytest collects files. We attach the collecto...
  * `collect` **(Compute Cores)** (Impact: 9.7)
    * *Intent:* # Only run this custom collection on Python 3.10+ if version < (3, 10): return # Skip mypy tests if ...
  * `construct_dummy` **(Defensive Guards)** (Impact: 5.5)
  * `run_custom_action` **(Compute Cores)** (Impact: 4.4)
    * *Intent:* # ----------------------------- # Custom mypy_*.py + .out tests # ----------------------------- """ ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 25`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 11`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 3`, Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` os, pathlib, platform, pytest, pytest.collect, re, subprocess, sys...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wrapt-2.1.2/tests/core/test_outer_classmethod.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.805)
- **Top Global Matches:** file_cluster_12: 7.805, file_cluster_13: 9.497, file_cluster_16: 9.664
- **Magnitude:** 111.1 | **LOC:** 207 | **CtrlFlow:** 6.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 3.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.6%), Complexity Load (formerly Cognitive Load) (32.6%), Connectivity (formerly Api Exposure) (9.2%)
- **Documentation Coverage:** 90.4762% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_decorator` **(Stateful Encapsulated Methods)** (Impact: 7.4)
  * `_decorator` **(Stateful Encapsulated Methods)** (Impact: 7.4)
  * `test_class_call_function` **(Stateful Encapsulated Methods)** (Impact: 6.4)
    * *Intent:* # Test calling classmethod. Prior to Python 3.9, the instance # and class passed to the wrapper will...
  * `test_instance_call_function` **(Stateful Encapsulated Methods)** (Impact: 6.3)
    * *Intent:* # Test calling classmethod via class instance. Prior to Python # 3.9, the instance and class passed ...
  * `test_class_object_qualname` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* # Test preservation of instance method __qualname__ attribute. try: __qualname__ = Original.original...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 15`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 2`, Test Assertions `test: 46`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` compat, inspect, types, unittest, wrapt
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wrapt-2.1.2/tests/core/test_post_import_hooks.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.748)
- **Top Global Matches:** file_cluster_7: 7.748, file_cluster_12: 8.639, file_cluster_5: 9.601
- **Magnitude:** 108.84 | **LOC:** 183 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 3.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (56.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (29.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_import_deadlock_3` **(Annotated & Test Methods)** (Impact: 2.9)
    * *Intent:* # This tries to verify that we haven't created a deadlock situation when # code executed from a post...
  * `test_before_and_after_import` **(Annotated & Test Methods)** (Impact: 2.6)
  * `test_import_deadlock_1` **(Annotated & Test Methods)** (Impact: 2.5)
    * *Intent:* # This tries to verify that we haven't created a deadlock situation when # code executed from a post...
  * `test_import_deadlock_2` **(Annotated & Test Methods)** (Impact: 2.5)
    * *Intent:* # This tries to verify that we haven't created a deadlock situation when # code executed from a post...
  * `test_remove_from_sys_modules` **(Annotated & Test Methods)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Async & Concurrency (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 18`, Duplicated Logic `duplicate_logic: 9`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 25`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 16`
* *Defense:* Test Assertions `test: 35`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.342
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` importlib.machinery, sys, this, threading, unittest, wrapt, wrapt.importer, wsgiref
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `wrapt-2.1.2/tests/core/test_callable_object_proxy.py` (PYTHON) | Magnitude: 49.32 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Test Assertions (test: 15), Public / Exported Surface (api: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `wrapt-2.1.2/tests/core/test_adapter.py` (PYTHON) | Magnitude: 125.76 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 117), Structural Keywords (return/def/void/export) (structural_boundaries: 68), Test Assertions (test: 35), Calls & Signatures With Arguments (args: 33)
- `wrapt-2.1.2/tests/core/test_update_attributes.py` (PYTHON) | Magnitude: 130.06 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 142), Structural Keywords (return/def/void/export) (structural_boundaries: 63), Test Assertions (test: 54), Public / Exported Surface (api: 37)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `wrapt-2.1.2/src/wrapt/proxies.py` (PYTHON) | Magnitude: 369.14 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 168), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Branches & Conditionals (branch: 64), State Mutation (state_mutation: 53)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `wrapt-2.1.2/tests/mypy/mypy_weak_function_proxy_t1.py` (PYTHON) | Magnitude: 9.02 | Delta: **0.167** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 6), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `wrapt-2.1.2/src/wrapt/__init__.py` -> **Severity: 1.588** (Bridge: 0.038 * Flux: 41.7989%)
- `wrapt-2.1.2/src/wrapt/__wrapt__.py` -> **Severity: 0.716** (Bridge: 0.0075 * Flux: 96.0834%)
- `wrapt-2.1.2/src/wrapt/decorators.py` -> **Severity: 0.688** (Bridge: 0.0069 * Flux: 100.0%)
- `wrapt-2.1.2/src/wrapt/proxies.py` -> **Severity: 0.219** (Bridge: 0.0022 * Flux: 100.0%)
- `wrapt-2.1.2/src/wrapt/importer.py` -> **Severity: 0.142** (Bridge: 0.0014 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `wrapt-2.1.2/src/wrapt/__init__.py` -> **Severity: 28.779** (Embedded: 0.5556 * Error Risk: 51.7941%)
- `wrapt-2.1.2/src/wrapt/patches.py` -> **Severity: 25.033** (Embedded: 0.3352 * Error Risk: 74.6774%)
- `wrapt-2.1.2/src/wrapt/proxies.py` -> **Severity: 24.28** (Embedded: 0.305 * Error Risk: 79.6136%)
- `wrapt-2.1.2/src/wrapt/importer.py` -> **Severity: 21.332** (Embedded: 0.2982 * Error Risk: 71.5257%)
- `wrapt-2.1.2/src/wrapt/decorators.py` -> **Severity: 21.026** (Embedded: 0.3073 * Error Risk: 68.4242%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `wrapt-2.1.2/src/wrapt/__init__.pyi` -> **Severity: 5584.8** (Blast Radius: 55.848 * Doc Risk: 100.0%)
- `wrapt-2.1.2/src/wrapt/wrappers.py` -> **Severity: 5500.014** (Blast Radius: 58.143 * Doc Risk: 94.5946%)
- `wrapt-2.1.2/src/wrapt/decorators.py` -> **Severity: 3864.515** (Blast Radius: 45.086 * Doc Risk: 85.7143%)
- `wrapt-2.1.2/src/wrapt/patches.py` -> **Severity: 2858.612** (Blast Radius: 53.599 * Doc Risk: 53.3333%)
- `wrapt-2.1.2/src/wrapt/importer.py` -> **Severity: 2644.252** (Blast Radius: 33.242 * Doc Risk: 79.5455%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3271 call pairs -- scoped 24.8%, unique 0.0%, ambiguous 3.2%, external 72.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 2812 | 25.5% | 0.0% | 3.8% | 70.7% |
| c | 459 | 20.3% | 0.0% | 0.0% | 79.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 74 source files by call graph, 0 headers by include count, 41 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `wrapt-2.1.2/src/wrapt/arguments.py` | 3 | 3 | 3 |
| `wrapt-2.1.2/src/wrapt/wrappers.py` | 2 (+2 possible) | 2 | 6 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 2 | 3 | 0 |
| _py_abc | 1 | 1 | 0 |
| setuptools | 1 | 1 | 0 |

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
