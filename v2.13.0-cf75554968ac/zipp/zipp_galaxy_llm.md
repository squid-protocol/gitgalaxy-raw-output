# ARCHITECTURAL_BRIEF: zipp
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
- **Scope:** 27 analyzed artifact(s), 1038 LOC.
- **Load-bearing artifact:** `zipp-3.23.0/zipp/__init__.py` -- 2 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `zipp-3.23.0/tests/test_path.py` -- pulls in 15 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `zipp-3.23.0/tests/test_path.py` at magnitude 358.94 (structural weight, not risk).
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
| Total Artifacts | 45 |
| Analyzed Artifacts (Scanned) | 27 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 18 |
| Total LOC | 1038 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 60.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4286 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.096 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.9744 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 6 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 20 | 928 | 74.1% |
| PLAINTEXT | 4 | 0 | 14.8% |
| YAML | 2 | 110 | 7.4% |
| MARKDOWN | 1 | 0 | 3.7% |

## 4.1 SOURCE ENCODINGS
All 27 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 56%, Parameter Forwarders Files 19%, Declarative / Non-Code 7%, Type Conversions Files 7%, Encapsulated Accessors Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 22 | 81.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 5 | 18.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 18*

**Composition by Extension & Reason:**
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.rst`: 4x Excluded (Unsupported Extension: '.rst')
- `.ini`: 3x Excluded (Unsupported Extension: '.ini')
- `.toml`: 3x Excluded (Unsupported Extension: '.toml')
- `.yaml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 43.6 | 8.3 | 4.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 68.3 | 39.9 | 52.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 98.8 | 6.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.6 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 71.4 | 19.8 | 7.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 26.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 43.3 | 45.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 42 | 8 | 4 | `zipp-3.23.0/tests/test_path.py` |
| cleanup | 28 | 3 | 0 | `zipp-3.23.0/tests/test_path.py` |
| guards | 129 | 9 | 2 | `zipp-3.23.0/tests/test_path.py` |
| danger | 27 | 11 | 1 | `zipp-3.23.0/tests/test_path.py` |
| concurrency | 1 | 1 | 0 | `zipp-3.23.0/zipp/__init__.py` |
| connectivity | 140 | 12 | 10 | `zipp-3.23.0/tests/test_path.py` |
| io | 93 | 4 | 3 | `zipp-3.23.0/tests/test_path.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 2 | 1 | 0 | `zipp-3.23.0/tests/compat/py313.py` |
| serialization | 2 | 1 | 0 | `zipp-3.23.0/tests/test_path.py` |
| regex | 5 | 3 | 0 | `zipp-3.23.0/zipp/glob.py` |
| events | 0 | 0 | 0 | - |
| tests | 86 | 3 | 0 | `zipp-3.23.0/tests/test_path.py` |
| docs | 53 | 9 | 2 | `zipp-3.23.0/tests/test_path.py` |
| debt | 3 | 1 | 0 | `zipp-3.23.0/.github/workflows/main.yml` |
| mutation | 445 | 16 | 34 | `zipp-3.23.0/tests/test_path.py` |
| dead_code | 6 | 2 | 0 | `zipp-3.23.0/tests/test_complexity.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `zipp-3.23.0/tests/test_path.py` (Hits: 78)
- `zipp-3.23.0/zipp/__init__.py` (Hits: 9)
- `zipp-3.23.0/.github/workflows/main.yml` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`zipp-3.23.0/zipp/__init__.py`) — 2 inbound connections
2. **overlay.py** (`zipp-3.23.0/zipp/compat/overlay.py`) — 2 inbound connections
3. **_support.py** (`zipp-3.23.0/tests/_support.py`) — 1 inbound connections
4. **_test_params.py** (`zipp-3.23.0/tests/_test_params.py`) — 1 inbound connections
5. **py310.py** (`zipp-3.23.0/tests/compat/py310.py`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_path.py** (`zipp-3.23.0/tests/test_path.py`) — 15 outbound dependencies
2. **__init__.py** (`zipp-3.23.0/zipp/__init__.py`) — 12 outbound dependencies
3. **test_complexity.py** (`zipp-3.23.0/tests/test_complexity.py`) — 10 outbound dependencies
4. **overlay.py** (`zipp-3.23.0/zipp/compat/overlay.py`) — 5 outbound dependencies
5. **main.yml** (`zipp-3.23.0/.github/workflows/main.yml`) — 3 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `open` **(Many-Argument Workhorses)** (@ `zipp-3.23.0/zipp/__init__.py`) -> Impact: **18.1** | LOC: 19
  * *Intent:* """ Open this entry as text or binary following the semantics of ``pathlib.Path.open()`` by passing arguments through to io.TextIOWrapper(). """
- `_for_archive` **(Stateful Encapsulated Methods)** (@ `zipp-3.23.0/tests/compat/py313.py`) -> Impact: **8.0** | LOC: 21
  * *Intent:* """Resolve suitable defaults from the archive. Resolve the date_time, compression attributes, and external attributes to suitable defaults as used by ...
- `make` **(Defensive Guards)** (@ `zipp-3.23.0/zipp/__init__.py`) -> Impact: **7.8** | LOC: 17
  * *Intent:* """ Given a source (filename or zipfile), return an appropriate CompleteDirs subclass. """
- `restrict_rglob` **(Compute Cores)** (@ `zipp-3.23.0/zipp/glob.py`) -> Impact: **7.6** | LOC: 13
  * *Intent:* """ Raise ValueError if ** appears in anything but a full path segment. >>> Translator().translate('**foo') Traceback (most recent call last): ... Val...
- `getinfo` **(Defensive Guards)** (@ `zipp-3.23.0/zipp/__init__.py`) -> Impact: **5.7** | LOC: 10
  * *Intent:* """ Supplement getinfo for implied dirs. """
- `resolve_dir` **(Compute Cores)** (@ `zipp-3.23.0/zipp/__init__.py`) -> Impact: **5.6** | LOC: 9
  * *Intent:* """ If the name represents a directory, return that name as a directory (with the trailing slash). """
- `parent` **(Annotated & Test Methods)** (@ `zipp-3.23.0/zipp/__init__.py`) -> Impact: **4.6** | LOC: 7
- `make_zip_path` **(Parameter Forwarders)** (@ `zipp-3.23.0/tests/test_complexity.py`) -> Impact: **4.5** | LOC: 10
  * *Intent:* """ Construct a Path with width files at every level of depth. """
- `parameterize` **(Type Conversions)** (@ `zipp-3.23.0/tests/_test_params.py`) -> Impact: **4.4** | LOC: 19
  * *Intent:* """ Decorate a test method to run it as a set of subtests. Modeled after pytest.parametrize. """
- `_extract_text_encoding` **(Encapsulated Accessors)** (@ `zipp-3.23.0/zipp/__init__.py`) -> Impact: **4.4** | LOC: 8
  * *Intent:* # compute stack level so that the caller of the caller sees any warning. is_pypy = sys.implementation.name == 'pypy' # PyPy no longer special cased af...

*Function archetypes referenced above:*
  * **Annotated & Test Methods**: n/a
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Encapsulated Accessors**: getters/setters and private-scope accessors
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Parameter Forwarders**: thin, many-argument glue that forwards to other code
  * **Stateful Encapsulated Methods**: n/a
  * **Type Conversions**: cast- and conversion-heavy function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `zipp-3.23.0/tests` | 6 | 465.04 | 7.5% | 0.0% |
| `zipp-3.23.0/zipp` | 3 | 308.48 | 22.37% | 0.0% |
| `zipp-3.23.0/tests/compat` | 5 | 95.8 | 7.05% | 0.0% |
| `zipp-3.23.0/zipp/compat` | 4 | 42.44 | 4.01% | 0.0% |
| `zipp-3.23.0/docs` | 1 | 29.0 | 0.0% | 0.0% |
| `zipp-3.23.0/.github/workflows` | 1 | 14.28 | 8.54% | 98.76% |
| `zipp-3.23.0/.github` | 1 | 10.52 | 0.0% | 0.0% |
| `zipp-3.23.0` | 2 | 9.46 | 5.75% | 18.88% |
| `zipp-3.23.0/zipp.egg-info` | 4 | 4.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `zipp-3.23.0/.github/workflows/main.yml` -> **98.7639%** Exposure
- `zipp-3.23.0/conftest.py` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `zipp-3.23.0/zipp/__init__.py` -> **99.9998%** Exposure
- `zipp-3.23.0/zipp/glob.py` -> **99.9932%** Exposure
- `zipp-3.23.0/docs/conf.py` -> **99.9665%** Exposure
- `zipp-3.23.0/zipp/compat/overlay.py` -> **68.9974%** Exposure
- `zipp-3.23.0/conftest.py` -> **50.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `zipp-3.23.0/tests/test_complexity.py` -> **5** Orphaned Functions | **0** Duplicates
- `zipp-3.23.0/.github/workflows/main.yml` -> **0** Orphaned Functions | **3** Duplicates
- `zipp-3.23.0/conftest.py` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `63` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `zipp-3.23.0/tests/test_path.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.925)
- **Top Global Matches:** file_cluster_12: 7.925, file_cluster_13: 9.848, file_cluster_7: 9.99
- **Magnitude:** 358.94 | **LOC:** 665 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **15**; blast radius 50.319; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (71.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.7%), Complexity Load (formerly Cognitive Load) (20.2%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_iterdir_and_types` **(Defensive Guards)** (Impact: 4.2)
  * `test_mutability` **(Defensive Guards)** (Impact: 4.1)
    * *Intent:* """ If the underlying zipfile is changed, the Path object should reflect that change. """
  * `test_glob_recursive` **(Type Conversions)** (Impact: 3.8)
  * `test_read_does_not_close` **(Annotated & Test Methods)** (Impact: 3.7)
  * `test_joinpath_constant_time` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* """ Ensure joinpath on items in zipfile is linear time. """
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 9 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 153
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 219`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 135`
* *Architecture:* File & Network I/O `io: 78`, Public / Exported Surface `api: 62`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 98`, Documentation Blocks `doc: 21`, Test Assertions `test: 72`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 50.319
  * `Betweenness (structural):` 0.015385 | `Closeness (structural):` 0.038462
  * `Imports (Out-Degree: 5):` ._test_params, .compat.py310, .compat.py313, .compat.py39.os_helper, contextlib, io, itertools, jaraco.functools...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zipp-3.23.0/zipp/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.195)
- **Top Global Matches:** file_cluster_15: 7.195, file_cluster_16: 7.312, file_cluster_13: 7.697
- **Magnitude:** 239.24 | **LOC:** 457 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 75.97; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 76.3158% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `open` **(Many-Argument Workhorses)** (Impact: 18.1)
    * *Intent:* """ Open this entry as text or binary following the semantics of ``pathlib.Path.open()`` by passing ...
  * `make` **(Defensive Guards)** (Impact: 7.8)
    * *Intent:* """ Given a source (filename or zipfile), return an appropriate CompleteDirs subclass. """
  * `getinfo` **(Defensive Guards)** (Impact: 5.7)
    * *Intent:* """ Supplement getinfo for implied dirs. """
  * `resolve_dir` **(Compute Cores)** (Impact: 5.6)
    * *Intent:* """ If the name represents a directory, return that name as a directory (with the trailing slash). "...
  * `parent` **(Annotated & Test Methods)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 33`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 36`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 75.97
  * `Betweenness (structural):` 0.024615 | `Closeness (structural):` 0.102564
  * `Imports (Out-Degree: 3):` ._functools, .compat.py310, .glob, functools, io, itertools, pathlib, posixpath...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `zipp-3.23.0/zipp/glob.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.837)
