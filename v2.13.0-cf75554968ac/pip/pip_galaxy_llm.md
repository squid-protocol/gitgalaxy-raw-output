# ARCHITECTURAL_BRIEF: pip
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/pypa/pip.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 620 analyzed artifact(s), 88766 LOC.
- **Load-bearing artifact:** `tests/lib/__init__.py` -- 84 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/pip/_vendor/rich/console.py` -- pulls in 52 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/pip/_vendor/pkg_resources/__init__.py` at magnitude 2499.88 (structural weight, not risk).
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
| Total Artifacts | 1017 |
| Analyzed Artifacts (Scanned) | 620 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 397 |
| Total LOC | 88766 |
| Volatility Index | 0.013 |
| % Scanned of codebase = | 61.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5566 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1767 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 24.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.9674 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 36 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 511 | 88167 | 82.4% |
| MARKDOWN | 44 | 0 | 7.1% |
| PLAINTEXT | 39 | 0 | 6.3% |
| HTML | 14 | 98 | 2.3% |
| YAML | 10 | 499 | 1.6% |
| M4 | 1 | 2 | 0.2% |
| C | 1 | 0 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 620 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 31%, Large Core Modules (2) 19%, Large Core Modules (3) 18%, Parameter Forwarders Files 7%, Many-Argument Workhorses Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 537 | 86.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 83 | 13.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 397*

