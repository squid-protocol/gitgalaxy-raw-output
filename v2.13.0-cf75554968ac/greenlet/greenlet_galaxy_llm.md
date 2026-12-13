# ARCHITECTURAL_BRIEF: greenlet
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
- **Scope:** 101 analyzed artifact(s), 10265 LOC.
- **Load-bearing artifact:** `greenlet-3.3.2/src/greenlet/__init__.py` -- 23 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `greenlet-3.3.2/src/greenlet/greenlet.cpp` -- pulls in 26 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `greenlet-3.3.2/src/greenlet/tests/test_greenlet.py` at magnitude 990.48 (structural weight, not risk).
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
| Analyzed Artifacts (Scanned) | 101 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 29 |
| Total LOC | 10265 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 77.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5202 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.6356 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 10.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.9167 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 5 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CPP | 54 | 6127 | 53.5% |
| PYTHON | 28 | 3153 | 27.7% |
| PLAINTEXT | 7 | 0 | 6.9% |
| YAML | 3 | 212 | 3.0% |
| BATCH | 2 | 168 | 2.0% |
| SHELL | 2 | 73 | 2.0% |
| ASSEMBLY | 2 | 120 | 2.0% |
| MAKEFILE | 1 | 124 | 1.0% |
| CSS | 1 | 82 | 1.0% |
| C | 1 | 206 | 1.0% |

## 4.1 SOURCE ENCODINGS
All 101 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules 23%, Large Core Modules (3) 17%, Parameter Forwarders Files 16%, Data / Markup / Trivial 13%, Declarative / Non-Code 11%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 94 | 93.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 7 | 6.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 29*

**Composition by Extension & Reason:**
- `.rst`: 17x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.obj`: 2x Excluded (Explicitly Denied Extension: '.obj')
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.psf`: 1x Excluded (Unsupported Extension: '.PSF')
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 303 LOC)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 75.0 | 13.3 | 5.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 41.7 | 51.8 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.5 | 9.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.6 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 61.9 | 17.3 | 11.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 4.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 16.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 20.3 | 0.8 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 81.1 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 166 | 28 | 4 | `greenlet-3.3.2/src/greenlet/tests/test_greenlet.py` |
| cleanup | 110 | 22 | 2 | `greenlet-3.3.2/src/greenlet/tests/test_greenlet.py` |
| guards | 871 | 52 | 19 | `greenlet-3.3.2/src/greenlet/TGreenlet.hpp` |
| danger | 471 | 70 | 12 | `greenlet-3.3.2/src/greenlet/tests/test_greenlet.py` |
| concurrency | 123 | 11 | 1 | `greenlet-3.3.2/src/greenlet/tests/test_greenlet.py` |
| connectivity | 612 | 73 | 16 | `greenlet-3.3.2/src/greenlet/tests/test_greenlet.py` |
| io | 26 | 7 | 0 | `greenlet-3.3.2/docs/_static/custom.css` |
| crypto | 0 | 0 | 0 | - |
| ipc | 12 | 3 | 0 | `greenlet-3.3.2/src/greenlet/tests/__init__.py` |
| time | 14 | 2 | 0 | `greenlet-3.3.2/benchmarks/chain.py` |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 1 | 1 | 0 | `greenlet-3.3.2/.github/dependabot.yml` |
| tests | 564 | 19 | 12 | `greenlet-3.3.2/src/greenlet/tests/test_greenlet.py` |
| docs | 77 | 34 | 2 | `greenlet-3.3.2/src/greenlet/tests/test_interpreter_shutdown.py` |
| debt | 215 | 38 | 6 | `greenlet-3.3.2/docs/Makefile` |
| mutation | 2027 | 60 | 59 | `greenlet-3.3.2/src/greenlet/tests/test_greenlet.py` |
| dead_code | 196 | 29 | 5 | `greenlet-3.3.2/src/greenlet/tests/test_greenlet.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.2**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `greenlet-3.3.2/docs/_static/custom.css` (Hits: 8)
- `greenlet-3.3.2/.github/workflows/tests.yml` (Hits: 7)
- `greenlet-3.3.2/setup.py` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`greenlet-3.3.2/src/greenlet/__init__.py`) — 23 inbound connections
2. **greenlet_refs.hpp** (`greenlet-3.3.2/src/greenlet/greenlet_refs.hpp`) — 16 inbound connections
3. **__init__.py** (`greenlet-3.3.2/src/greenlet/tests/__init__.py`) — 14 inbound connections
4. **TGreenlet.hpp** (`greenlet-3.3.2/src/greenlet/TGreenlet.hpp`) — 14 inbound connections
5. **greenlet_exceptions.hpp** (`greenlet-3.3.2/src/greenlet/greenlet_exceptions.hpp`) — 11 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **greenlet.cpp** (`greenlet-3.3.2/src/greenlet/greenlet.cpp`) — 26 outbound dependencies
2. **slp_platformselect.h** (`greenlet-3.3.2/src/greenlet/slp_platformselect.h`) — 25 outbound dependencies
3. **test_greenlet.py** (`greenlet-3.3.2/src/greenlet/tests/test_greenlet.py`) — 17 outbound dependencies
4. **__init__.py** (`greenlet-3.3.2/src/greenlet/tests/__init__.py`) — 13 outbound dependencies
5. **test_leaks.py** (`greenlet-3.3.2/src/greenlet/tests/test_leaks.py`) — 13 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_test_context` **(Many-Argument Workhorses)** (@ `greenlet-3.3.2/src/greenlet/tests/test_contextvars.py`) -> Impact: **37.6** | LOC: 60
  * *Intent:* # pylint:disable=too-many-branches ID_VAR.set(0) callback = getcurrent().switch counts = dict((i, 0) for i in range(5)) lets = [ greenlet(partial( par...
