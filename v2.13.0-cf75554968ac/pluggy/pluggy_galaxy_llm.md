# ARCHITECTURAL_BRIEF: pluggy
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
- **Scope:** 48 analyzed artifact(s), 3579 LOC.
- **Load-bearing artifact:** `pluggy-1.6.0/src/pluggy/_hooks.py` -- 15 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pluggy-1.6.0/src/pluggy/_manager.py` -- pulls in 11 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pluggy-1.6.0/testing/test_pluginmanager.py` at magnitude 471.04 (structural weight, not risk).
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
| Analyzed Artifacts (Scanned) | 48 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 22 |
| Total LOC | 3579 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 68.6% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.1788 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0664 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.7703 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 30 | 3378 | 62.5% |
| PLAINTEXT | 6 | 0 | 12.5% |
| SHELL | 6 | 58 | 12.5% |
| YAML | 4 | 143 | 8.3% |
| MARKDOWN | 2 | 0 | 4.2% |

## 4.1 SOURCE ENCODINGS
All 48 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 35%, Declarative / Non-Code 25%, Large Core Modules (2) 12%, Large Core Modules (3) 10%, Parameter Forwarders Files 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 40 | 83.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 8 | 16.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 22*

**Composition by Extension & Reason:**
- `.rst`: 9x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 66.6 | 14.6 | 5.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 40.4 | 50.5 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 97.5 | 4.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.8 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 51.9 | 11.2 | 8.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 21.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 45.7 | 36.7 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 46 | 13 | 2 | `pluggy-1.6.0/testing/test_multicall.py` |
| cleanup | 74 | 17 | 3 | `pluggy-1.6.0/testing/test_multicall.py` |
| guards | 434 | 23 | 26 | `pluggy-1.6.0/testing/test_pluginmanager.py` |
| danger | 176 | 19 | 7 | `pluggy-1.6.0/testing/test_multicall.py` |
| concurrency | 80 | 9 | 2 | `pluggy-1.6.0/testing/test_multicall.py` |
| connectivity | 578 | 28 | 32 | `pluggy-1.6.0/testing/test_pluginmanager.py` |
| io | 5 | 2 | 0 | `pluggy-1.6.0/.github/workflows/main.yml` |
| crypto | 0 | 0 | 0 | - |
| ipc | 2 | 2 | 0 | `pluggy-1.6.0/scripts/release.py` |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 3 | 2 | 0 | `pluggy-1.6.0/src/pluggy/_callers.py` |
| tests | 189 | 14 | 6 | `pluggy-1.6.0/testing/test_pluginmanager.py` |
| docs | 103 | 19 | 5 | `pluggy-1.6.0/src/pluggy/_manager.py` |
| debt | 105 | 14 | 5 | `pluggy-1.6.0/testing/test_pluginmanager.py` |
| mutation | 1006 | 30 | 48 | `pluggy-1.6.0/src/pluggy/_hooks.py` |
| dead_code | 129 | 15 | 7 | `pluggy-1.6.0/testing/test_pluginmanager.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pluggy-1.6.0/.github/workflows/main.yml` (Hits: 4)
- `pluggy-1.6.0/scripts/towncrier-draft-to-file.py` (Hits: 1)
- `pluggy-1.6.0/.github/FUNDING.yml` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **_hooks.py** (`pluggy-1.6.0/src/pluggy/_hooks.py`) — 15 inbound connections
2. **__init__.py** (`pluggy-1.6.0/src/pluggy/__init__.py`) — 13 inbound connections
3. **_manager.py** (`pluggy-1.6.0/src/pluggy/_manager.py`) — 11 inbound connections
4. **_result.py** (`pluggy-1.6.0/src/pluggy/_result.py`) — 7 inbound connections
5. **_callers.py** (`pluggy-1.6.0/src/pluggy/_callers.py`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **_manager.py** (`pluggy-1.6.0/src/pluggy/_manager.py`) — 11 outbound dependencies
2. **_hooks.py** (`pluggy-1.6.0/src/pluggy/_hooks.py`) — 8 outbound dependencies
3. **_callers.py** (`pluggy-1.6.0/src/pluggy/_callers.py`) — 7 outbound dependencies
4. **test_multicall.py** (`pluggy-1.6.0/testing/test_multicall.py`) — 6 outbound dependencies
5. **conf.py** (`pluggy-1.6.0/docs/conf.py`) — 5 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_multicall` **(Many-Argument Workhorses)** (@ `pluggy-1.6.0/src/pluggy/_callers.py`) -> Impact: **51.7** | LOC: 94
- `_verify_hook` **(Many-Argument Workhorses)** (@ `pluggy-1.6.0/src/pluggy/_manager.py`) -> Impact: **30.4** | LOC: 47
- `varnames` **(Defensive Guards)** (@ `pluggy-1.6.0/src/pluggy/_hooks.py`) -> Impact: **27.2** | LOC: 63
  * *Intent:* """Return tuple of positional and keywrord argument names for a function, method, class or callable. In case of a class, its ``__init__`` method is co...
- `_add_hookimpl` **(Stateful Encapsulated Methods)** (@ `pluggy-1.6.0/src/pluggy/_hooks.py`) -> Impact: **23.7** | LOC: 23
  * *Intent:* """Add an implementation to the callback chain."""
- `register` **(Many-Argument Workhorses)** (@ `pluggy-1.6.0/src/pluggy/_manager.py`) -> Impact: **22.5** | LOC: 50
  * *Intent:* """Register a plugin and return its name. :param name: The name under which to register the plugin. If not specified, a name is generated using :func:...
- `load_setuptools_entrypoints` **(Many-Argument Workhorses)** (@ `pluggy-1.6.0/src/pluggy/_manager.py`) -> Impact: **17.4** | LOC: 29
  * *Intent:* """Load modules from querying the specified setuptools ``group``. :param group: Entry point group to load plugins. :param name: If given, loads only p...
- `__call__` **(Many-Argument Workhorses)** (@ `pluggy-1.6.0/src/pluggy/_hooks.py`) -> Impact: **15.8** | LOC: 51
- `call_extra` **(Many-Argument Workhorses)** (@ `pluggy-1.6.0/src/pluggy/_hooks.py`) -> Impact: **15.7** | LOC: 33
- `unregister` **(Defensive Guards)** (@ `pluggy-1.6.0/src/pluggy/_manager.py`) -> Impact: **15.6** | LOC: 31
- `add_hookspecs` **(Compute Cores)** (@ `pluggy-1.6.0/src/pluggy/_manager.py`) -> Impact: **13.4** | LOC: 25
  * *Intent:* """Add new hook specifications defined in the given ``module_or_class``. Functions are recognized as hook specifications if they have been decorated w...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pluggy-1.6.0/testing` | 11 | 1566.6 | 10.66% | 0.0% |
| `pluggy-1.6.0/src/pluggy` | 8 | 1042.94 | 36.71% | 11.8% |
| `pluggy-1.6.0/docs/examples/eggsample/eggsample` | 4 | 56.9 | 13.38% | 0.0% |
| `pluggy-1.6.0/docs` | 2 | 54.1 | 21.36% | 48.77% |
| `pluggy-1.6.0/scripts` | 2 | 44.06 | 15.4% | 0.0% |
| `pluggy-1.6.0/docs/examples/eggsample-spam` | 2 | 29.36 | 4.56% | 0.0% |
| `pluggy-1.6.0/downstream` | 7 | 29.26 | 4.73% | 0.0% |
| `pluggy-1.6.0/.github` | 2 | 24.16 | 0.0% | 0.0% |
| `pluggy-1.6.0/docs/examples` | 1 | 16.64 | 0.0% | 0.0% |
| `pluggy-1.6.0` | 3 | 15.12 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pluggy-1.6.0/docs/conf.py` -> **97.5313%** Exposure
- `pluggy-1.6.0/src/pluggy/_hooks.py` -> **61.7505%** Exposure
- `pluggy-1.6.0/src/pluggy/_callers.py` -> **20.947%** Exposure
- `pluggy-1.6.0/src/pluggy/_manager.py` -> **11.704%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pluggy-1.6.0/src/pluggy/_result.py` -> **100.0%** Exposure
- `pluggy-1.6.0/src/pluggy/_tracing.py` -> **100.0%** Exposure
- `pluggy-1.6.0/docs/conf.py` -> **99.9997%** Exposure
- `pluggy-1.6.0/src/pluggy/_callers.py` -> **99.9995%** Exposure
- `pluggy-1.6.0/src/pluggy/_version.py` -> **99.997%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pluggy-1.6.0/testing/test_pluginmanager.py` -> **36** Orphaned Functions | **32** Duplicates
- `pluggy-1.6.0/testing/test_hookcaller.py` -> **23** Orphaned Functions | **22** Duplicates
- `pluggy-1.6.0/testing/test_invocations.py` -> **13** Orphaned Functions | **15** Duplicates
- `pluggy-1.6.0/testing/test_multicall.py` -> **21** Orphaned Functions | **6** Duplicates
- `pluggy-1.6.0/testing/test_details.py` -> **12** Orphaned Functions | **4** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `95` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pluggy-1.6.0/testing/test_pluginmanager.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.795)
- **Top Global Matches:** file_cluster_12: 7.795, file_cluster_7: 8.955, file_cluster_5: 9.205
- **Magnitude:** 471.04 | **LOC:** 817 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 12.151; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.1%), Complexity Load (formerly Cognitive Load) (15.3%), Connectivity (formerly Api Exposure) (14.8%)
- **Documentation Coverage:** 96.7742% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_with_result_memorized` **(Defensive Guards)** (Impact: 10.7)
    * *Intent:* """Verify that ``HookCaller._maybe_apply_history()` correctly applies the ``result_callback`` functi...
  * `test_register_while_calling` **(Defensive Guards)** (Impact: 10.6)
  * `test_get_hookimpls` **(Annotated & Test Methods)** (Impact: 4.3)
  * `test_subset_hook_caller` **(Defensive Guards)** (Impact: 3.9)
  * `__getattr__` **(Parameter Forwarders)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 333`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 63`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 87`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 32`, Unreferenced Definitions `unreferenced_by_name: 36`
* *Architecture:* Public / Exported Surface `api: 148`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 105`, Documentation Blocks `doc: 5`, Test Assertions `test: 51`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.151
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` importlib.metadata, pluggy, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pluggy-1.6.0/src/pluggy/_hooks.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.802)
- **Top Global Matches:** file_cluster_5: 6.802, file_cluster_12: 8.461, file_cluster_7: 10.127
- **Magnitude:** 374.36 | **LOC:** 715 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **8**; blast radius 99.248; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.8%), Debt Markers (formerly Tech Debt) (61.8%)
- **Documentation Coverage:** 69.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `varnames` **(Defensive Guards)** (Impact: 27.2)
    * *Intent:* """Return tuple of positional and keywrord argument names for a function, method, class or callable....
  * `_add_hookimpl` **(Stateful Encapsulated Methods)** (Impact: 23.7)
    * *Intent:* """Add an implementation to the callback chain."""
  * `__call__` **(Many-Argument Workhorses)** (Impact: 15.8)
  * `call_extra` **(Many-Argument Workhorses)** (Impact: 15.7)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 63`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 22`, Immutability (const/readonly/final) `immutability_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 99.248
  * `Betweenness (structural):` 0.002197 | `Closeness (structural):` 0.33395
  * `Imports (Out-Degree: 1):` ._result, __future__, collections.abc, inspect, sys, types, typing, warnings
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `pluggy-1.6.0/src/pluggy/_manager.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.336)
- **Top Global Matches:** file_cluster_5: 6.336, file_cluster_12: 8.627, file_cluster_7: 9.928
- **Magnitude:** 332.66 | **LOC:** 524 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **11**; blast radius 57.52; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.3%), Connectivity (formerly Api Exposure) (51.9%)
- **Documentation Coverage:** 43.1818% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_verify_hook` **(Many-Argument Workhorses)** (Impact: 30.4)
  * `register` **(Many-Argument Workhorses)** (Impact: 22.5)
    * *Intent:* """Register a plugin and return its name. :param name: The name under which to register the plugin. ...
  * `load_setuptools_entrypoints` **(Many-Argument Workhorses)** (Impact: 17.4)
    * *Intent:* """Load modules from querying the specified setuptools ``group``. :param group: Entry point group to...
  * `unregister` **(Defensive Guards)** (Impact: 15.6)
  * `add_hookspecs` **(Compute Cores)** (Impact: 13.4)
    * *Intent:* """Add new hook specifications defined in the given ``module_or_class``. Functions are recognized as...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 129`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 39`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 25`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 57.52
  * `Betweenness (structural):` 0.016921 | `Closeness (structural):` 0.245957
  * `Imports (Out-Degree: 4):` ._callers, ._hooks, ._result, ._tracing, __future__, collections.abc, importlib.metadata, inspect...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `pluggy-1.6.0/testing/test_hookcaller.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.131)
- **Top Global Matches:** file_cluster_12: 8.131, file_cluster_13: 8.373, file_cluster_5: 9.447
- **Magnitude:** 259.2 | **LOC:** 514 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 12.151; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.1%), Connectivity (formerly Api Exposure) (14.4%), Complexity Load (formerly Cognitive Load) (4.8%)
- **Documentation Coverage:** 92.4528% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_adding_wrappers_complex` **(Defensive Guards)** (Impact: 6.6)
  * `test_hookimpl` **(Defensive Guards)** (Impact: 5.6)
  * `test_call_extra_hook_order` **(Annotated & Test Methods)** (Impact: 5.2)
    * *Intent:* """Ensure that call_extra is calling hooks in the right order."""
  * `__call__` **(Generic / Templated Code)** (Impact: 3.4)
  * `test_adding_wrappers_ordering` **(Annotated & Test Methods)** (Impact: 3.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 196`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 26`, Duplicated Logic `duplicate_logic: 22`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* Public / Exported Surface `api: 90`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 6`, Test Assertions `test: 23`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.151
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` collections.abc, pluggy, pluggy._hooks, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pluggy-1.6.0/testing/test_multicall.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.751)
- **Top Global Matches:** file_cluster_7: 7.751, file_cluster_5: 7.844, file_cluster_12: 8.395
- **Magnitude:** 256.12 | **LOC:** 483 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 12.151; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (60.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (22.2%), Connectivity (formerly Api Exposure) (13.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MC` **(Generic / Templated Code)** (Impact: 4.5)
  * `test_hookwrapper_force_exception` **(Annotated & Test Methods)** (Impact: 3.4)
  * `test_hookwrapper_order` **(Annotated & Test Methods)** (Impact: 3.0)
  * `test_unwind_inner_wrapper_teardown_exc` **(Annotated & Test Methods)** (Impact: 2.8)
  * `test_wrapper_stopiteration_passtrough` **(Defensive Guards)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 89
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 160`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 81`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Public / Exported Surface `api: 57`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Test Assertions `test: 39`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.151
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` collections.abc, pluggy, pluggy._callers, pluggy._hooks, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pluggy-1.6.0/testing/test_invocations.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.809)
- **Top Global Matches:** file_cluster_12: 7.809, file_cluster_13: 8.57, file_cluster_5: 9.565
- **Magnitude:** 221.66 | **LOC:** 370 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 12.151; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.0%), Connectivity (formerly Api Exposure) (15.1%), Complexity Load (formerly Cognitive Load) (4.7%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_non_wrapper_generator` **(Annotated & Test Methods)** (Impact: 8.8)
    * *Intent:* """A hookimpl can be a generator without being a wrapper, meaning it returns an iterator result."""
  * `test_wrappers_yield_never_fails` **(Annotated & Test Methods)** (Impact: 4.0)
  * `test_call_order` **(Annotated & Test Methods)** (Impact: 3.8)
  * `test_firstresult_definition` **(Annotated & Test Methods)** (Impact: 3.7)
  * `test_firstresult_force_result_hookwrapper` **(Annotated & Test Methods)** (Impact: 3.1)
    * *Intent:* """Verify forcing a result in a wrapper."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 149`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 18`, Duplicated Logic `duplicate_logic: 15`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 85`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 7`, Test Assertions `test: 24`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.151
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` collections.abc, pluggy, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pluggy-1.6.0/testing/test_details.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.425)
- **Top Global Matches:** file_cluster_12: 7.425, file_cluster_13: 7.779, file_cluster_15: 8.546
- **Magnitude:** 132.86 | **LOC:** 247 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 12.151; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.9%), Complexity Load (formerly Cognitive Load) (14.8%), Connectivity (formerly Api Exposure) (13.6%)
- **Documentation Coverage:** 88.1356% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_hookimpl_opts` **(Compute Cores)** (Impact: 6.3)
  * `test_parse_hookimpl_override` **(Annotated & Test Methods)** (Impact: 5.9)
  * `test_warn_when_deprecated_args_specified` **(Defensive Guards)** (Impact: 3.0)
  * `test_not_all_arguments_are_provided_issues_a_warning` **(Annotated & Test Methods)** (Impact: 2.8)
    * *Intent:* """Calling a hook without providing all arguments specified in the hook spec issues a warning."""
  * `test_warn_when_deprecated_specified` **(Annotated & Test Methods)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 24`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 41`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 3`, Test Assertions `test: 22`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.151
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` importlib.metadata, pluggy, pluggy._manager, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pluggy-1.6.0/src/pluggy/_callers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 13.987)
- **Top Global Matches:** file_cluster_8: 13.987, file_cluster_6: 14.712, file_cluster_4: 21.074
- **Magnitude:** 113.26 | **LOC:** 170 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 29.537; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (73.0%), Complexity Load (formerly Cognitive Load) (66.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_multicall` **(Many-Argument Workhorses)** (Impact: 51.7)
  * `run_old_style_hookwrapper` **(Defensive Guards)** (Impact: 5.5)
  * `_warn_teardown_exception` **(Encapsulated Accessors)** (Impact: 2.4)
  * `_raise_wrapfail` **(Encapsulated Accessors)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 25`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 29.537
  * `Betweenness (structural):` 0.001503 | `Closeness (structural):` 0.17234
  * `Imports (Out-Degree: 3):` ._hooks, ._result, ._warnings, __future__, collections.abc, typing, warnings
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pluggy-1.6.0/src/pluggy/_tracing.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.717)
- **Top Global Matches:** file_cluster_5: 7.717, file_cluster_7: 10.801, file_cluster_12: 11.277
- **Magnitude:** 78.4 | **LOC:** 73 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 34.701; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (59.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_format_message` **(Stateful Encapsulated Methods)** (Impact: 8.8)
  * `_processmessage` **(Stateful Encapsulated Methods)** (Impact: 8.4)
  * `setprocessor` **(Defensive Guards)** (Impact: 6.3)
  * `__init__` **(Generic / Templated Code)** (Impact: 2.1)
  * `get` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 34.701
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.174565
  * `Imports (Out-Degree: 0):` __future__, collections.abc, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pluggy-1.6.0/testing/benchmark.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.755)