**Composition by Extension & Reason:**
- `.py`: 124x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 6x Excluded (ignored directory: build), 2x Excluded (ignored directory: release)
- `.rst`: 76x Excluded (Unsupported Extension: '.rst')
- `.gz`: 53x Excluded (Explicitly Denied Extension: '.gz')
- `.whl`: 33x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (Unsupported Extension: '.whl')
- `no_extension`: 25x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cfg`: 13x Unsupported Format (.cfg), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.typed`: 8x Unsupported Format (.typed), 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.patch`: 8x Unsupported Format (.patch)
- `.exe`: 6x Excluded (Explicitly Denied Extension: '.exe')
- `.txt`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 23 LOC)
- `.toml`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Unsupported Extension: '.toml')
- `.zip`: 3x Excluded (Explicitly Denied Extension: '.zip')
- `.pending`: 3x Unsupported Format (.pending)
- `.yml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 2x Excluded (Explicitly Denied Extension: '.png')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 77.7 | 21.0 | 12.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 85.3 | 47.8 | 53.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.9 | 5.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 17.9 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 22.0 | 10.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 98.8 | 0.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 45.7 | 16.8 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 20.9 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 4.0 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 5.9 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 52.9 | 60.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 98.9 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1388 | 234 | 6 | `tests/functional/test_install.py` |
| cleanup | 880 | 193 | 4 | `tests/unit/test_req.py` |
| guards | 6173 | 365 | 29 | `src/pip/_vendor/pkg_resources/__init__.py` |
| danger | 2242 | 296 | 10 | `src/pip/_vendor/pkg_resources/__init__.py` |
| concurrency | 785 | 127 | 4 | `src/pip/_vendor/rich/segment.py` |
| connectivity | 5528 | 427 | 23 | `src/pip/_vendor/pkg_resources/__init__.py` |
| io | 1212 | 201 | 5 | `tests/functional/test_install.py` |
| crypto | 56 | 32 | 0 | `src/pip/_vendor/urllib3/util/ssl_.py` |
| ipc | 91 | 30 | 0 | `tests/lib/__init__.py` |
| time | 71 | 26 | 0 | `tests/unit/test_index.py` |
| serialization | 93 | 33 | 0 | `tests/functional/test_list.py` |
| regex | 177 | 56 | 0 | `src/pip/_vendor/pkg_resources/__init__.py` |
| events | 361 | 78 | 1 | `src/pip/_internal/req/req_uninstall.py` |
| tests | 3492 | 138 | 17 | `tests/unit/test_vcs.py` |
| docs | 3356 | 384 | 15 | `src/pip/_vendor/pkg_resources/__init__.py` |
| debt | 445 | 147 | 2 | `src/pip/_vendor/rich/_win32_console.py` |
| mutation | 33592 | 461 | 152 | `src/pip/_vendor/pkg_resources/__init__.py` |
| dead_code | 1834 | 164 | 8 | `tests/functional/test_install.py` |
| credential | 7 | 5 | 0 | `src/pip/_vendor/urllib3/util/url.py` |
| threat | 2 | 2 | 0 | `src/pip/_internal/utils/unpacking.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 61 | 20 | 0 | `src/pip/_vendor/rich/progress.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.6998**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/functional/test_install.py` (Hits: 71)
- `tests/functional/test_new_resolver.py` (Hits: 46)
- `tests/unit/test_req_file.py` (Hits: 45)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`tests/lib/__init__.py`) — 84 inbound connections
2. **exceptions.py** (`src/pip/_internal/exceptions.py`) — 81 inbound connections
3. **misc.py** (`src/pip/_internal/utils/misc.py`) — 70 inbound connections
4. **console.py** (`src/pip/_vendor/rich/console.py`) — 56 inbound connections
5. **text.py** (`src/pip/_vendor/rich/text.py`) — 34 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **console.py** (`src/pip/_vendor/rich/console.py`) — 52 outbound dependencies
2. **req_install.py** (`src/pip/_internal/req/req_install.py`) — 39 outbound dependencies
3. **__init__.py** (`src/pip/_vendor/pkg_resources/__init__.py`) — 38 outbound dependencies
4. **session.py** (`src/pip/_internal/network/session.py`) — 37 outbound dependencies
5. **build_env.py** (`src/pip/_internal/build_env.py`) — 35 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Stateful Encapsulated Methods)** (@ `src/pip/_vendor/rich/style.py`) -> Impact: **221.7** | LOC: 75
- `__init__` **(Stateful Encapsulated Methods)** (@ `src/pip/_vendor/rich/console.py`) -> Impact: **198.4** | LOC: 133
- `traverse` **(Many-Argument Workhorses)** (@ `src/pip/_vendor/rich/pretty.py`) -> Impact: **180.3** | LOC: 296
- `_traverse` **(Many-Argument Workhorses)** (@ `src/pip/_vendor/rich/pretty.py`) -> Impact: **152.6** | LOC: 252
  * *Intent:* """Walk the object depth first."""
- `urlopen` **(Many-Argument Workhorses)** (@ `src/pip/_vendor/urllib3/connectionpool.py`) -> Impact: **150.6** | LOC: 379
- `extract` **(Many-Argument Workhorses)** (@ `src/pip/_vendor/rich/traceback.py`) -> Impact: **145.4** | LOC: 189
- `_render` **(Many-Argument Workhorses)** (@ `src/pip/_vendor/rich/table.py`) -> Impact: **136.5** | LOC: 180
- `get_scheme` **(Many-Argument Workhorses)** (@ `src/pip/_internal/locations/__init__.py`) -> Impact: **132.6** | LOC: 164
- `call_subprocess` **(Many-Argument Workhorses)** (@ `src/pip/_internal/utils/subprocess.py`) -> Impact: **112.2** | LOC: 166
- `export_svg` **(Many-Argument Workhorses)** (@ `src/pip/_vendor/rich/console.py`) -> Impact: **108.7** | LOC: 250

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/pip/_vendor/rich` | 77 | 15794.68 | 31.88% | 4.99% |
| `tests/functional` | 67 | 7371.22 | 7.12% | 0.0% |
| `tests/unit` | 60 | 6669.8 | 8.69% | 0.0% |
| `src/pip/_vendor/urllib3` | 12 | 2903.2 | 29.93% | 8.9% |
| `src/pip/_internal/utils` | 26 | 2539.28 | 33.22% | 6.6% |
| `src/pip/_vendor/pkg_resources` | 1 | 2499.88 | 45.36% | 66.24% |
| `src/pip/_internal/req` | 8 | 2227.0 | 43.28% | 8.07% |
| `src/pip/_internal/commands` | 19 | 2099.62 | 37.03% | 25.42% |
| `src/pip/_vendor/urllib3/util` | 13 | 2087.48 | 37.92% | 9.87% |
| `tests/lib` | 15 | 2004.58 | 12.37% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/ISSUE_TEMPLATE/bug-report.yml` -> **99.8629%** Exposure
- `src/pip/_internal/resolution/resolvelib/requirements.py` -> **99.8388%** Exposure
- `src/pip/_vendor/urllib3/contrib/pyopenssl.py` -> **99.7743%** Exposure
- `src/pip/_internal/resolution/resolvelib/candidates.py` -> **98.6206%** Exposure
- `src/pip/_vendor/rich/bar.py` -> **98.1139%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `docs/html/conf.py` -> **100.0%** Exposure
- `docs/pip_sphinxext.py` -> **100.0%** Exposure
- `src/pip/_internal/build_env.py` -> **100.0%** Exposure
- `src/pip/_internal/cli/autocompletion.py` -> **100.0%** Exposure
- `src/pip/_internal/cli/index_command.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/functional/test_install.py` -> **119** Orphaned Functions | **0** Duplicates
- `tests/functional/test_new_resolver.py` -> **73** Orphaned Functions | **0** Duplicates
- `tests/unit/test_req_file.py` -> **68** Orphaned Functions | **0** Duplicates
- `tests/unit/test_req.py` -> **56** Orphaned Functions | **4** Duplicates
- `tests/unit/test_utils.py` -> **60** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `src/pip/_vendor/urllib3/contrib/_securetransport/low_level.py` -> **98.86%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `10` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3606` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/pip/_vendor/pkg_resources/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.728)
- **Top Global Matches:** file_cluster_5: 7.728, file_cluster_12: 7.865, file_cluster_16: 10.58
- **Magnitude:** 2499.88 | **LOC:** 3677 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **38**; blast radius 0.944; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.3%), Debt Markers (formerly Tech Debt) (66.2%)
- **Documentation Coverage:** 59.3478% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `insert_on` **(Many-Argument Workhorses)** (Impact: 50.6)
    * *Intent:* # FIXME: 'Distribution.insert_on' is too complex (13)
  * `_resolve_dist` **(Many-Argument Workhorses)** (Impact: 31.5)
  * `compatible_platforms` **(Compute Cores)** (Impact: 26.6)
    * *Intent:* """Can code for the `provided` platform run on the `required` platform? Returns true if either platf...
  * `find_plugins` **(Many-Argument Workhorses)** (Impact: 24.0)
  * `_extract_resource` **(Many-Argument Workhorses)** (Impact: 20.6)
    * *Intent:* # FIXME: 'ZipProvider._extract_resource' is too complex (12)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 288 instances
* *State Mutation (weighted view):* 1032
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 277`, Structural Keywords (return/def/void/export) `structural_boundaries: 691`, Calls & Signatures With Arguments `args: 283`, Function Declarations `func_start: 280`, Class / Struct Declarations `class_start: 34`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 56`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 456`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 9`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* File & Network I/O `io: 24`, Public / Exported Surface `api: 189`, Imports & Includes `import: 49`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 94`, Documentation Blocks `doc: 155`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.944
  * `Betweenness (structural):` 0.001654 | `Closeness (structural):` 0.091797
  * `Imports (Out-Degree: 4):` __future__, __main__, _imp, _typeshed, collections, email.parser, errno, functools...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/pip/_vendor/rich/console.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.129)
- **Top Global Matches:** file_cluster_5: 8.129, file_cluster_12: 8.73, file_cluster_4: 9.277
- **Magnitude:** 2146.66 | **LOC:** 2681 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **56** in-repo importer(s); it depends on **52**; blast radius 34.47; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.4%), Connectivity (formerly Api Exposure) (66.7%)
- **Documentation Coverage:** 46.0784% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 198.4)
  * `export_svg` **(Many-Argument Workhorses)** (Impact: 108.7)
  * `print` **(Many-Argument Workhorses)** (Impact: 79.1)
  * `_collect_renderables` **(Many-Argument Workhorses)** (Impact: 45.9)
  * `render_str` **(Many-Argument Workhorses)** (Impact: 44.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 248 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 857
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 237`, Structural Keywords (return/def/void/export) `structural_boundaries: 370`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 116`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, State Mutation `state_mutation: 361`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 96`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 54`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 116`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 34.47
  * `Betweenness (structural):` 0.030734 | `Closeness (structural):` 0.197738
  * `Imports (Out-Degree: 36):` ._emoji_replace, ._export_format, ._fileno, ._log_render, ._windows, .align, .color, .control...
  * `Imported By (In-Degree: 56):` (Excluded from Brief to save tokens)

### `src/pip/_vendor/rich/text.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.795)
- **Top Global Matches:** file_cluster_12: 7.795, file_cluster_5: 8.436, file_cluster_0: 8.845
- **Magnitude:** 1347.58 | **LOC:** 1362 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **34** in-repo importer(s); it depends on **21**; blast radius 14.215; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.7%), Connectivity (formerly Api Exposure) (81.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 46.4% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wrap` **(Many-Argument Workhorses)** (Impact: 39.1)
  * `divide` **(Many-Argument Workhorses)** (Impact: 35.1)
    * *Intent:* """Divide text in to a number of lines at given offsets. Args: offsets (Iterable[int]): Offsets used...
  * `render` **(Many-Argument Workhorses)** (Impact: 28.9)
    * *Intent:* """Render the text as Segments. Args: console (Console): Console instance. end (Optional[str], optio...
  * `split` **(Many-Argument Workhorses)** (Impact: 24.5)
  * `highlight_regex` **(Many-Argument Workhorses)** (Impact: 24.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 215 instances
* *State Mutation (weighted view):* 688
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 174`, Structural Keywords (return/def/void/export) `structural_boundaries: 178`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 258`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 62`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 56`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.215
  * `Betweenness (structural):` 0.006733 | `Closeness (structural):` 0.189324
  * `Imports (Out-Degree: 15):` ._loop, ._pick, ._wrap, .align, .ansi, .cells, .console, .containers...
  * `Imported By (In-Degree: 34):` (Excluded from Brief to save tokens)

### `src/pip/_vendor/rich/progress.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.869)
- **Top Global Matches:** file_cluster_0: 7.869, file_cluster_5: 7.991, file_cluster_12: 8.421
- **Magnitude:** 1109.58 | **LOC:** 1716 | **CtrlFlow:** 11.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **32**; blast radius 0.843; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.2%), Connectivity (formerly Api Exposure) (59.7%)
- **Documentation Coverage:** 57.8947% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Many-Argument Workhorses)** (Impact: 47.3)
  * `open` **(Many-Argument Workhorses)** (Impact: 40.3)
  * `track` **(Many-Argument Workhorses)** (Impact: 27.7)
  * `reset` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `render` **(Compute Cores)** (Impact: 18.6)
    * *Intent:* """Show time remaining."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 123 instances