- `_check_deltas` **(Stateful Encapsulated Methods)** (@ `greenlet-3.3.2/src/greenlet/tests/leakcheck.py`) -> Impact: **31.8** | LOC: 48
  * *Intent:* # Return false when we have decided there is no leak, # true if we should keep looping, raises an assertion # if we have decided there is a leak. delt...
- `~ThreadState` **(I/O & Config Routines)** (@ `greenlet-3.3.2/src/greenlet/TThreadState.hpp`) -> Impact: **30.4** | LOC: 147
- `_check_untracked_memory_thread` **(Many-Argument Workhorses)** (@ `greenlet-3.3.2/src/greenlet/tests/test_leaks.py`) -> Impact: **25.0** | LOC: 85
- `_check_issue251` **(Many-Argument Workhorses)** (@ `greenlet-3.3.2/src/greenlet/tests/test_leaks.py`) -> Impact: **24.2** | LOC: 125
- `UserGreenlet::inner_bootstrap` **(Many-Argument Workhorses)** (@ `greenlet-3.3.2/src/greenlet/TUserGreenlet.cpp`) -> Impact: **21.6** | LOC: 187
- `green_repr` **(Compute Cores)** (@ `greenlet-3.3.2/src/greenlet/PyGreenlet.cpp`) -> Impact: **20.2** | LOC: 64
- `_do_test_throw_to_dead_thread_doesnt_crash` **(Stateful Encapsulated Methods)** (@ `greenlet-3.3.2/src/greenlet/tests/test_greenlet.py`) -> Impact: **20.1** | LOC: 56
- `_include_object_p` **(Stateful Encapsulated Methods)** (@ `greenlet-3.3.2/src/greenlet/tests/leakcheck.py`) -> Impact: **19.4** | LOC: 41
  * *Intent:* # pylint:disable=too-many-return-statements # # See the comment block at the top. We must be careful to # avoid invoking user-defined operations. if o...
- `test_implicit_parent_with_threads` **(Compute Cores)** (@ `greenlet-3.3.2/src/greenlet/tests/test_greenlet.py`) -> Impact: **18.3** | LOC: 54

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `greenlet-3.3.2/src/greenlet/tests` | 26 | 3060.58 | 22.9% | 0.0% |
| `greenlet-3.3.2/src/greenlet` | 30 | 2023.6 | 15.96% | 24.13% |
| `greenlet-3.3.2/src/greenlet/platform` | 28 | 218.6 | 1.56% | 6.41% |
| `greenlet-3.3.2/benchmarks` | 1 | 194.26 | 54.95% | 0.0% |
| `greenlet-3.3.2` | 7 | 122.32 | 9.61% | 0.0% |
| `greenlet-3.3.2/docs` | 2 | 48.8 | 0.0% | 0.0% |
| `greenlet-3.3.2/.github/workflows` | 1 | 43.94 | 12.5% | 15.76% |
| `greenlet-3.3.2/.github` | 1 | 15.2 | 0.0% | 0.0% |
| `greenlet-3.3.2/src/greenlet.egg-info` | 4 | 5.56 | 0.0% | 0.0% |
| `greenlet-3.3.2/docs/_static` | 1 | 0.83 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `greenlet-3.3.2/src/greenlet/greenlet.cpp` -> **99.5242%** Exposure
- `greenlet-3.3.2/src/greenlet/greenlet_refs.hpp` -> **80.019%** Exposure
- `greenlet-3.3.2/src/greenlet/__init__.py` -> **62.2459%** Exposure
- `greenlet-3.3.2/src/greenlet/PyGreenlet.hpp` -> **62.2459%** Exposure
- `greenlet-3.3.2/src/greenlet/platform/switch_ppc64_aix.h` -> **62.2459%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `greenlet-3.3.2/benchmarks/chain.py` -> **100.0%** Exposure
- `greenlet-3.3.2/setup.py` -> **100.0%** Exposure
- `greenlet-3.3.2/src/greenlet/TPythonState.cpp` -> **99.9971%** Exposure
- `greenlet-3.3.2/src/greenlet/TExceptionState.cpp` -> **99.8887%** Exposure
- `greenlet-3.3.2/src/greenlet/TStackState.cpp` -> **99.7629%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `greenlet-3.3.2/src/greenlet/tests/test_greenlet.py` -> **70** Orphaned Functions | **6** Duplicates
- `greenlet-3.3.2/src/greenlet/tests/test_leaks.py` -> **16** Orphaned Functions | **0** Duplicates
- `greenlet-3.3.2/src/greenlet/tests/test_extension_interface.py` -> **11** Orphaned Functions | **0** Duplicates
- `greenlet-3.3.2/src/greenlet/tests/test_contextvars.py` -> **10** Orphaned Functions | **0** Duplicates
- `greenlet-3.3.2/src/greenlet/tests/test_tracing.py` -> **10** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `286` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `greenlet-3.3.2/src/greenlet/tests/test_greenlet.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.685)
- **Top Global Matches:** file_cluster_12: 7.685, file_cluster_7: 9.478, file_cluster_5: 10.083
- **Magnitude:** 990.48 | **LOC:** 1366 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 5.856; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (57.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_do_test_throw_to_dead_thread_doesnt_crash` **(Stateful Encapsulated Methods)** (Impact: 20.1)
  * `test_implicit_parent_with_threads` **(Compute Cores)** (Impact: 18.3)
  * `attempt` **(I/O & Config Routines)** (Impact: 9.2)
  * `test_issue_245_reference_counting_subclass_threads` **(Compute Cores)** (Impact: 9.1)
    * *Intent:* # https://github.com/python-greenlet/greenlet/issues/245 from threading import Thread from threading...
  * `test_issue_245_reference_counting_subclass_no_threads` **(Defensive Guards)** (Impact: 7.7)
    * *Intent:* # https://github.com/python-greenlet/greenlet/issues/245 # Before the fix, this crashed pretty relia...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 27 instances