- **Top Global Matches:** file_cluster_15: 5.837, file_cluster_11: 7.906, file_cluster_13: 7.925
- **Magnitude:** 59.62 | **LOC:** 117 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 48.725; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (58.2%), Connectivity (formerly Api Exposure) (54.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `restrict_rglob` **(Compute Cores)** (Impact: 7.6)
    * *Intent:* """ Raise ValueError if ** appears in anything but a full path segment. >>> Translator().translate('...
  * `replace` **(Parameter Forwarders)** (Impact: 4.0)
    * *Intent:* """ Perform the replacements for a match from :func:`separate`. """
  * `star_not_empty` **(Parameter Forwarders)** (Impact: 4.0)
    * *Intent:* """ Ensure that * will not match an empty segment. """
  * `__init__` **(Type Conversions)** (Impact: 3.6)
  * `handle_segment` **(Parameter Forwarders)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 48.725
  * `Betweenness (structural):` 0.007692 | `Closeness (structural):` 0.087413
  * `Imports (Out-Degree: 1):` .compat.py313, os, re
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zipp-3.23.0/tests/test_complexity.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.041)
- **Top Global Matches:** file_cluster_10: 7.041, file_cluster_13: 7.351, file_cluster_15: 8.557
- **Magnitude:** 53.08 | **LOC:** 108 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 27.2; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.8%), Complexity Load (formerly Cognitive Load) (18.2%), Connectivity (formerly Api Exposure) (10.2%)
- **Documentation Coverage:** 77.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_zip_path` **(Parameter Forwarders)** (Impact: 4.5)
    * *Intent:* """ Construct a Path with width files at every level of depth. """
  * `test_implied_dirs_performance` **(Annotated & Test Methods)** (Impact: 3.3)
  * `make_names` **(Parameter Forwarders)** (Impact: 2.9)
    * *Intent:* """ >>> list(TestComplexity.make_names(1)) ['a'] >>> list(TestComplexity.make_names(2)) ['a', 'b'] >...
  * `make_deep_paths` **(Annotated & Test Methods)** (Impact: 1.8)
  * `make_deep_path` **(Annotated & Test Methods)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 10`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 2`, Test Assertions `test: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 27.2
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ._support, io, itertools, jaraco.functools, math, more_itertools, re, string...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zipp-3.23.0/tests/compat/py313.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.355)
- **Top Global Matches:** file_cluster_16: 7.355, file_cluster_2: 7.7, file_cluster_15: 8.043
- **Magnitude:** 35.4 | **LOC:** 34 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 35.754; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (68.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (23.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_for_archive` **(Stateful Encapsulated Methods)** (Impact: 8.0)
    * *Intent:* """Resolve suitable defaults from the archive. Resolve the date_time, compression attributes, and ex...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 35.754
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.051282
  * `Imports (Out-Degree: 0):` os, sys, time
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zipp-3.23.0/docs/conf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.31)
- **Top Global Matches:** file_cluster_12: 6.31, file_cluster_2: 6.999, file_cluster_7: 7.506
- **Magnitude:** 29.0 | **LOC:** 67 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 27.2; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 13`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 27.2
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zipp-3.23.0/tests/_test_params.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.387)
- **Top Global Matches:** file_cluster_13: 7.387, file_cluster_15: 8.792, file_cluster_11: 9.121
- **Magnitude:** 28.62 | **LOC:** 40 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 35.754; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (58.2%), Connectivity (formerly Api Exposure) (56.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (4.0%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parameterize` **(Type Conversions)** (Impact: 4.4)
    * *Intent:* """ Decorate a test method to run it as a set of subtests. Modeled after pytest.parametrize. """
  * `eval` **(Defensive Guards)** (Impact: 3.6)
  * `decorator` **(Type Conversions)** (Impact: 3.3)
  * `wrapped` **(Type Conversions)** (Impact: 3.1)
  * `wrap` **(Annotated & Test Methods)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 2 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 35.754
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.051282
  * `Imports (Out-Degree: 0):` functools, more_itertools, types
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zipp-3.23.0/zipp/compat/py313.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.055)
- **Top Global Matches:** file_cluster_10: 6.055, file_cluster_15: 7.102, file_cluster_11: 8.119
- **Magnitude:** 19.22 | **LOC:** 35 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 68.618; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (60.4%), Guard Balance (formerly Safety Score) (52.1%), Mutation Surface (formerly State Flux) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compose_two` **(Callbacks & Closures)** (Impact: 1.8)
  * `apply` **(Parameter Forwarders)** (Impact: 1.7)
    * *Intent:* # from jaraco.functools 4.1
  * `compose` **(Callbacks & Closures)** (Impact: 1.7)
    * *Intent:* # from jaraco.functools 4.1
  * `replace` **(Parameter Forwarders)** (Impact: 1.7)
  * `identity` **(Parameter Forwarders)** (Impact: 1.5)
    * *Intent:* # from jaraco.functools 4.1
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 68.618
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.081448
  * `Imports (Out-Degree: 0):` functools, sys
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zipp-3.23.0/tests/compat/py310.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.332)
- **Top Global Matches:** file_cluster_2: 4.332, file_cluster_17: 5.37, file_cluster_13: 5.824
- **Magnitude:** 17.12 | **LOC:** 10 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 35.754; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (21.5%), Complexity Load (formerly Cognitive Load) (4.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 35.754
  * `Betweenness (structural):` 0.003077 | `Closeness (structural):` 0.051282
  * `Imports (Out-Degree: 1):` .py38, importlib.resources.abc, sys
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zipp-3.23.0/tests/compat/py38.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 5.37)
- **Top Global Matches:** file_cluster_7: 5.37, file_cluster_14: 6.15, file_cluster_5: 10.146
- **Magnitude:** 17.12 | **LOC:** 10 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 57.59; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%), Complexity Load (formerly Cognitive Load) (4.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 57.59
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.057692
  * `Imports (Out-Degree: 0):` importlib.abc, importlib_resources.abc, sys
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zipp-3.23.0/tests/compat/py39.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.091)
- **Top Global Matches:** file_cluster_2: 4.091, file_cluster_17: 5.403, file_cluster_13: 6.072
- **Magnitude:** 15.64 | **LOC:** 11 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 27.2; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 27.2
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` jaraco.test.cpython, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zipp-3.23.0/.github/workflows/main.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.576)
- **Top Global Matches:** file_cluster_11: 5.576, file_cluster_2: 6.02, file_cluster_15: 6.816
- **Magnitude:** 14.28 | **LOC:** 132 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 27.2; role: Isolated/Orphan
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 27.2
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` checkout@v4, setup-python@v5, v1
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zipp-3.23.0/tests/write-alpharep.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.739)
- **Top Global Matches:** file_cluster_2: 4.739, file_cluster_17: 5.673, file_cluster_13: 6.207
- **Magnitude:** 11.04 | **LOC:** 4 | **CtrlFlow:** 50.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 27.2; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (2.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 27.2
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .test_path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zipp-3.23.0/.github/FUNDING.yml` (YAML | Tier 2)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 27.2
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zipp-3.23.0/tests/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 27.2
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zipp-3.23.0/tests/compat/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 27.2
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zipp-3.23.0/zipp/compat/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 27.2
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zipp-3.23.0/zipp/_functools.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.803)
- **Top Global Matches:** file_cluster_7: 6.803, file_cluster_12: 9.472, file_cluster_5: 9.859
- **Magnitude:** 9.62 | **LOC:** 21 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 48.725; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.1%), Mutation Surface (formerly State Flux) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (31.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `save_method_args` **(Annotated & Test Methods)** (Impact: 2.2)
    * *Intent:* # from jaraco.functools 4.0.2 """ Wrap a method such that when it is called, the args and kwargs are...
  * `wrapper` **(Parameter Forwarders)** (Impact: 2.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 48.725
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.087413
  * `Imports (Out-Degree: 0):` collections, functools
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zipp-3.23.0/conftest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.016)
- **Top Global Matches:** file_cluster_11: 5.016, file_cluster_15: 7.287, file_cluster_2: 7.437
- **Magnitude:** 8.46 | **LOC:** 14 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 27.2; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.1%), Mutation Surface (formerly State Flux) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 62.6625% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_future_flags` **(Interface Declarations)** (Impact: 2.2)
  * `pytest_configure` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 27.2
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` builtins, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zipp-3.23.0/zipp/compat/overlay.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.181)
- **Top Global Matches:** file_cluster_7: 7.181, file_cluster_12: 9.803, file_cluster_14: 10.237
- **Magnitude:** 7.72 | **LOC:** 38 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 47.313; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (69.0%), Guard Balance (formerly Safety Score) (54.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (34.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__hash__` **(Type Conversions)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 47.313
  * `Betweenness (structural):` 0.007692 | `Closeness (structural):` 0.086538
  * `Imports (Out-Degree: 1):` importlib, sys, types, zipfile, zipp
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `zipp-3.23.0/zipp/compat/py310.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.7)
- **Top Global Matches:** file_cluster_7: 6.7, file_cluster_14: 8.996, file_cluster_12: 9.693
- **Magnitude:** 4.98 | **LOC:** 14 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 48.725; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.3%), Mutation Surface (formerly State Flux) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (8.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_text_encoding` **(Encapsulated Accessors)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 48.725
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.087413
  * `Imports (Out-Degree: 0):` io, sys
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zipp-3.23.0/tests/_support.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 8.171)
- **Top Global Matches:** file_cluster_2: 8.171, file_cluster_15: 8.385, file_cluster_11: 8.445
- **Magnitude:** 2.84 | **LOC:** 10 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 38.759; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `import_or_skip` **(Defensive Guards)** (Impact: 1.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 38.759
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.038462
  * `Imports (Out-Degree: 0):` importlib, unittest
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zipp-3.23.0/SECURITY.md` (MARKDOWN | Tier 1)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 27.2
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zipp-3.23.0/zipp.egg-info/SOURCES.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 43 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 27.2
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zipp-3.23.0/zipp.egg-info/dependency_links.txt` (PLAINTEXT | Tier 1)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 27.2
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `zipp-3.23.0/zipp/__init__.py` (PYTHON) | Magnitude: 239.24 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 160), Structural Keywords (return/def/void/export) (structural_boundaries: 115), Calls & Signatures With Arguments (args: 45), Function Declarations (func_start: 45)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `zipp-3.23.0/zipp/__init__.py` -> **Severity: 2.461** (Bridge: 0.0246 * Flux: 99.9998%)
- `zipp-3.23.0/zipp/glob.py` -> **Severity: 0.769** (Bridge: 0.0077 * Flux: 99.9932%)
- `zipp-3.23.0/zipp/compat/overlay.py` -> **Severity: 0.531** (Bridge: 0.0077 * Flux: 68.9974%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `zipp-3.23.0/zipp/__init__.py` -> **Severity: 6.599** (Embedded: 0.1026 * Error Risk: 64.3388%)
- `zipp-3.23.0/zipp/glob.py` -> **Severity: 5.088** (Embedded: 0.0874 * Error Risk: 58.2107%)
- `zipp-3.23.0/zipp/compat/overlay.py` -> **Severity: 4.746** (Embedded: 0.0865 * Error Risk: 54.8419%)
- `zipp-3.23.0/zipp/compat/py310.py` -> **Severity: 4.744** (Embedded: 0.0874 * Error Risk: 54.2752%)
- `zipp-3.23.0/zipp/_functools.py` -> **Severity: 4.732** (Embedded: 0.0874 * Error Risk: 54.1334%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `zipp-3.23.0/zipp/compat/py313.py` -> **Severity: 6861.8** (Blast Radius: 68.618 * Doc Risk: 100.0%)
- `zipp-3.23.0/zipp/__init__.py` -> **Severity: 5797.711** (Blast Radius: 75.97 * Doc Risk: 76.3158%)
- `zipp-3.23.0/zipp/compat/py310.py` -> **Severity: 4872.5** (Blast Radius: 48.725 * Doc Risk: 100.0%)
- `zipp-3.23.0/zipp/compat/overlay.py` -> **Severity: 4731.3** (Blast Radius: 47.313 * Doc Risk: 100.0%)
- `zipp-3.23.0/tests/_support.py` -> **Severity: 3875.9** (Blast Radius: 38.759 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 426 call pairs -- scoped 23.5%, unique 0.0%, ambiguous 10.8%, external 65.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 426 | 23.5% | 0.0% | 10.8% | 65.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 13 source files by call graph, 0 headers by include count, 14 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `zipp-3.23.0/zipp/__init__.py` | 2 | 41 | 70 |
| `zipp-3.23.0/zipp/compat/py313.py` | 2 | 1 | 0 |
| `zipp-3.23.0/zipp/glob.py` | 1 (+1 possible) | 1 | 15 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| jaraco | 3 | 4 | 0 |
| more_itertools | 2 | 2 | 0 |
| importlib_resources | 1 | 1 | 0 |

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