* *State Mutation (weighted view):* 450
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 279`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 204`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 90`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 79`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.843
  * `Betweenness (structural):` 0.001604 | `Closeness (structural):` 0.087922
  * `Imports (Out-Degree: 14):` .console, .filesize, .get_console, .highlighter, .jupyter, .live, .panel, .progress_bar...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/lib/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.436)
- **Top Global Matches:** file_cluster_12: 7.436, file_cluster_5: 7.669, file_cluster_4: 10.408
- **Magnitude:** 1055.4 | **LOC:** 1432 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **84** in-repo importer(s); it depends on **35**; blast radius 21.202; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (96.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (80.1%), Guard Balance (formerly Safety Score) (74.7%), Complexity Load (formerly Cognitive Load) (34.1%)
- **Documentation Coverage:** 96.9512% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assert_installed` **(Many-Argument Workhorses)** (Impact: 75.6)
  * `run` **(Many-Argument Workhorses)** (Impact: 61.0)
  * `diff_states` **(Many-Argument Workhorses)** (Impact: 26.1)
    * *Intent:* # FIXME ScriptTest does something similar, but only within a single # ProcResult; this generalizes i...
  * `create_basic_wheel_for_package` **(Many-Argument Workhorses)** (Impact: 22.7)
  * `pip_install_local` **(Many-Argument Workhorses)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 119 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 13
* *State Mutation (weighted view):* 422
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 253`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, Process Exit, Eval & Shell Execution `high_risk_execution: 16`, State Mutation `state_mutation: 184`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 38`, Public / Exported Surface `api: 81`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 23`, Test Assertions `test: 7`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.202
  * `Betweenness (structural):` 0.036448 | `Closeness (structural):` 0.135703
  * `Imports (Out-Degree: 14):` __future__, base64, collections.abc, contextlib, datetime, hashlib, io, json...
  * `Imported By (In-Degree: 84):` (Excluded from Brief to save tokens)

### `tests/functional/test_install.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.375)
- **Top Global Matches:** file_cluster_15: 7.375, file_cluster_12: 8.545, file_cluster_13: 8.639
- **Magnitude:** 976.74 | **LOC:** 2830 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **24**; blast radius 0.594; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (91.4%), Guard Balance (formerly Safety Score) (47.8%), Connectivity (formerly Api Exposure) (11.8%), Complexity Load (formerly Cognitive Load) (10.6%)
- **Documentation Coverage:** 81.9277% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_install_dry_run_nothing_installed` **(Defensive Guards)** (Impact: 15.0)
  * `test_pep518_uses_build_env` **(Many-Argument Workhorses)** (Impact: 11.0)
  * `test_install_sdist_links` **(Many-Argument Workhorses)** (Impact: 10.0)
  * `_test_install_editable_with_prefix` **(Stateful Encapsulated Methods)** (Impact: 8.9)
  * `test_install_builds_wheels` **(Type Conversions)** (Impact: 8.9)
    * *Intent:* # We need to use a subprocess to get the right value on Windows. res = script.run( "python", "-c", (...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 408
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 363`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 126`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 336`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 119`
* *Architecture:* File & Network I/O `io: 71`, Public / Exported Surface `api: 123`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 168`, Documentation Blocks `doc: 87`, Test Assertions `test: 158`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.594
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` __future__, collections.abc, hashlib, io, lzma, os, os.path, pathlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/pip/_vendor/rich/pretty.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.44)
- **Top Global Matches:** file_cluster_5: 9.44, file_cluster_12: 10.031, file_cluster_4: 10.363
- **Magnitude:** 962.82 | **LOC:** 1017 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **25**; blast radius 2.999; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.9%), Complexity Load (formerly Cognitive Load) (63.0%)
- **Documentation Coverage:** 56.9231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `traverse` **(Many-Argument Workhorses)** (Impact: 180.3)
  * `_traverse` **(Many-Argument Workhorses)** (Impact: 152.6)
    * *Intent:* """Walk the object depth first."""
  * `install` **(Many-Argument Workhorses)** (Impact: 25.0)
  * `_ipy_display_hook` **(Many-Argument Workhorses)** (Impact: 21.3)
  * `iter_tokens` **(Compute Cores)** (Impact: 18.0)
    * *Intent:* """Generate tokens for this node."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 105 instances
* *State Mutation (weighted view):* 352
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, State Mutation `state_mutation: 142`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 24`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.999
  * `Betweenness (structural):` 0.001075 | `Closeness (structural):` 0.144756
  * `Imports (Out-Degree: 11):` ._loop, ._pick, .abc, .cells, .console, .get_console, .highlighter, .jupyter...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `src/pip/_vendor/rich/table.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.48)
- **Top Global Matches:** file_cluster_4: 7.48, file_cluster_6: 9.576, file_cluster_12: 13.502
- **Magnitude:** 948.26 | **LOC:** 1007 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **19**; blast radius 4.258; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.4%), Connectivity (formerly Api Exposure) (48.2%)
- **Documentation Coverage:** 56.8627% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_render` **(Many-Argument Workhorses)** (Impact: 136.5)
  * `_calculate_column_widths` **(Many-Argument Workhorses)** (Impact: 61.1)
  * `_get_cells` **(Many-Argument Workhorses)** (Impact: 52.8)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 40.2)
  * `_collapse_widths` **(Stateful Encapsulated Methods)** (Impact: 33.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 116 instances
* *State Mutation (weighted view):* 412
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 121`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 180`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 43`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.258
  * `Betweenness (structural):` 0.002972 | `Closeness (structural):` 0.140716
  * `Imports (Out-Degree: 16):` ._loop, ._pick, ._ratio, ._timer, .align, .box, .console, .errors...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `src/pip/_vendor/rich/style.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.268)