- **Top Global Matches:** file_cluster_5: 6.755, file_cluster_12: 8.058, file_cluster_7: 8.275
- **Magnitude:** 77.94 | **LOC:** 109 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 12.151; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (63.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (16.4%), Connectivity (formerly Api Exposure) (11.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_call_hook` **(Parameter Forwarders)** (Impact: 10.9)
  * `test_hook_and_wrappers_speed` **(Parameter Forwarders)** (Impact: 4.6)
  * `fun` **(Annotated & Test Methods)** (Impact: 4.2)
  * `hooks` **(Generic / Templated Code)** (Impact: 2.9)
  * `wrappers` **(Generic / Templated Code)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 11`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.151
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` pluggy, pluggy._callers, pluggy._hooks, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pluggy-1.6.0/src/pluggy/_result.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.563)
- **Top Global Matches:** file_cluster_5: 6.563, file_cluster_12: 8.66, file_cluster_7: 9.684
- **Magnitude:** 77.26 | **LOC:** 108 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **3**; blast radius 139.238; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (76.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.1%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_result` **(Type Conversions)** (Impact: 4.9)
    * *Intent:* """Get the result(s) for this hook call. If the hook was marked as a ``firstresult`` only a single v...
  * `excinfo` **(Annotated & Test Methods)** (Impact: 4.6)
    * *Intent:* """:meta private:"""
  * `__init__` **(Encapsulated Accessors)** (Impact: 4.5)
  * `force_exception` **(Encapsulated Accessors)** (Impact: 4.0)
    * *Intent:* """Force the result to fail with ``exception``. This overrides any previous result or exception. .. ...
  * `force_result` **(Encapsulated Accessors)** (Impact: 2.3)
    * *Intent:* """Force the result(s) to ``result``. If the hook was marked as a ``firstresult`` a single value sho...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 21`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 139.238
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.243161
  * `Imports (Out-Degree: 0):` __future__, types, typing
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `pluggy-1.6.0/testing/test_helpers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.622)
- **Top Global Matches:** file_cluster_12: 7.622, file_cluster_7: 7.866, file_cluster_5: 8.257
- **Magnitude:** 63.18 | **LOC:** 117 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 12.151; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (36.7%), Connectivity (formerly Api Exposure) (12.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_varnames_decorator` **(Annotated & Test Methods)** (Impact: 2.2)
  * `function4` **(Parameter Forwarders)** (Impact: 2.1)
  * `example_method` **(Annotated & Test Methods)** (Impact: 2.1)
  * `test_varnames_class` **(Defensive Guards)** (Impact: 2.0)
  * `test_formatdef` **(Defensive Guards)** (Impact: 2.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 3`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.151
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` functools, pluggy._hooks, pluggy._manager, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pluggy-1.6.0/docs/conf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.991)
- **Top Global Matches:** file_cluster_15: 4.991, file_cluster_2: 7.147, file_cluster_11: 7.52
- **Magnitude:** 53.1 | **LOC:** 132 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 12.151; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.5%), Guard Balance (formerly Safety Score) (63.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `configure_logging` **(Defensive Guards)** (Impact: 8.2)
    * *Intent:* """Configure Sphinx's WarningHandler to handle (expected) missing include."""
  * `filter` **(Compute Cores)** (Impact: 5.7)
    * *Intent:* """Ignore warnings about missing include with "only" directive. Ref: https://github.com/sphinx-doc/s...
  * `setup` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 24`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.151
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` importlib, logging, sphinx.application, sphinx.util.logging, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pluggy-1.6.0/testing/test_tracer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.617)
- **Top Global Matches:** file_cluster_7: 7.617, file_cluster_12: 8.003, file_cluster_5: 8.016
- **Magnitude:** 43.5 | **LOC:** 78 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 12.151; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (60.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.2%), Connectivity (formerly Api Exposure) (8.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_indent` **(Defensive Guards)** (Impact: 4.1)
  * `test_setprocessor` **(Defensive Guards)** (Impact: 2.3)
  * `test_simple` **(Defensive Guards)** (Impact: 2.0)
  * `test_readable_output_dictargs` **(Defensive Guards)** (Impact: 1.7)
  * `rootlogger` **(Annotated & Test Methods)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 20`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.151
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` pluggy._tracing, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pluggy-1.6.0/scripts/release.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.544)
- **Top Global Matches:** file_cluster_12: 6.544, file_cluster_15: 7.999, file_cluster_7: 9.126
- **Magnitude:** 41.52 | **LOC:** 75 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 12.151; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (59.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (26.7%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_upstream` **(Compute Cores)** (Impact: 6.0)
    * *Intent:* """Find upstream repository for pluggy on the remotes"""
  * `changelog` **(Compute Cores)** (Impact: 5.5)
  * `create_branch` **(Compute Cores)** (Impact: 3.5)
    * *Intent:* """Create a fresh branch from upstream/main"""
  * `main` **(Defensive Guards)** (Impact: 2.6)
  * `pre_release` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* """Generates new docs, release announcements and creates a local tag."""
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 4 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.151
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` argparse, colorama, git, subprocess, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pluggy-1.6.0/src/pluggy/_version.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.112)
- **Top Global Matches:** file_cluster_0: 5.112, file_cluster_2: 5.885, file_cluster_13: 6.969
- **Magnitude:** 32.28 | **LOC:** 22 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 23.954; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (43.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 23.954
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.165055
  * `Imports (Out-Degree: 0):` typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pluggy-1.6.0/docs/examples/eggsample/eggsample/host.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.263)
- **Top Global Matches:** file_cluster_11: 6.263, file_cluster_15: 6.49, file_cluster_2: 8.417
- **Magnitude:** 29.84 | **LOC:** 60 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 12.151; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (58.5%), Complexity Load (formerly Cognitive Load) (53.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `serve_the_food` **(Parameter Forwarders)** (Impact: 3.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.9)
  * `add_ingredients` **(Type Conversions)** (Impact: 1.8)
  * `prepare_the_food` **(Parameter Forwarders)** (Impact: 1.5)
  * `main` **(Interface Declarations)** (Impact: 1.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 12`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 5`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.151
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` eggsample, itertools, pluggy, random
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pluggy-1.6.0/testing/test_warnings.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.035)
- **Top Global Matches:** file_cluster_13: 6.035, file_cluster_0: 8.068, file_cluster_11: 8.736
- **Magnitude:** 21.06 | **LOC:** 50 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 12.151; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.7%), Connectivity (formerly Api Exposure) (11.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_teardown_raised_warning` **(Annotated & Test Methods)** (Impact: 3.2)
  * `my_hook` **(Annotated & Test Methods)** (Impact: 1.6)
  * `my_hook` **(Annotated & Test Methods)** (Impact: 1.5)
  * `my_hook` **(Annotated & Test Methods)** (Impact: 1.5)
  * `my_hook` **(Annotated & Test Methods)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.151
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` pathlib, pluggy, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pluggy-1.6.0/src/pluggy/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.486)
- **Top Global Matches:** file_cluster_2: 5.486, file_cluster_17: 5.871, file_cluster_13: 6.329
- **Magnitude:** 17.6 | **LOC:** 31 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **5**; blast radius 69.434; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (26.9%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 29`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 14`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 69.434
  * `Betweenness (structural):` 0.02409 | `Closeness (structural):` 0.281602
  * `Imports (Out-Degree: 5):` ._hooks, ._manager, ._result, ._version, ._warnings
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `pluggy-1.6.0/src/pluggy/_warnings.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 4.446)
- **Top Global Matches:** file_cluster_13: 4.446, file_cluster_2: 5.602, file_cluster_17: 6.463
- **Magnitude:** 17.12 | **LOC:** 28 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 32.324; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (34.1%), Mutation Surface (formerly State Flux) (31.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 32.324
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.196945
  * `Imports (Out-Degree: 0):` typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pluggy-1.6.0/docs/examples/toy-example.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.793)
- **Top Global Matches:** file_cluster_13: 5.793, file_cluster_2: 8.119, file_cluster_11: 8.412
- **Magnitude:** 16.64 | **LOC:** 43 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 12.151; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.9%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `myhook` **(Annotated & Test Methods)** (Impact: 2.1)
  * `myhook` **(Annotated & Test Methods)** (Impact: 2.1)
  * `myhook` **(Annotated & Test Methods)** (Impact: 2.0)
    * *Intent:* """My special little hook that you can customize."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.151
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` pluggy
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pluggy-1.6.0/docs/examples/eggsample-spam/eggsample_spam.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.389)
- **Top Global Matches:** file_cluster_7: 7.389, file_cluster_12: 8.419, file_cluster_5: 9.341
- **Magnitude:** 15.72 | **LOC:** 23 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 12.151; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (9.1%), Connectivity (formerly Api Exposure) (5.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eggsample_add_ingredients` **(Annotated & Test Methods)** (Impact: 4.6)
    * *Intent:* """Here the caller expects us to return a list."""
  * `eggsample_prep_condiments` **(Defensive Guards)** (Impact: 1.8)
    * *Intent:* """Here the caller passes a mutable object, so we mess with it directly."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.151
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` eggsample
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pluggy-1.6.0/docs/examples/eggsample/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.114)
- **Top Global Matches:** file_cluster_2: 3.114, file_cluster_17: 4.789, file_cluster_13: 5.438
- **Magnitude:** 14.16 | **LOC:** 11 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 12.151; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.151
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` setuptools
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pluggy-1.6.0/docs/examples/eggsample-spam/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.701)
- **Top Global Matches:** file_cluster_2: 2.701, file_cluster_17: 4.65, file_cluster_13: 5.406
- **Magnitude:** 13.64 | **LOC:** 10 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 12.151; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.151
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` setuptools
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pluggy-1.6.0/.github/dependabot.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.62)
- **Top Global Matches:** file_cluster_2: 3.62, file_cluster_17: 5.751, file_cluster_13: 6.91
- **Magnitude:** 13.12 | **LOC:** 7 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.151
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `pluggy-1.6.0/testing/test_multicall.py` (PYTHON) | Magnitude: 256.12 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 343), Structural Keywords (return/def/void/export) (structural_boundaries: 160), State Mutation (state_mutation: 81), Calls & Signatures With Arguments (args: 63)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pluggy-1.6.0/src/pluggy/_manager.py` -> **Severity: 1.692** (Bridge: 0.0169 * Flux: 99.969%)
- `pluggy-1.6.0/src/pluggy/__init__.py` -> **Severity: 0.405** (Bridge: 0.0241 * Flux: 16.7982%)
- `pluggy-1.6.0/src/pluggy/_hooks.py` -> **Severity: 0.22** (Bridge: 0.0022 * Flux: 99.9944%)
- `pluggy-1.6.0/src/pluggy/_callers.py` -> **Severity: 0.15** (Bridge: 0.0015 * Flux: 99.9995%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pluggy-1.6.0/src/pluggy/_hooks.py` -> **Severity: 22.636** (Embedded: 0.334 * Error Risk: 67.7815%)
- `pluggy-1.6.0/src/pluggy/_result.py` -> **Severity: 18.485** (Embedded: 0.2432 * Error Risk: 76.0213%)
- `pluggy-1.6.0/src/pluggy/_manager.py` -> **Severity: 16.547** (Embedded: 0.246 * Error Risk: 67.2766%)
- `pluggy-1.6.0/src/pluggy/__init__.py` -> **Severity: 14.281** (Embedded: 0.2816 * Error Risk: 50.7142%)
- `pluggy-1.6.0/src/pluggy/_tracing.py` -> **Severity: 13.965** (Embedded: 0.1746 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pluggy-1.6.0/src/pluggy/_hooks.py` -> **Severity: 6892.218** (Blast Radius: 99.248 * Doc Risk: 69.4444%)
- `pluggy-1.6.0/src/pluggy/_tracing.py` -> **Severity: 3470.1** (Blast Radius: 34.701 * Doc Risk: 100.0%)
- `pluggy-1.6.0/src/pluggy/_callers.py` -> **Severity: 2953.7** (Blast Radius: 29.537 * Doc Risk: 100.0%)
- `pluggy-1.6.0/src/pluggy/_manager.py` -> **Severity: 2483.817** (Blast Radius: 57.52 * Doc Risk: 43.1818%)
- `pluggy-1.6.0/src/pluggy/_result.py` -> **Severity: 1989.112** (Blast Radius: 139.238 * Doc Risk: 14.2857%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 42 literal sites + 4 sites through wrappers = 46

- `_raise_wrapfail` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `pluggy-1.6.0/src/pluggy/_callers.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 912 call pairs -- scoped 48.5%, unique 0.0%, ambiguous 4.6%, external 46.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 894 | 49.4% | 0.0% | 4.7% | 45.9% |
| shell | 18 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 25 source files by call graph, 0 headers by include count, 23 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pluggy-1.6.0/src/pluggy/_hooks.py` | 13 | 38 | 95 |
| `pluggy-1.6.0/src/pluggy/_manager.py` | 11 | 71 | 71 |
| `pluggy-1.6.0/src/pluggy/_result.py` | 5 | 9 | 1 |
| `pluggy-1.6.0/src/pluggy/_tracing.py` | 5 | 18 | 80 |
| `pluggy-1.6.0/testing/test_hookcaller.py` | 1 | 1 | 9 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| setuptools | 2 | 2 | 0 |
| colorama | 1 | 1 | 0 |
| git | 1 | 1 | 0 |
| sphinx | 1 | 2 | 0 |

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