* *Amplified Cascading Flux:* 43 instances
* *Async & Concurrency (weighted view):* 164
* *State Mutation (weighted view):* 323
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 292`, Calls & Signatures With Arguments `args: 163`, Function Declarations `func_start: 139`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 237`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 9`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 70`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 136`, Async & Concurrency `concurrency: 29`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Test Assertions `test: 248`, Locks & Synchronization `sync_locks: 20`, Resource Cleanup (close/free/dispose) `cleanup: 46`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.856
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .PY313, .PY314, .RUNNING_ON_FREETHREAD_BUILD, .RUNNING_ON_MANYLINUX, .TestCase, ._test_extension_cpp, .leakcheck, abc...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `greenlet-3.3.2/src/greenlet/tests/test_leaks.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.347)
- **Top Global Matches:** file_cluster_12: 6.347, file_cluster_7: 8.581, file_cluster_5: 9.104
- **Magnitude:** 343.22 | **LOC:** 475 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 5.856; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (67.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_check_untracked_memory_thread` **(Many-Argument Workhorses)** (Impact: 25.0)
  * `_check_issue251` **(Many-Argument Workhorses)** (Impact: 24.2)
  * `test_untracked_memory_doesnt_increase` **(Annotated & Test Methods)** (Impact: 10.0)
    * *Intent:* # Because we're just trying to track raw memory, not objects, and running # the leakcheck makes an a...
  * `test_threaded_adv_leak` **(Compute Cores)** (Impact: 6.8)
  * `__call__` **(Type Conversions)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 33 instances
* *Async & Concurrency (weighted view):* 43
* *State Mutation (weighted view):* 128
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 62`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`, Test Assertions `test: 33`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.856
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .PY314, .RUNNING_ON_FREETHREAD_BUILD, .TestCase, .WIN, .leakcheck, __future__, gc, greenlet...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `greenlet-3.3.2/src/greenlet/greenlet_refs.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.453)
- **Top Global Matches:** file_cluster_12: 8.453, file_cluster_15: 9.425, file_cluster_0: 9.925
- **Magnitude:** 321.02 | **LOC:** 1119 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **6**; blast radius 30.576; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (61.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 99.3103% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `normalize` **(I/O & Config Routines)** (Impact: 12.9)
  * `GreenletChecker` **(Compute Cores)** (Impact: 6.8)
  * `operator=` **(Compute Cores)** (Impact: 6.6)
  * `ContextExactChecker` **(Compute Cores)** (Impact: 4.8)
  * `operator=` **(Defensive Guards)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 248`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 111`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 21`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 53`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 121`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 30.576
  * `Betweenness (structural):` 0.001367 | `Closeness (structural):` 0.166667
  * `Imports (Out-Degree: 3):` Python.h, greenlet_compiler_compat.hpp, greenlet_cpython_compat.hpp, greenlet_exceptions.hpp, iostream, string
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `greenlet-3.3.2/src/greenlet/tests/leakcheck.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.774)
- **Top Global Matches:** file_cluster_12: 9.774, file_cluster_7: 10.151, file_cluster_5: 10.978
- **Magnitude:** 229.44 | **LOC:** 337 | **CtrlFlow:** 30.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **7**; blast radius 30.75; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (76.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.6%), Connectivity (formerly Api Exposure) (28.4%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_check_deltas` **(Stateful Encapsulated Methods)** (Impact: 31.8)
    * *Intent:* # Return false when we have decided there is no leak, # true if we should keep looping, raises an as...
  * `_include_object_p` **(Stateful Encapsulated Methods)** (Impact: 19.4)
    * *Intent:* # pylint:disable=too-many-return-statements # # See the comment block at the top. We must be careful...
  * `__call__` **(Defensive Guards)** (Impact: 17.3)
  * `wrap_refcount` **(Annotated & Test Methods)** (Impact: 9.1)
  * `wrapper` **(Annotated & Test Methods)** (Impact: 8.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 94
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 44`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 3`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 30.75
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.09
  * `Imports (Out-Degree: 0):` __future__, functools, gc, objgraph, os, sys, unittest
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `greenlet-3.3.2/src/greenlet/TGreenlet.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.911)
- **Top Global Matches:** file_cluster_15: 6.911, file_cluster_12: 7.293, file_cluster_11: 8.076
- **Magnitude:** 228.86 | **LOC:** 726 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **4**; blast radius 10.729; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (88.7%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (57.2%), Debt Markers (formerly Tech Debt) (54.9%)
- **Documentation Coverage:** 82.9787% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `operator<<=` **(Defensive Guards)** (Impact: 15.3)
    * *Intent:* * CAUTION: May invoke arbitrary Python code. * * Figure out what the result of ``greenlet.switch(arg...
  * `Greenlet::on_switchstack_or_initialstub_failure` **(Many-Argument Workhorses)** (Impact: 12.6)
    * *Intent:* /** * CAUTION: This will allocate memory and may trigger garbage * collection and arbitrary Python c...
  * `Greenlet::g_switch_finish` **(Defensive Guards)** (Impact: 12.4)
    * *Intent:* /** * May run arbitrary Python code. */
  * `Greenlet::g_switchstack` **(I/O & Config Routines)** (Impact: 11.5)
  * `Greenlet::g_calltrace` **(Many-Argument Workhorses)** (Impact: 10.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 26`, Commented-Out Code `dead_code: 10`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.729
  * `Betweenness (structural):` 0.001582 | `Closeness (structural):` 0.082571
  * `Imports (Out-Degree: 8):` TGreenlet.hpp, TGreenletGlobals.cpp, TThreadStateDestroy.cpp, greenlet_internal.hpp
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `greenlet-3.3.2/src/greenlet/tests/test_contextvars.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.176)
- **Top Global Matches:** file_cluster_4: 8.176, file_cluster_12: 9.278, file_cluster_15: 10.374
- **Magnitude:** 205.78 | **LOC:** 313 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 5.856; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_test_context` **(Many-Argument Workhorses)** (Impact: 37.6)
    * *Intent:* # pylint:disable=too-many-branches ID_VAR.set(0) callback = getcurrent().switch counts = dict((i, 0)...
  * `_increment` **(Stateful Encapsulated Methods)** (Impact: 10.3)
  * `test_context_assignment_while_running` **(I/O & Config Routines)** (Impact: 7.9)
    * *Intent:* # pylint:disable=too-many-statements ID_VAR.set(None) def target(): self.assertIsNone(ID_VAR.get()) ...
  * `test_context_assignment_different_thread` **(Type Conversions)** (Impact: 4.7)
  * `test_contextvars_errors` **(Defensive Guards)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 36
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 51`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 65`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.856
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .PY314, .TestCase, __future__, contextvars, functools, gc, greenlet, sys...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `greenlet-3.3.2/src/greenlet/tests/test_generator_nested.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.206)
- **Top Global Matches:** file_cluster_12: 6.206, file_cluster_7: 7.669, file_cluster_5: 8.97
- **Magnitude:** 195.94 | **LOC:** 169 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 5.856; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (78.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (35.1%), Connectivity (formerly Api Exposure) (11.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `perms` **(Defensive Guards)** (Impact: 10.3)
  * `__next__` **(Compute Cores)** (Impact: 7.9)
  * `Yield` **(Defensive Guards)** (Impact: 7.5)
  * `test_genlet_simple` **(Compute Cores)** (Impact: 6.0)
    * *Intent:* # XXX Test to make sure we are working as a generator expression
  * `a` **(Compute Cores)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 39`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.856
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .TestCase, .leakcheck, greenlet
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `greenlet-3.3.2/benchmarks/chain.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.246)
- **Top Global Matches:** file_cluster_15: 6.246, file_cluster_12: 6.259, file_cluster_16: 8.038
- **Magnitude:** 194.26 | **LOC:** 252 | **CtrlFlow:** 8.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 5.856; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.3%), Complexity Load (formerly Cognitive Load) (54.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_bm_recur_frame` **(Stateful Encapsulated Methods)** (Impact: 10.5)
  * `bm_switch_deep` **(Defensive Guards)** (Impact: 10.3)
    * *Intent:* # pylint:disable=attribute-defined-outside-init class G(greenlet.greenlet): other = None def run(sel...
  * `bm_switch_shallow` **(Defensive Guards)** (Impact: 5.6)
    * *Intent:* # pylint:disable=attribute-defined-outside-init class G(greenlet.greenlet): other = None def run(sel...
  * `recur_then_switch` **(Compute Cores)** (Impact: 5.4)
  * `bm_chain` **(Defensive Guards)** (Impact: 4.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 50`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.856
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` greenlet, os, pyperf
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `greenlet-3.3.2/src/greenlet/PyGreenlet.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.097)
- **Top Global Matches:** file_cluster_12: 6.097, file_cluster_15: 8.157, file_cluster_7: 9.272
- **Magnitude:** 191.9 | **LOC:** 796 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 6.093; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (45.6%)
- **Documentation Coverage:** 92.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `green_repr` **(Compute Cores)** (Impact: 20.2)
  * `_green_dealloc_kill_started_non_main_greenlet` **(I/O & Config Routines)** (Impact: 16.6)
    * *Intent:* /** * Returns 0 on failure (the object was resurrected) or 1 on success. **/
  * `green_init` **(Many-Argument Workhorses)** (Impact: 13.3)
    * *Intent:* // green_init is used in the tp_init slot. So it's important that // it can be called directly from ...
  * `green_dealloc` **(Compute Cores)** (Impact: 11.3)
  * `green_switch` **(Many-Argument Workhorses)** (Impact: 11.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 13`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 7`
* *Architecture:* Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.093
  * `Betweenness (structural):` 3.4e-05 | `Closeness (structural):` 0.01
  * `Imports (Out-Degree: 13):` PyGreenlet.hpp, Python.h, TGreenlet.hpp, TGreenletGlobals.cpp, TThreadStateDestroy.cpp, greenlet_internal.hpp, greenlet_refs.hpp, greenlet_slp_switch.hpp...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `greenlet-3.3.2/src/greenlet/TUserGreenlet.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.238)
- **Top Global Matches:** file_cluster_12: 6.238, file_cluster_15: 8.28, file_cluster_11: 9.452
- **Magnitude:** 172.0 | **LOC:** 663 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 9.996; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.6%), Guard Balance (formerly Safety Score) (52.7%), Connectivity (formerly Api Exposure) (52.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 95.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `UserGreenlet::inner_bootstrap` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `UserGreenlet::g_switch` **(I/O & Config Routines)** (Impact: 15.8)
  * `UserGreenlet::parent` **(Compute Cores)** (Impact: 11.3)
  * `UserGreenlet::g_initialstub` **(I/O & Config Routines)** (Impact: 9.2)
  * `UserGreenlet::find_main_greenlet_in_lineage` **(I/O & Config Routines)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 14 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 26`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 19`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.996
  * `Betweenness (structural):` 0.0058 | `Closeness (structural):` 0.085
  * `Imports (Out-Degree: 9):` TGreenlet.hpp, TThreadStateDestroy.cpp, greenlet_internal.hpp
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `greenlet-3.3.2/src/greenlet/TPythonState.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.743)
- **Top Global Matches:** file_cluster_12: 7.743, file_cluster_15: 7.927, file_cluster_17: 8.014
- **Magnitude:** 148.1 | **LOC:** 440 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 9.598; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (75.0%), Guard Balance (formerly Safety Score) (62.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PythonState::did_finish` **(I/O & Config Routines)** (Impact: 13.9)
  * `PythonState::operator<<` **(I/O & Config Routines)** (Impact: 6.7)
  * `PythonState::tp_traverse` **(Many-Argument Workhorses)** (Impact: 4.9)
    * *Intent:* // TODO: Better state management about when we own the top frame.
  * `PythonState::operator>>` **(I/O & Config Routines)** (Impact: 4.8)
  * `PythonState::tp_clear` **(Defensive Guards)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 64`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.598
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.082571
  * `Imports (Out-Degree: 2):` Python.h, TGreenlet.hpp
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `greenlet-3.3.2/src/greenlet/TStackState.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.972)
- **Top Global Matches:** file_cluster_12: 6.972, file_cluster_7: 8.889, file_cluster_15: 10.004
- **Magnitude:** 142.88 | **LOC:** 266 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 10.933; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Complexity Load (formerly Cognitive Load) (64.5%), Guard Balance (formerly Safety Score) (59.0%), Connectivity (formerly Api Exposure) (57.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `StackState::copy_from_stack` **(Type Conversions)** (Impact: 13.7)
  * `StackState::copy_stack_to_heap` **(Defensive Guards)** (Impact: 13.6)
  * `StackState::copy_heap_to_stack` **(Defensive Guards)** (Impact: 8.0)
  * `StackState::copy_stack_to_heap_up_to` **(Defensive Guards)** (Impact: 5.6)
  * `StackState::operator=` **(Compute Cores)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 26`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Immutability (const/readonly/final) `immutability_locks: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.933
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.087576
  * `Imports (Out-Degree: 1):` TGreenlet.hpp, iostream
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `greenlet-3.3.2/src/greenlet/tests/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.831)
- **Top Global Matches:** file_cluster_12: 6.831, file_cluster_15: 8.016, file_cluster_16: 9.502
- **Magnitude:** 141.6 | **LOC:** 249 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **13**; blast radius 47.338; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (64.8%), Connectivity (formerly Api Exposure) (56.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.0%)
- **Documentation Coverage:** 82.6087% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wait_for_pending_cleanups` **(Many-Argument Workhorses)** (Impact: 17.6)
  * `count_objects` **(Defensive Guards)** (Impact: 14.8)
    * *Intent:* # pylint:disable=unidiomatic-typecheck # Collect the garbage. for _ in range(3): collect() if exact_...
  * `__new__` **(Many-Argument Workhorses)** (Impact: 12.0)
    * *Intent:* # wrap each test method with # a) leak checks # pylint and pep8 fight over what this should be calle...
  * `get_expected_returncodes_for_aborted_process` **(I/O & Config Routines)** (Impact: 5.0)
  * `run_script` **(Defensive Guards)** (Impact: 5.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 13 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 32`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 3`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 47.338
  * `Betweenness (structural):` 0.001111 | `Closeness (structural):` 0.14
  * `Imports (Out-Degree: 2):` .leakcheck, gc, greenlet, greenlet._greenlet, os, psutil, signal, subprocess...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `greenlet-3.3.2/src/greenlet/tests/test_tracing.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.907)