- **Top Global Matches:** file_cluster_5: 8.268, file_cluster_12: 9.466, file_cluster_4: 9.8
- **Magnitude:** 840.86 | **LOC:** 793 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **10**; blast radius 10.971; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.3%), Connectivity (formerly Api Exposure) (58.6%)
- **Documentation Coverage:** 29.2683% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 221.7)
  * `__str__` **(Compute Cores)** (Impact: 51.7)
    * *Intent:* """Re-generate style definition from attributes."""
  * `_make_ansi_codes` **(Stateful Encapsulated Methods)** (Impact: 28.1)
    * *Intent:* """Generate ANSI codes for this style. Args: color_system (ColorSystem): Color system. Returns: str:...
  * `parse` **(Defensive Guards)** (Impact: 24.0)
    * *Intent:* """Parse a style definition. Args: style_definition (str): A string containing a style. Raises: erro...
  * `get_html_style` **(Compute Cores)** (Impact: 22.5)
    * *Intent:* """Get a CSS style rule."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 77 instances
* *State Mutation (weighted view):* 304
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 150`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 36`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.971
  * `Betweenness (structural):` 0.000942 | `Closeness (structural):` 0.164603
  * `Imports (Out-Degree: 4):` .color, .errors, .repr, .terminal_theme, functools, operator, pickle, random...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `src/pip/_vendor/tomli/_parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.029)
- **Top Global Matches:** file_cluster_5: 8.029, file_cluster_12: 8.3, file_cluster_7: 10.35
- **Magnitude:** 824.34 | **LOC:** 778 | **CtrlFlow:** 20.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 9.009; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.5%), Complexity Load (formerly Cognitive Load) (61.0%)
- **Documentation Coverage:** 91.1765% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_value` **(Many-Argument Workhorses)** (Impact: 41.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 31.8)
  * `parse_inline_table` **(Many-Argument Workhorses)** (Impact: 19.5)
  * `parse_basic_str` **(Defensive Guards)** (Impact: 19.5)
  * `loads` **(Defensive Guards)** (Impact: 19.0)
    * *Intent:* """Parse TOML from a string."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 138 instances
* *State Mutation (weighted view):* 433
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 157`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 37`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.009
  * `Betweenness (structural):` 0.001344 | `Closeness (structural):` 0.096389
  * `Imports (Out-Degree: 2):` ._re, ._types, __future__, collections.abc, sys, types, typing, warnings
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/pip/_vendor/urllib3/packages/six.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.669)
- **Top Global Matches:** file_cluster_12: 6.669, file_cluster_15: 7.254, file_cluster_16: 7.866
- **Magnitude:** 805.4 | **LOC:** 1077 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **10**; blast radius 4.677; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.7%), Complexity Load (formerly Cognitive Load) (70.2%)
- **Documentation Coverage:** 76.1905% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `print_` **(Defensive Guards)** (Impact: 42.6)
    * *Intent:* """The new-style print function for Python 2.4 and 2.5."""
  * `__init__` **(Many-Argument Workhorses)** (Impact: 22.0)
  * `ensure_str` **(Defensive Guards)** (Impact: 15.1)
    * *Intent:* """Coerce *s* to `str`. For Python 2: - `unicode` -> encoded to `str` - `str` -> `str` For Python 3:...
  * `_update_wrapper` **(Stateful Encapsulated Methods)** (Impact: 9.8)
    * *Intent:* # This does exactly the same what the :func:`py3:functools.update_wrapper` # function does on Python...
  * `__new__` **(Compute Cores)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 131 instances
* *State Mutation (weighted view):* 440
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 104`, Structural Keywords (return/def/void/export) `structural_boundaries: 188`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 178`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 59`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 25`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.113701
  * `Imports (Out-Degree: 0):` StringIO, __future__, functools, importlib.util, io, itertools, operator, struct...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `src/pip/_vendor/urllib3/response.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.938)
- **Top Global Matches:** file_cluster_16: 6.938, file_cluster_12: 7.249, file_cluster_15: 7.397
- **Magnitude:** 762.08 | **LOC:** 880 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **14**; blast radius 1.035; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.5%), Debt Markers (formerly Tech Debt) (64.3%)
- **Documentation Coverage:** 67.0886% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 46.9)
  * `read_chunked` **(Many-Argument Workhorses)** (Impact: 33.5)
    * *Intent:* """ Similar to :meth:`HTTPResponse.read`, but with an additional parameter: ``decode_content``. :par...
  * `read` **(Many-Argument Workhorses)** (Impact: 32.6)
    * *Intent:* """ Similar to :meth:`http.client.HTTPResponse.read`, but with two additional parameters: ``decode_c...
  * `_fp_read` **(Stateful Encapsulated Methods)** (Impact: 28.3)
    * *Intent:* """ Read a response with the thought that reading the number of bytes larger than can fit in a 32-bi...
  * `_init_length` **(Many-Argument Workhorses)** (Impact: 19.9)
    * *Intent:* """ Set initial length value for Response content if available. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 110 instances
* *State Mutation (weighted view):* 352
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 132`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 34`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.035
  * `Betweenness (structural):` 0.001165 | `Closeness (structural):` 0.112767
  * `Imports (Out-Degree: 6):` ._collections, .connection, .exceptions, .packages, .util, .util.response, __future__, contextlib...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/pip/_internal/index/package_finder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.986)
- **Top Global Matches:** file_cluster_12: 7.986, file_cluster_5: 8.679, file_cluster_0: 8.758
- **Magnitude:** 721.86 | **LOC:** 1126 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **34**; blast radius 3.018; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.4%), Complexity Load (formerly Cognitive Load) (55.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (51.0%)
- **Documentation Coverage:** 89.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `evaluate_link` **(Many-Argument Workhorses)** (Impact: 61.7)
    * *Intent:* """ Determine whether a link is a candidate for installation. :return: A tuple (result, detail), whe...
  * `find_requirement` **(Many-Argument Workhorses)** (Impact: 35.0)
  * `filter_unallowed_hashes` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `find_all_candidates` **(Many-Argument Workhorses)** (Impact: 21.9)
    * *Intent:* """Find all available InstallationCandidate for project_name This checks index_urls and find_links. ...
  * `get_applicable_candidates` **(Many-Argument Workhorses)** (Impact: 19.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 93 instances
* *State Mutation (weighted view):* 330
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 185`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 144`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 27`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.018
  * `Betweenness (structural):` 0.013999 | `Closeness (structural):` 0.128637
  * `Imports (Out-Degree: 21):` __future__, collections.abc, dataclasses, datetime, enum, functools, itertools, logging...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `src/pip/_vendor/rich/traceback.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.894)
- **Top Global Matches:** file_cluster_4: 8.894, file_cluster_6: 10.948, file_cluster_5: 13.039
- **Magnitude:** 678.04 | **LOC:** 900 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **25**; blast radius 2.83; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.3%), Connectivity (formerly Api Exposure) (52.8%)
- **Documentation Coverage:** 90.2439% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `extract` **(Many-Argument Workhorses)** (Impact: 145.4)
  * `_render_stack` **(Many-Argument Workhorses)** (Impact: 42.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 42.6)
  * `install` **(Many-Argument Workhorses)** (Impact: 41.3)
  * `__rich_console__` **(Many-Argument Workhorses)** (Impact: 31.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 57 instances
* *State Mutation (weighted view):* 225
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 111`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.83
  * `Betweenness (structural):` 0.002777 | `Closeness (structural):` 0.158067
  * `Imports (Out-Degree: 13):` ._loop, .columns, .console, .constrain, .highlighter, .panel, .pretty, .scope...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/pip/_internal/resolution/resolvelib/factory.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.904)
- **Top Global Matches:** file_cluster_4: 6.904, file_cluster_12: 10.497, file_cluster_5: 11.069
- **Magnitude:** 673.02 | **LOC:** 857 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **29**; blast radius 1.085; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.9%), Complexity Load (formerly Cognitive Load) (66.3%)
- **Documentation Coverage:** 90.2439% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_installation_error` **(Many-Argument Workhorses)** (Impact: 55.9)
  * `find_candidates` **(Many-Argument Workhorses)** (Impact: 46.2)
  * `_iter_found_candidates` **(Many-Argument Workhorses)** (Impact: 44.7)
  * `_report_single_requirement_conflict` **(Many-Argument Workhorses)** (Impact: 37.1)
  * `_make_requirements_from_install_req` **(Many-Argument Workhorses)** (Impact: 28.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 82 instances
* *State Mutation (weighted view):* 266
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 151`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 102`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.085
  * `Betweenness (structural):` 0.002113 | `Closeness (structural):` 0.077101
  * `Imports (Out-Degree: 19):` .base, .candidates, .found_candidates, .requirements, __future__, collections.abc, contextlib, functools...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/pip/_vendor/rich/syntax.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.713)
- **Top Global Matches:** file_cluster_4: 6.713, file_cluster_12: 9.826, file_cluster_16: 10.23
- **Magnitude:** 670.92 | **LOC:** 986 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **27**; blast radius 2.061; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.1%), Complexity Load (formerly Cognitive Load) (39.0%)
- **Documentation Coverage:** 44.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_syntax` **(Many-Argument Workhorses)** (Impact: 70.8)
  * `highlight` **(Many-Argument Workhorses)** (Impact: 42.2)
  * `guess_lexer` **(Defensive Guards)** (Impact: 16.0)
    * *Intent:* """Guess the alias of the Pygments lexer to use based on a path and an optional string of code. If c...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 13.8)
  * `_apply_stylized_ranges` **(Stateful Encapsulated Methods)** (Impact: 13.7)
    * *Intent:* """ Apply stylized ranges to a text instance, using the given code to determine the right portion to...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 103 instances
* *State Mutation (weighted view):* 347
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 84`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 141`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 24`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 28`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.061
  * `Betweenness (structural):` 0.000234 | `Closeness (structural):` 0.128303
  * `Imports (Out-Degree: 11):` ._loop, .cells, .color, .console, .jupyter, .measure, .segment, .style...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/pip/_vendor/rich/segment.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.212)
- **Top Global Matches:** file_cluster_0: 8.212, file_cluster_5: 8.376, file_cluster_12: 8.889
- **Magnitude:** 621.58 | **LOC:** 753 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **13**; blast radius 7.793; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.9%), Connectivity (formerly Api Exposure) (77.5%)
- **Documentation Coverage:** 46.9388% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `divide` **(Many-Argument Workhorses)** (Impact: 31.4)
  * `adjust_line_length` **(Many-Argument Workhorses)** (Impact: 29.1)
  * `split_and_crop_lines` **(Many-Argument Workhorses)** (Impact: 28.7)
  * `_split_cells` **(Many-Argument Workhorses)** (Impact: 22.3)
    * *Intent:* """Split a segment in to two at a given cell position. Note that splitting a double-width character,...
  * `apply_style` **(Many-Argument Workhorses)** (Impact: 19.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 91 instances
* *State Mutation (weighted view):* 298
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 93`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 116`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.793
  * `Betweenness (structural):` 0.001006 | `Closeness (structural):` 0.161786
  * `Imports (Out-Degree: 6):` .cells, .console, .repr, .style, enum, functools, itertools, logging...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `src/pip/_internal/req/req_install.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.288)
- **Top Global Matches:** file_cluster_16: 7.288, file_cluster_12: 7.601, file_cluster_15: 7.812
- **Magnitude:** 614.86 | **LOC:** 829 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **32** in-repo importer(s); it depends on **39**; blast radius 8.968; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (70.1%), Guard Balance (formerly Safety Score) (65.8%)
- **Documentation Coverage:** 67.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 61.7)
  * `check_if_exists` **(Compute Cores)** (Impact: 22.6)
    * *Intent:* """Find an installed distribution that satisfies or conflicts with this requirement, and set self.sa...
  * `archive` **(Many-Argument Workhorses)** (Impact: 22.4)
    * *Intent:* """Saves archive to provided build_dir. Used for saving downloaded VCS requirements as part of `pip ...
  * `__str__` **(Compute Cores)** (Impact: 18.1)
  * `ensure_build_location` **(Many-Argument Workhorses)** (Impact: 15.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 77 instances
* *State Mutation (weighted view):* 261
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 193`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 107`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 38`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 16`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.968
  * `Betweenness (structural):` 0.029802 | `Closeness (structural):` 0.161327
  * `Imports (Out-Degree: 22):` __future__, collections.abc, functools, logging, optparse, os, pathlib, pip._internal.build_env...
  * `Imported By (In-Degree: 32):` (Excluded from Brief to save tokens)

### `src/pip/_vendor/urllib3/connectionpool.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.917)
- **Top Global Matches:** file_cluster_4: 6.917, file_cluster_16: 7.428, file_cluster_12: 7.781
- **Magnitude:** 606.66 | **LOC:** 1141 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **25**; blast radius 1.251; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.7%), Complexity Load (formerly Cognitive Load) (44.8%)
- **Documentation Coverage:** 43.9024% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `urlopen` **(Many-Argument Workhorses)** (Impact: 150.6)
  * `_make_request` **(Many-Argument Workhorses)** (Impact: 28.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `_raise_timeout` **(Stateful Encapsulated Methods)** (Impact: 14.6)
    * *Intent:* """Is the error actually a timeout? Will raise a ReadTimeout or pass"""
  * `is_same_host` **(Compute Cores)** (Impact: 13.1)
    * *Intent:* """ Check if the given ``url`` is a member of the same host as this connection pool. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 66 instances
* *State Mutation (weighted view):* 245
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 113`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 11`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 21`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.251
  * `Betweenness (structural):` 0.005345 | `Closeness (structural):` 0.111599
  * `Imports (Out-Degree: 17):` ._collections, .connection, .exceptions, .packages, .packages.backports.weakref_finalize, .packages.six.moves, .request, .response...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `tests/functional/test_new_resolver.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.586)
- **Top Global Matches:** file_cluster_15: 7.586, file_cluster_16: 8.078, file_cluster_13: 8.476
- **Magnitude:** 595.52 | **LOC:** 2547 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.594; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (49.4%), Connectivity (formerly Api Exposure) (10.4%), Complexity Load (formerly Cognitive Load) (6.5%)
- **Documentation Coverage:** 98.6928% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_new_resolver_presents_messages_when_backtracking_a_lot` **(Defensive Guards)** (Impact: 16.2)
  * `test_new_resolver_dont_backtrack_on_conflicting_constraints_on_extras` **(Many-Argument Workhorses)** (Impact: 12.5)
  * `test_new_resolver_succeeds_on_matching_constraint_and_requirement` **(Many-Argument Workhorses)** (Impact: 12.3)
  * `test_new_resolver_lazy_fetch_candidates` **(Many-Argument Workhorses)** (Impact: 10.7)
  * `test_new_resolver_direct_url_equivalent` **(Many-Argument Workhorses)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 191
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 161`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 147`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 73`
* *Architecture:* File & Network I/O `io: 46`, Public / Exported Surface `api: 75`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 53`, Documentation Blocks `doc: 12`, Test Assertions `test: 111`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.594
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` os, pathlib, pytest, sys, tests.conftest, tests.lib, tests.lib.venv, tests.lib.wheel...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/pip/_internal/operations/install/wheel.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.293)
- **Top Global Matches:** file_cluster_5: 7.293, file_cluster_12: 7.991, file_cluster_7: 10.534
- **Magnitude:** 580.8 | **LOC:** 746 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **31**; blast radius 1.018; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.9%), Complexity Load (formerly Cognitive Load) (73.2%)
- **Documentation Coverage:** 81.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_install_wheel` **(Many-Argument Workhorses)** (Impact: 89.3)
  * `message_about_scripts_not_on_PATH` **(Compute Cores)** (Impact: 24.7)
    * *Intent:* """Determine if any scripts are not on PATH and format a warning. Returns a warning message if one o...
  * `get_csv_rows_for_installed` **(Many-Argument Workhorses)** (Impact: 23.5)
  * `get_console_script_specs` **(Compute Cores)** (Impact: 20.6)
    * *Intent:* """ Given the mapping from entrypoint name to callable, return the relevant console script specs. ""...
  * `is_entrypoint_wrapper` **(Compute Cores)** (Impact: 9.2)
    * *Intent:* # EP, EP.exe and EP-script.py are scripts generated for # entry point EP by setuptools path = file.d...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 75 instances
* *State Mutation (weighted view):* 282
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 149`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 132`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 31`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 12`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.018
  * `Betweenness (structural):` 0.000571 | `Closeness (structural):` 0.115288
  * `Imports (Out-Degree: 11):` __future__, base64, collections, collections.abc, compileall, contextlib, csv, email.message...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/pip/_internal/req/req_uninstall.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.102)
- **Top Global Matches:** file_cluster_5: 8.102, file_cluster_12: 8.816, file_cluster_4: 10.554
- **Magnitude:** 510.96 | **LOC:** 640 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **17**; blast radius 1.293; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.7%), Complexity Load (formerly Cognitive Load) (44.1%)
- **Documentation Coverage:** 52.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_dist` **(Many-Argument Workhorses)** (Impact: 64.9)
  * `compress_for_output_listing` **(Type Conversions)** (Impact: 19.3)
    * *Intent:* """Returns a tuple of 2 sets of which paths to display to user The first set contains paths that wou...
  * `compress_for_rename` **(Type Conversions)** (Impact: 15.7)
    * *Intent:* """Returns a set containing the paths that need to be renamed. This set may include directories when...
  * `remove` **(Many-Argument Workhorses)** (Impact: 13.4)
    * *Intent:* """Remove paths in ``self._paths`` with confirmation (unless ``auto_confirm`` is True)."""
  * `remove` **(Stateful Encapsulated Methods)** (Impact: 12.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 65 instances
* *State Mutation (weighted view):* 212
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 82`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 23`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.293
  * `Betweenness (structural):` 0.00096 | `Closeness (structural):` 0.115972
  * `Imports (Out-Degree: 10):` __future__, collections.abc, functools, importlib.util, os, pip._internal.exceptions, pip._internal.locations, pip._internal.metadata...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/pip/_internal/exceptions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.161)
- **Top Global Matches:** file_cluster_12: 6.161, file_cluster_15: 6.609, file_cluster_16: 7.479
- **Magnitude:** 509.66 | **LOC:** 972 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **81** in-repo importer(s); it depends on **26**; blast radius 31.143; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (98.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.2%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__rich_console__` **(Many-Argument Workhorses)** (Impact: 26.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 14.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 9.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 219
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 168`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 109`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 51`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 43`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 31.143
  * `Betweenness (structural):` 0.061559 | `Closeness (structural):` 0.2041
  * `Imports (Out-Degree: 10):` __future__, collections.abc, configparser, contextlib, hashlib, itertools, locale, logging...
  * `Imported By (In-Degree: 81):` (Excluded from Brief to save tokens)

### `src/pip/_internal/req/req_file.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.869)
- **Top Global Matches:** file_cluster_12: 7.869, file_cluster_4: 7.938, file_cluster_5: 8.659
- **Magnitude:** 490.12 | **LOC:** 635 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **20**; blast radius 1.614; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.2%), Connectivity (formerly Api Exposure) (57.0%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_option_line` **(Many-Argument Workhorses)** (Impact: 67.3)
  * `_parse_and_recurse` **(Many-Argument Workhorses)** (Impact: 29.4)
  * `join_lines` **(Defensive Guards)** (Impact: 15.5)
    * *Intent:* """Joins a line ending in '\' with the previous line (except when following comments). The joined li...
  * `handle_requirement_line` **(Many-Argument Workhorses)** (Impact: 13.7)
  * `_decode_req_file` **(Stateful Encapsulated Methods)** (Impact: 13.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 74 instances
* *State Mutation (weighted view):* 245
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 97`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 22`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.614
  * `Betweenness (structural):` 0.001512 | `Closeness (structural):` 0.098255
  * `Imports (Out-Degree: 7):` __future__, codecs, collections.abc, dataclasses, locale, logging, optparse, os...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `tests/unit/test_req_file.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.162)
- **Top Global Matches:** file_cluster_12: 7.162, file_cluster_15: 8.172, file_cluster_13: 8.959
- **Magnitude:** 486.24 | **LOC:** 1083 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 40.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 0.594; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (83.8%), Guard Balance (formerly Safety Score) (40.3%), Connectivity (formerly Api Exposure) (12.8%), Complexity Load (formerly Cognitive Load) (10.3%)
- **Documentation Coverage:** 93.9394% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_line` **(Many-Argument Workhorses)** (Impact: 9.8)
  * `parse_reqfile` **(Many-Argument Workhorses)** (Impact: 9.2)
  * `test_relative_local_find_links` **(Many-Argument Workhorses)** (Impact: 8.8)
  * `test_relative_http_nested_req_files` **(Defensive Guards)** (Impact: 8.2)
  * `test_absolute_http_nested_req_file_in_local` **(Defensive Guards)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 280`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 117`, Unreferenced Definitions `unreferenced_by_name: 68`
* *Architecture:* File & Network I/O `io: 45`, Public / Exported Surface `api: 88`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 105`, Documentation Blocks `doc: 24`, Test Assertions `test: 113`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.594
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` __future__, codecs, collections, collections.abc, logging, optparse, os, pathlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `docs/pip_sphinxext.py` (PYTHON) | Magnitude: 307.58 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 236), State Mutation (state_mutation: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 75), Variable Declarations (core_var_decl: 68)
- `tests/unit/test_pep517.py` (PYTHON) | Magnitude: 7.42 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 19), Space Indentation (indent_spaces: 17), Defensive Checks (assert/try/guards) (safety: 6), Imports & Includes (import: 6)
- `tests/unit/test_req_uninstall.py` (PYTHON) | Magnitude: 230.38 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 328), Structural Keywords (return/def/void/export) (structural_boundaries: 89), State Mutation (state_mutation: 61), Variable Declarations (core_var_decl: 57)
- `src/pip/_internal/cli/main.py` (PYTHON) | Magnitude: 12.74 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Imports & Includes (import: 11), Variable Declarations (core_var_decl: 6)
- `src/pip/_internal/commands/hash.py` (PYTHON) | Magnitude: 28.22 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/unit/test_network_utils.py` (PYTHON) | Magnitude: 16.3 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 12), State Mutation (state_mutation: 10), Test Assertions (test: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/pip/_internal/index/sources.py` (PYTHON) | Magnitude: 180.76 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 171), Structural Keywords (return/def/void/export) (structural_boundaries: 74), State Mutation (state_mutation: 34), Variable Declarations (core_var_decl: 31)
- `src/pip/_internal/utils/temp_dir.py` (PYTHON) | Magnitude: 183.24 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 144), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Variable Declarations (core_var_decl: 38), State Mutation (state_mutation: 36)
- `src/pip/_vendor/urllib3/contrib/_securetransport/bindings.py` (PYTHON) | Magnitude: 2.77 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 322), State Mutation (state_mutation: 251), Variable Declarations (core_var_decl: 119), PascalCase Names (design_pascal_case: 43)
- `src/pip/_internal/req/req_file.py` (PYTHON) | Magnitude: 490.12 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 362), Variable Declarations (core_var_decl: 101), State Mutation (state_mutation: 97), Structural Keywords (return/def/void/export) (structural_boundaries: 90)
- `tests/unit/test_target_python.py` (PYTHON) | Magnitude: 33.0 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 30), State Mutation (state_mutation: 12), Test Assertions (test: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/functional/test_install_vcs_git.py` (PYTHON) | Magnitude: 224.42 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 285), Variable Declarations (core_var_decl: 133), snake_case Names (design_snake_case: 125), State Mutation (state_mutation: 91)
- `tests/unit/test_packaging.py` (PYTHON) | Magnitude: 19.68 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Test Assertions (test: 6), Imports & Includes (import: 5)
- `tests/functional/test_lock.py` (PYTHON) | Magnitude: 46.08 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 191), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Variable Declarations (core_var_decl: 22), snake_case Names (design_snake_case: 22)
- `tests/functional/test_list.py` (PYTHON) | Magnitude: 259.1 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 595), Structural Keywords (return/def/void/export) (structural_boundaries: 173), Defensive Checks (assert/try/guards) (safety: 121), Variable Declarations (core_var_decl: 87)
- `tests/unit/test_index.py` (PYTHON) | Magnitude: 390.46 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 804), Variable Declarations (core_var_decl: 275), snake_case Names (design_snake_case: 274), Structural Keywords (return/def/void/export) (structural_boundaries: 153)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `tests/functional/test_install_upgrade.py` (PYTHON) | Magnitude: 136.06 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 240), Structural Keywords (return/def/void/export) (structural_boundaries: 64), Variable Declarations (core_var_decl: 52), snake_case Names (design_snake_case: 52)
- `tests/functional/test_install_reqs.py` (PYTHON) | Magnitude: 362.68 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 655), Variable Declarations (core_var_decl: 147), snake_case Names (design_snake_case: 147), Structural Keywords (return/def/void/export) (structural_boundaries: 118)
- `tests/functional/test_pip_runner_script.py` (PYTHON) | Magnitude: 5.74 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 6), Imports & Includes (import: 4), Variable Declarations (core_var_decl: 4)
- `tests/functional/test_check.py` (PYTHON) | Magnitude: 117.76 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 248), Variable Declarations (core_var_decl: 94), snake_case Names (design_snake_case: 94), Structural Keywords (return/def/void/export) (structural_boundaries: 62)
- `src/pip/_internal/cli/progress_bars.py` (PYTHON) | Magnitude: 102.98 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 101), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Variable Declarations (core_var_decl: 30), snake_case Names (design_snake_case: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/pip/_internal/utils/entrypoints.py` (PYTHON) | Magnitude: 54.58 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 13), State Mutation (state_mutation: 12)
- `tests/functional/test_hash.py` (PYTHON) | Magnitude: 17.52 | Delta: **0.14** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/unit/test_cache.py` (PYTHON) | Magnitude: 51.34 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 38), State Mutation (state_mutation: 31), Variable Declarations (core_var_decl: 31)
- `src/pip/_internal/commands/completion.py` (PYTHON) | Magnitude: 28.04 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Variable Declarations (core_var_decl: 22), snake_case Names (design_snake_case: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/pip/_internal/locations/_sysconfig.py` (PYTHON) | Magnitude: 168.96 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 97), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Variable Declarations (core_var_decl: 34), Branches & Conditionals (branch: 32)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `tests/functional/test_truststore.py` (PYTHON) | Magnitude: 11.4 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Test Assertions (test: 5), Calls & Signatures With Arguments (args: 3)
- `src/pip/_internal/req/pep723.py` (PYTHON) | Magnitude: 30.2 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 13), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 7)
- `src/pip/_vendor/rich/live.py` (PYTHON) | Magnitude: 276.14 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 279), Structural Keywords (return/def/void/export) (structural_boundaries: 95), State Mutation (state_mutation: 54), Branches & Conditionals (branch: 49)
- `src/pip/_vendor/pkg_resources/__init__.py` (PYTHON) | Magnitude: 2499.88 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1944), Structural Keywords (return/def/void/export) (structural_boundaries: 691), State Mutation (state_mutation: 456), Variable Declarations (core_var_decl: 427)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `src/pip/_vendor/rich/json.py` (PYTHON) | Magnitude: 67.28 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Variable Declarations (core_var_decl: 44), snake_case Names (design_snake_case: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 22)
- `tests/functional/test_install_format_control.py` (PYTHON) | Magnitude: 30.96 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 14)
- `src/pip/_vendor/platformdirs/android.py` (PYTHON) | Magnitude: 135.28 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 127), Structural Keywords (return/def/void/export) (structural_boundaries: 72), Variable Declarations (core_var_decl: 38), snake_case Names (design_snake_case: 37)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/pip/_vendor/rich/_wrap.py` (PYTHON) | Magnitude: 93.08 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), State Mutation (state_mutation: 20), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 19)
- `src/pip/_internal/utils/urls.py` (PYTHON) | Magnitude: 36.86 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 11), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `noxfile.py` -> Churn: **92.08%** | Cog Load: 45.1321% | Debt: 78.8108%
- `src/pip/_internal/resolution/legacy/resolver.py` -> Churn: **51.22%** | Cog Load: 50.7811% | Debt: 0.0%
- `src/pip/_internal/index/package_finder.py` -> Churn: **50.99%** | Cog Load: 55.06% | Debt: 0.0%
- `src/pip/_internal/req/constructors.py` -> Churn: **50.38%** | Cog Load: 50.9501% | Debt: 8.5075%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/pip/_internal/index/package_finder.py` -> **Damian Shaw** (100.0% isolated ownership) | Magnitude: 721.86
- `src/pip/_internal/resolution/resolvelib/factory.py` -> **Damian Shaw** (100.0% isolated ownership) | Magnitude: 673.02
- `src/pip/_internal/exceptions.py` -> **Richard Si** (100.0% isolated ownership) | Magnitude: 509.66
- `src/pip/_internal/operations/prepare.py` -> **Richard Si** (100.0% isolated ownership) | Magnitude: 469.48
- `tests/unit/test_index.py` -> **Damian Shaw** (100.0% isolated ownership) | Magnitude: 390.46

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/pip/_internal/exceptions.py` -> **Severity: 6.156** (Bridge: 0.0616 * Flux: 99.9993%)
- `src/pip/_vendor/rich/console.py` -> **Severity: 3.073** (Bridge: 0.0307 * Flux: 100.0%)
- `src/pip/_internal/req/req_install.py` -> **Severity: 2.98** (Bridge: 0.0298 * Flux: 100.0%)
- `src/pip/_internal/build_env.py` -> **Severity: 2.688** (Bridge: 0.0269 * Flux: 100.0%)
- `src/pip/_internal/utils/misc.py` -> **Severity: 1.839** (Bridge: 0.0184 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/pip/_vendor/rich/text.py` -> **Severity: 15.473** (Embedded: 0.1893 * Error Risk: 81.7263%)
- `src/pip/_internal/utils/misc.py` -> **Severity: 14.775** (Embedded: 0.2007 * Error Risk: 73.6005%)
- `src/pip/_vendor/rich/console.py` -> **Severity: 14.507** (Embedded: 0.1977 * Error Risk: 73.363%)
- `src/pip/_vendor/rich/markup.py` -> **Severity: 14.279** (Embedded: 0.1825 * Error Risk: 78.252%)
- `src/pip/_internal/exceptions.py` -> **Severity: 13.303** (Embedded: 0.2041 * Error Risk: 65.1776%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/pip/_internal/exceptions.py` -> **Severity: 2802.87** (Blast Radius: 31.143 * Doc Risk: 90.0%)
- `tests/lib/__init__.py` -> **Severity: 2055.559** (Blast Radius: 21.202 * Doc Risk: 96.9512%)
- `src/pip/_vendor/rich/console.py` -> **Severity: 1588.322** (Blast Radius: 34.47 * Doc Risk: 46.0784%)
- `src/pip/_internal/utils/misc.py` -> **Severity: 1455.796** (Blast Radius: 28.388 * Doc Risk: 51.2821%)
- `src/pip/_internal/utils/compat.py` -> **Severity: 1278.134** (Blast Radius: 19.172 * Doc Risk: 66.6667%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 259 literal sites + 1 sites through wrappers = 260
- **`panics_and_aborts`:** 730 literal sites + 6 sites through wrappers = 736

- `read_wheel_metadata_file` (function, panics_and_aborts, primitive): 3 call sites in 3 files -- `src/pip/_internal/utils/wheel.py`
- `bar` (function, debug_prints, primitive): 1 call sites in 1 files -- `src/pip/_vendor/rich/traceback.py`
- `build_sdist` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `src/pip/_vendor/pyproject_hooks/_in_process/_in_process.py`
- `raise_from` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `src/pip/_vendor/urllib3/packages/six.py`
- `req_error_context` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `src/pip/_internal/operations/install/wheel.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 20078 call pairs -- scoped 42.6%, unique 0.0%, ambiguous 15.8%, external 41.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 20078 | 42.6% | 0.0% | 15.8% | 41.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 415 source files by call graph, 0 headers by include count, 205 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/pip/_internal/utils/logging.py` | 80 | 139 | 353 |
| `src/pip/_vendor/rich/progress.py` | 74 | 151 | 250 |
| `src/pip/_internal/utils/misc.py` | 65 (+3 possible) | 157 | 212 |
| `src/pip/_vendor/rich/text.py` | 58 (+126 possible) | 96 | 155 |
| `src/pip/_vendor/rich/_win32_console.py` | 56 | 210 | 152 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 110 | 110 | 0 |
| setuptools | 30 | 31 | 0 |
| typing_extensions | 7 | 7 | 0 |
| IPython | 3 | 3 | 0 |
| _ssl | 3 | 3 | 0 |
| _typeshed | 3 | 3 | 0 |
| _pytest | 2 | 3 | 0 |
| cryptography | 2 | 9 | 0 |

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