- **Top Global Matches:** file_cluster_12: 6.907, file_cluster_11: 7.034, file_cluster_15: 7.501
- **Magnitude:** 128.16 | **LOC:** 300 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 5.856; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (16.0%), Connectivity (formerly Api Exposure) (10.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_trace_events_multiple_greenlets_switching_siblings` **(Annotated & Test Methods)** (Impact: 3.8)
    * *Intent:* # Like the first version, but get both greenlets running first # as "siblings" and then establish th...
  * `__call__` **(Parameter Forwarders)** (Impact: 3.7)
  * `test_trace_events_multiple_greenlets_switching` **(Annotated & Test Methods)** (Impact: 3.2)
  * `_check_trace_events_from_greenlet_sets_profiler` **(Stateful Encapsulated Methods)** (Impact: 2.7)
  * `test_a_greenlet_tracing` **(Parameter Forwarders)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 32`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Test Assertions `test: 29`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.856
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .PY312, .TestCase, __future__, greenlet, sys, sysconfig, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `greenlet-3.3.2/src/greenlet/TThreadState.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.528)
- **Top Global Matches:** file_cluster_12: 7.528, file_cluster_4: 8.28, file_cluster_15: 8.586
- **Magnitude:** 128.16 | **LOC:** 544 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **6**; blast radius 13.995; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (56.5%), Connectivity (formerly Api Exposure) (52.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 73.6842% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `~ThreadState` **(I/O & Config Routines)** (Impact: 30.4)
  * `clear_deleteme_list` **(Compute Cores)** (Impact: 8.7)
    * *Intent:* /** * Deref and remove the greenlets from the deleteme list. Must be * holding the GIL. * * If *murd...
  * `tp_traverse` **(Compute Cores)** (Impact: 8.6)
    * *Intent:* // Called from the ThreadStateCreator when we're in non-standard // threading mode. In that case, th...
  * `set_tracefunc` **(Defensive Guards)** (Impact: 4.7)
  * `alloc_main` **(Defensive Guards)** (Impact: 2.8)
    * *Intent:* // Allocates a main greenlet for the thread state. If this fails, // exits the process. Called only ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 12`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 8`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.995
  * `Betweenness (structural):` 0.002347 | `Closeness (structural):` 0.090313
  * `Imports (Out-Degree: 8):` atomic, ctime, greenlet_internal.hpp, greenlet_refs.hpp, greenlet_thread_support.hpp, stdexcept
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `greenlet-3.3.2/src/greenlet/TGreenlet.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.324)
- **Top Global Matches:** file_cluster_12: 7.324, file_cluster_5: 9.291, file_cluster_7: 9.8
- **Magnitude:** 126.4 | **LOC:** 838 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **10**; blast radius 37.098; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.2%), Debt Markers (formerly Tech Debt) (38.2%)
- **Documentation Coverage:** 94.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `single_result` **(Defensive Guards)** (Impact: 6.3)
    * *Intent:* //TODO: Greenlet::g_switch() should call this automatically on its //return value. As it is, the mod...
  * `CallTraceFunction` **(Defensive Guards)** (Impact: 5.9)
  * `run` **(Interface Declarations)** (Impact: 3.4)
  * `operator<<=` **(Compute Cores)** (Impact: 3.3)
    * *Intent:* /** * Moves ownership from the argument to this object. */
  * `switchstack_result_t` **(State Mutators)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 2 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 14`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 52`, Documentation Blocks `doc: 8`, Immutability (const/readonly/final) `immutability_locks: 114`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 37.098
  * `Betweenness (structural):` 0.013022 | `Closeness (structural):` 0.1445
  * `Imports (Out-Degree: 9):` Python.h, greenlet_allocator.hpp, greenlet_compiler_compat.hpp, greenlet_cpython_compat.hpp, greenlet_msvc_compat.hpp, greenlet_refs.hpp, pycore_frame.h, pycore_interpframe.h...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `greenlet-3.3.2/src/greenlet/tests/test_greenlet_trash.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.602)
- **Top Global Matches:** file_cluster_12: 7.602, file_cluster_7: 8.348, file_cluster_5: 10.048
- **Magnitude:** 88.46 | **LOC:** 188 | **CtrlFlow:** 11.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 5.856; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (64.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (19.8%), Connectivity (formerly Api Exposure) (7.4%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_it` **(Compute Cores)** (Impact: 16.6)
  * `__del__` **(Defensive Guards)** (Impact: 9.9)
  * `test_it` **(Defensive Guards)** (Impact: 3.5)
  * `make_some` **(Interface Declarations)** (Impact: 2.5)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* """ :param sequence_number: The ordinal of this object during one particular creation run. This is u...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 25`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 3`, Test Assertions `test: 14`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.856
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, gc, greenlet, greenlet._greenlet, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `greenlet-3.3.2/src/greenlet/tests/_test_extension.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.117)
- **Top Global Matches:** file_cluster_16: 5.117, file_cluster_12: 6.696, file_cluster_11: 7.435
- **Magnitude:** 84.42 | **LOC:** 259 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 5.856; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (7.9%), Connectivity (formerly Api Exposure) (0.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_setparent` **(Stateful Encapsulated Methods)** (Impact: 11.6)
  * `test_switch_kwargs` **(Stateful Encapsulated Methods)** (Impact: 11.2)
  * `test_switch` **(Stateful Encapsulated Methods)** (Impact: 9.7)
  * `test_getcurrent` **(Stateful Encapsulated Methods)** (Impact: 6.3)
  * `test_new_greenlet` **(Stateful Encapsulated Methods)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.856
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` greenlet.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `greenlet-3.3.2/src/greenlet/tests/test_throw.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.878)
- **Top Global Matches:** file_cluster_11: 6.878, file_cluster_15: 7.123, file_cluster_2: 8.491
- **Magnitude:** 71.08 | **LOC:** 129 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 5.856; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.9%), Complexity Load (formerly Cognitive Load) (29.9%), Connectivity (formerly Api Exposure) (10.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_val` **(Defensive Guards)** (Impact: 3.9)
  * `test_throw_goes_to_original_parent` **(Defensive Guards)** (Impact: 3.4)
  * `f` **(Defensive Guards)** (Impact: 2.5)
  * `test_class` **(Defensive Guards)** (Impact: 2.1)
  * `test_kill` **(Defensive Guards)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 26`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 37`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.856
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .TestCase, greenlet, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `greenlet-3.3.2/src/greenlet/platform/switch_x86_msvc.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.355)
- **Top Global Matches:** file_cluster_12: 8.355, file_cluster_7: 8.484, file_cluster_5: 10.594
- **Magnitude:** 69.14 | **LOC:** 327 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 6.133; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.5%), Guard Balance (formerly Safety Score) (63.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (38.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GreenletVectorHandler` **(Compute Cores)** (Impact: 17.0)
  * `x86_slp_get_third_oldest_handler` **(Type Conversions)** (Impact: 7.1)
  * `x86_slp_show_seh_chain` **(Type Conversions)** (Impact: 6.0)
  * `IS_ON_STACK` **(Type Conversions)** (Impact: 3.1)
  * `slp_switch` **(I/O & Config Routines)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 8`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.133
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.020833
  * `Imports (Out-Degree: 0):` windows.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `greenlet-3.3.2/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.238)
- **Top Global Matches:** file_cluster_7: 6.238, file_cluster_12: 8.794, file_cluster_14: 9.502
- **Magnitude:** 65.24 | **LOC:** 202 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 5.856; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (79.3%), Complexity Load (formerly Cognitive Load) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 65.55% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_find_platform_headers` **(Encapsulated Accessors)** (Impact: 1.1)
  * `_find_impl_headers` **(Encapsulated Accessors)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 31`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 5.856
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, glob, os, platform, setuptools, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `greenlet-3.3.2/src/greenlet/tests/test_generator.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.976)
- **Top Global Matches:** file_cluster_12: 5.976, file_cluster_15: 8.019, file_cluster_7: 8.546
- **Magnitude:** 63.74 | **LOC:** 60 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 5.856; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (69.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.9%), Connectivity (formerly Api Exposure) (10.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_generator` **(Compute Cores)** (Impact: 6.3)
  * `Yield` **(Defensive Guards)** (Impact: 4.6)
  * `__next__` **(Parameter Forwarders)** (Impact: 3.2)
  * `g` **(Parameter Forwarders)** (Impact: 3.0)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.856
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .TestCase, greenlet
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `greenlet-3.3.2/src/greenlet/tests/_test_extension_cpp.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.516)
- **Top Global Matches:** file_cluster_15: 5.516, file_cluster_11: 6.503, file_cluster_12: 6.689
- **Magnitude:** 62.9 | **LOC:** 230 | **CtrlFlow:** 7.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 5.856; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (6.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_exception_switch_recurse` **(Defensive Guards)** (Impact: 12.1)
  * `test_exception_switch_and_do_in_g2` **(Defensive Guards)** (Impact: 8.9)
    * *Intent:* /* test_exception_switch_and_do_in_g2(g2func) * - creates new greenlet g2 to run g2func * - switches...
  * `PyInit__test_extension_cpp` **(I/O & Config Routines)** (Impact: 4.2)
  * `test_exception_switch` **(Parameter Forwarders)** (Impact: 3.9)
    * *Intent:* /* test_exception_switch(int depth) * - recurses depth times * - switches to parent inside try/catch...
  * `py_test_exception_throw_nonstd` **(Parameter Forwarders)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.856
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` greenlet.h, greenlet_compiler_compat.hpp, exception, stdexcept
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `greenlet-3.3.2/src/greenlet/CObjects.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.023)
- **Top Global Matches:** file_cluster_15: 5.023, file_cluster_11: 6.609, file_cluster_17: 7.573
- **Magnitude:** 58.26 | **LOC:** 158 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 6.093; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (51.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.2%), Mutation Surface (formerly State Flux) (33.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PyGreenlet_Switch` **(Compute Cores)** (Impact: 10.9)
  * `PyGreenlet_New` **(Defensive Guards)** (Impact: 8.4)
  * `PyGreenlet_Throw` **(Defensive Guards)** (Impact: 5.2)
  * `Extern_PyGreenlet_MAIN` **(Parameter Forwarders)** (Impact: 3.3)
  * `Extern_PyGreenlet_ACTIVE` **(Parameter Forwarders)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.093
  * `Betweenness (structural):` 3.4e-05 | `Closeness (structural):` 0.01
  * `Imports (Out-Degree: 8):` PyGreenlet.hpp, TThreadStateDestroy.cpp, greenlet_exceptions.hpp, greenlet_internal.hpp, greenlet_refs.hpp
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `greenlet-3.3.2/src/greenlet/tests/test_extension_interface.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.664)
- **Top Global Matches:** file_cluster_12: 7.664, file_cluster_7: 8.353, file_cluster_5: 9.779
- **Magnitude:** 50.22 | **LOC:** 116 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 5.856; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.1%), Connectivity (formerly Api Exposure) (11.9%), Complexity Load (formerly Cognitive Load) (4.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_throw` **(Defensive Guards)** (Impact: 2.5)
  * `test_setparent` **(Parameter Forwarders)** (Impact: 2.3)
    * *Intent:* # pylint:disable=disallowed-name def foo(): def bar(): greenlet.getcurrent().parent.switch() # This ...
  * `test_instance_of_wrong_type` **(Type Conversions)** (Impact: 2.0)
  * `test_non_traceback_param` **(Type Conversions)** (Impact: 1.9)
  * `test_not_throwable` **(Type Conversions)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.856
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .TestCase, ._test_extension, __future__, greenlet, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `greenlet-3.3.2/src/greenlet/tests/test_tracing.py` (PYTHON) | Magnitude: 128.16 | Delta: **0.127** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 197), Structural Keywords (return/def/void/export) (structural_boundaries: 71), Calls & Signatures With Arguments (args: 33), Function Declarations (func_start: 33)
- `greenlet-3.3.2/src/greenlet/platform/switch_x86_msvc.h` (CPP) | Magnitude: 69.14 | Delta: **0.129** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), Pointers & Addressing (pointers: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Preprocessor Directives & Macros (macros: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `greenlet-3.3.2/benchmarks/chain.py` (PYTHON) | Magnitude: 194.26 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 162), State Mutation (state_mutation: 50), Variable Declarations (core_var_decl: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `greenlet-3.3.2/src/greenlet/platform/switch_arm32_gcc.h` (CPP) | Magnitude: 4.16 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 23), Space Indentation (indent_spaces: 22), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 14), Inline Assembly (inline_asm: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `greenlet-3.3.2/src/greenlet/tests/fail_clearing_run_switches.py` (PYTHON) | Magnitude: 19.84 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: State Mutation (state_mutation: 9), Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 6)
- `greenlet-3.3.2/src/greenlet/platform/switch_aarch64_gcc.h` (CPP) | Magnitude: 4.64 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Inline Assembly (inline_asm: 7), Preprocessor Directives & Macros (macros: 4), Tab Indentation (indent_tabs: 4)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `greenlet-3.3.2/src/greenlet/TUserGreenlet.cpp` -> **Severity: 0.554** (Bridge: 0.0058 * Flux: 95.5931%)
- `greenlet-3.3.2/src/greenlet/greenlet_internal.hpp` -> **Severity: 0.272** (Bridge: 0.0039 * Flux: 69.5467%)
- `greenlet-3.3.2/src/greenlet/greenlet_slp_switch.hpp` -> **Severity: 0.226** (Bridge: 0.0076 * Flux: 29.7018%)
- `greenlet-3.3.2/src/greenlet/TGreenlet.cpp` -> **Severity: 0.14** (Bridge: 0.0016 * Flux: 88.7033%)
- `greenlet-3.3.2/src/greenlet/TThreadState.hpp` -> **Severity: 0.133** (Bridge: 0.0023 * Flux: 56.5096%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `greenlet-3.3.2/src/greenlet/__init__.py` -> **Severity: 18.432** (Embedded: 0.2304 * Error Risk: 80.0%)
- `greenlet-3.3.2/src/greenlet/tests/__init__.py` -> **Severity: 9.076** (Embedded: 0.14 * Error Risk: 64.8309%)
- `greenlet-3.3.2/src/greenlet/greenlet_refs.hpp` -> **Severity: 8.28** (Embedded: 0.1667 * Error Risk: 49.6794%)
- `greenlet-3.3.2/src/greenlet/greenlet_exceptions.hpp` -> **Severity: 6.906** (Embedded: 0.1423 * Error Risk: 48.5421%)
- `greenlet-3.3.2/src/greenlet/tests/leakcheck.py` -> **Severity: 6.885** (Embedded: 0.09 * Error Risk: 76.4987%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `greenlet-3.3.2/src/greenlet/tests/__init__.py` -> **Severity: 3910.531** (Blast Radius: 47.338 * Doc Risk: 82.6087%)
- `greenlet-3.3.2/src/greenlet/greenlet_cpython_compat.hpp` -> **Severity: 3598.4** (Blast Radius: 35.984 * Doc Risk: 100.0%)
- `greenlet-3.3.2/src/greenlet/TGreenlet.hpp` -> **Severity: 3487.212** (Blast Radius: 37.098 * Doc Risk: 94.0%)
- `greenlet-3.3.2/src/greenlet/greenlet_refs.hpp` -> **Severity: 3036.512** (Blast Radius: 30.576 * Doc Risk: 99.3103%)
- `greenlet-3.3.2/src/greenlet/greenlet_exceptions.hpp` -> **Severity: 2661.563** (Blast Radius: 28.663 * Doc Risk: 92.8571%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2471 call pairs -- scoped 23.6%, unique 0.0%, ambiguous 5.0%, external 71.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1291 | 12.9% | 0.0% | 1.2% | 85.9% |
| cpp | 1115 | 37.4% | 0.0% | 9.6% | 53.0% |
| c | 45 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 20 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 46 source files by call graph, 39 headers by include count, 16 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `greenlet-3.3.2/src/greenlet/TGreenlet.cpp` | 4 | 7 | 7 |
| `greenlet-3.3.2/src/greenlet/TStackState.cpp` | 3 (+1 possible) | 4 | 4 |
| `greenlet-3.3.2/src/greenlet/TPythonState.cpp` | 2 (+1 possible) | 4 | 2 |
| `greenlet-3.3.2/src/greenlet/TGreenletGlobals.cpp` | 1 | 2 | 1 |

| Header | Files that include it |
|---|---|
| `greenlet-3.3.2/src/greenlet/TGreenlet.hpp` | 12 |
| `greenlet-3.3.2/src/greenlet/greenlet_internal.hpp` | 10 |
| `greenlet-3.3.2/src/greenlet/greenlet_refs.hpp` | 10 |
| `greenlet-3.3.2/src/greenlet/greenlet_compiler_compat.hpp` | 9 |
| `greenlet-3.3.2/src/greenlet/greenlet_thread_support.hpp` | 7 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| glib | 3 | 4 | 3 |
| objgraph | 1 | 1 | 0 |
| psutil | 1 | 1 | 0 |
| pyperf | 1 | 1 | 0 |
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
