# ARCHITECTURAL_BRIEF: pytest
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
- **Scope:** 318 analyzed artifact(s), 63874 LOC.
- **Load-bearing artifact:** `pytest-9.0.2/src/pytest/__init__.py` -- 132 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pytest-9.0.2/src/_pytest/config/__init__.py` -- pulls in 45 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pytest-9.0.2/src/_pytest/terminal.py` at magnitude 1815.04 (structural weight, not risk).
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
| Total Artifacts | 626 |
| Analyzed Artifacts (Scanned) | 318 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 308 |
| Total LOC | 63874 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 50.8% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2361 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3858 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 11.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.3923 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 272 | 63218 | 85.5% |
| YAML | 14 | 592 | 4.4% |
| XML | 13 | 0 | 4.1% |
| PLAINTEXT | 10 | 0 | 3.1% |
| MARKDOWN | 4 | 0 | 1.3% |
| JSON | 2 | 12 | 0.6% |
| MAKEFILE | 1 | 27 | 0.3% |
| CSS | 1 | 18 | 0.3% |
| HTML | 1 | 7 | 0.3% |

## 4.1 SOURCE ENCODINGS
All 318 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 37%, Large Core Modules (2) 24%, Large Core Modules (3) 15%, Parameter Forwarders Files 11%, Declarative / Non-Code 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 304 | 95.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 14 | 4.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 308*

**Composition by Extension & Reason:**
- `.rst`: 270x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Unsupported Format (.undeterminable)
- `.png`: 8x Excluded (Explicitly Denied Extension: '.png')
- `.ini`: 7x Excluded (Unsupported Extension: '.ini')
- `.toml`: 2x Excluded (Unsupported Extension: '.toml'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yaml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.typed`: 2x Excluded (Unsupported Extension: '.typed')
- `.jpg`: 1x Excluded (Explicitly Denied Extension: '.jpg')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.feature`: 1x Excluded (Unsupported Extension: '.feature')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.2 | 14.7 | 3.2 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 88.6 | 35.8 | 45.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 8.2 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 87.0 | 15.5 | 7.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 24.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 30.8 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 67.9 | 87.5 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1104 | 105 | 11 | `pytest-9.0.2/testing/_py/test_local.py` |
| cleanup | 881 | 97 | 6 | `pytest-9.0.2/testing/test_recwarn.py` |
| guards | 6856 | 180 | 70 | `pytest-9.0.2/testing/_py/test_local.py` |
| danger | 1868 | 148 | 21 | `pytest-9.0.2/testing/python/raises_group.py` |
| concurrency | 370 | 65 | 5 | `pytest-9.0.2/src/_pytest/capture.py` |
| connectivity | 5829 | 247 | 62 | `pytest-9.0.2/testing/python/fixtures.py` |
| io | 1097 | 82 | 8 | `pytest-9.0.2/testing/test_capture.py` |
| crypto | 3 | 2 | 0 | `pytest-9.0.2/testing/_py/test_local.py` |
| ipc | 62 | 16 | 0 | `pytest-9.0.2/src/_pytest/pytester.py` |
| time | 28 | 9 | 0 | `pytest-9.0.2/src/_pytest/stepwise.py` |
| serialization | 22 | 13 | 0 | `pytest-9.0.2/testing/test_junitxml.py` |
| regex | 60 | 27 | 0 | `pytest-9.0.2/src/_pytest/pytester.py` |
| events | 39 | 8 | 0 | `pytest-9.0.2/testing/logging/test_fixture.py` |
| tests | 5166 | 201 | 48 | `pytest-9.0.2/testing/test_config.py` |
| docs | 3272 | 152 | 31 | `pytest-9.0.2/testing/python/fixtures.py` |
| debt | 390 | 83 | 4 | `pytest-9.0.2/src/_pytest/hookspec.py` |
| mutation | 24421 | 196 | 256 | `pytest-9.0.2/testing/_py/test_local.py` |
| dead_code | 3024 | 172 | 29 | `pytest-9.0.2/testing/_py/test_local.py` |
| credential | 0 | 0 | 0 | - |
| threat | 15 | 5 | 0 | `pytest-9.0.2/testing/test_assertrewrite.py` |
| ml_ai | 3 | 1 | 0 | `pytest-9.0.2/src/_pytest/python_api.py` |
| ui | 4 | 1 | 0 | `pytest-9.0.2/testing/code/test_excinfo.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.7165**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pytest-9.0.2/testing/test_capture.py` (Hits: 105)
- `pytest-9.0.2/testing/test_pathlib.py` (Hits: 80)
- `pytest-9.0.2/testing/test_collection.py` (Hits: 55)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`pytest-9.0.2/src/pytest/__init__.py`) — 132 inbound connections
2. **__init__.py** (`pytest-9.0.2/src/_pytest/config/__init__.py`) — 68 inbound connections
3. **python.py** (`pytest-9.0.2/src/_pytest/python.py`) — 66 inbound connections
4. **pytester.py** (`pytest-9.0.2/src/_pytest/pytester.py`) — 61 inbound connections
5. **monkeypatch.py** (`pytest-9.0.2/src/_pytest/monkeypatch.py`) — 46 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`pytest-9.0.2/src/_pytest/config/__init__.py`) — 45 outbound dependencies
2. **pytester.py** (`pytest-9.0.2/src/_pytest/pytester.py`) — 38 outbound dependencies
3. **python.py** (`pytest-9.0.2/src/_pytest/python.py`) — 35 outbound dependencies
4. **rewrite.py** (`pytest-9.0.2/src/_pytest/assertion/rewrite.py`) — 33 outbound dependencies
5. **__init__.py** (`pytest-9.0.2/src/pytest/__init__.py`) — 31 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_check_exceptions` **(Stateful Encapsulated Methods)** (@ `pytest-9.0.2/src/_pytest/raises.py`) -> Impact: **83.1** | LOC: 142
- `parametrize` **(Many-Argument Workhorses)** (@ `pytest-9.0.2/src/_pytest/python.py`) -> Impact: **80.2** | LOC: 189
- `assertrepr_compare` **(Many-Argument Workhorses)** (@ `pytest-9.0.2/src/_pytest/assertion/util.py`) -> Impact: **67.1** | LOC: 68
- `_getini_toml` **(Many-Argument Workhorses)** (@ `pytest-9.0.2/src/_pytest/config/__init__.py`) -> Impact: **62.4** | LOC: 83
- `matches` **(Stateful Encapsulated Methods)** (@ `pytest-9.0.2/src/_pytest/raises.py`) -> Impact: **58.1** | LOC: 122
- `make_numbered_dir` **(Many-Argument Workhorses)** (@ `pytest-9.0.2/src/_pytest/_py/path.py`) -> Impact: **57.0** | LOC: 160
- `_safe_repr` **(Many-Argument Workhorses)** (@ `pytest-9.0.2/src/_pytest/_io/pprint.py`) -> Impact: **56.7** | LOC: 57
- `_pprint_str` **(Many-Argument Workhorses)** (@ `pytest-9.0.2/src/_pytest/_io/pprint.py`) -> Impact: **56.5** | LOC: 56
- `_getini_ini` **(Many-Argument Workhorses)** (@ `pytest-9.0.2/src/_pytest/config/__init__.py`) -> Impact: **53.3** | LOC: 60
- `pytest_runtest_logreport` **(Many-Argument Workhorses)** (@ `pytest-9.0.2/src/_pytest/terminal.py`) -> Impact: **52.2** | LOC: 75

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pytest-9.0.2/src/_pytest` | 48 | 16873.98 | 43.04% | 18.52% |
| `pytest-9.0.2/testing` | 56 | 15591.06 | 10.35% | 0.0% |
| `pytest-9.0.2/testing/python` | 8 | 3465.84 | 6.93% | 0.0% |
| `pytest-9.0.2/src/_pytest/config` | 5 | 2263.56 | 30.54% | 1.67% |
| `pytest-9.0.2/src/_pytest/assertion` | 4 | 2069.16 | 53.0% | 10.84% |
| `pytest-9.0.2/src/_pytest/_py` | 3 | 1554.04 | 36.75% | 3.31% |
| `pytest-9.0.2/src/_pytest/_code` | 3 | 1547.4 | 32.1% | 4.79% |
| `pytest-9.0.2/testing/code` | 3 | 1466.38 | 27.32% | 0.0% |
| `pytest-9.0.2/testing/_py` | 1 | 1186.0 | 41.91% | 0.0% |
| `pytest-9.0.2/src/_pytest/_io` | 5 | 949.12 | 40.49% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pytest-9.0.2/src/_pytest/hookspec.py` -> **99.9673%** Exposure
- `pytest-9.0.2/src/_pytest/threadexception.py` -> **99.3307%** Exposure
- `pytest-9.0.2/src/_pytest/setupplan.py` -> **97.0688%** Exposure
- `pytest-9.0.2/src/_pytest/setuponly.py` -> **93.6719%** Exposure
- `pytest-9.0.2/src/_pytest/pastebin.py` -> **90.0777%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pytest-9.0.2/extra/get_issues.py` -> **100.0%** Exposure
- `pytest-9.0.2/scripts/generate-gh-release-notes.py` -> **100.0%** Exposure
- `pytest-9.0.2/scripts/update-plugin-list.py` -> **100.0%** Exposure
- `pytest-9.0.2/src/_pytest/_argcomplete.py` -> **100.0%** Exposure
- `pytest-9.0.2/src/_pytest/_code/code.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pytest-9.0.2/testing/_py/test_local.py` -> **173** Orphaned Functions | **0** Duplicates
- `pytest-9.0.2/testing/test_terminal.py` -> **154** Orphaned Functions | **0** Duplicates
- `pytest-9.0.2/testing/test_config.py` -> **143** Orphaned Functions | **4** Duplicates
- `pytest-9.0.2/testing/python/metafunc.py` -> **109** Orphaned Functions | **29** Duplicates
- `pytest-9.0.2/testing/test_assertion.py` -> **122** Orphaned Functions | **2** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1999` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pytest-9.0.2/src/_pytest/terminal.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.011)
- **Top Global Matches:** file_cluster_4: 8.011, file_cluster_12: 8.304, file_cluster_5: 9.211
- **Magnitude:** 1815.04 | **LOC:** 1764 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **29**; blast radius 8.553; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.6%), Complexity Load (formerly Cognitive Load) (64.5%)
- **Documentation Coverage:** 90.9574% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pytest_runtest_logreport` **(Many-Argument Workhorses)** (Impact: 52.2)
  * `short_test_summary` **(Compute Cores)** (Impact: 36.5)
  * `summary_warnings` **(Stateful Encapsulated Methods)** (Impact: 28.1)
  * `_printcollecteditems` **(Stateful Encapsulated Methods)** (Impact: 27.4)
  * `report_collect` **(Stateful Encapsulated Methods)** (Impact: 26.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 271 instances
* *State Mutation (weighted view):* 873
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 293`, Structural Keywords (return/def/void/export) `structural_boundaries: 310`, Calls & Signatures With Arguments `args: 105`, Function Declarations `func_start: 105`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 331`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 20`, Public / Exported Surface `api: 78`, Imports & Includes `import: 48`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.553
  * `Betweenness (structural):` 0.007345 | `Closeness (structural):` 0.269871
  * `Imports (Out-Degree: 18):` __future__, _pytest, _pytest._code, _pytest._code.code, _pytest._io, _pytest._io.wcwidth, _pytest._version, _pytest.compat...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `pytest-9.0.2/src/_pytest/_py/path.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.741)
- **Top Global Matches:** file_cluster_12: 6.741, file_cluster_5: 8.879, file_cluster_7: 9.462
- **Magnitude:** 1477.68 | **LOC:** 1476 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **25**; blast radius 6.133; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.4%), Connectivity (formerly Api Exposure) (71.9%)
- **Documentation Coverage:** 42.0168% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_numbered_dir` **(Many-Argument Workhorses)** (Impact: 57.0)
  * `pyimport` **(Many-Argument Workhorses)** (Impact: 40.4)
    * *Intent:* """Return path as an imported python module. If modname is None, look for the containing package and...
  * `sysfind` **(Many-Argument Workhorses)** (Impact: 40.3)
    * *Intent:* """Return a path object found by looking at the systems underlying PATH specification. If the checke...
  * `copy` **(Many-Argument Workhorses)** (Impact: 28.6)
    * *Intent:* """Copy path to target. If mode is True, will copy permission from path to target. If stat is True, ...
  * `_evaluate` **(Stateful Encapsulated Methods)** (Impact: 24.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 191 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 612
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 218`, Structural Keywords (return/def/void/export) `structural_boundaries: 367`, Calls & Signatures With Arguments `args: 122`, Function Declarations `func_start: 119`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 230`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 37`, Public / Exported Surface `api: 112`, Imports & Includes `import: 47`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 97`, Documentation Blocks `doc: 71`, Resource Cleanup (close/free/dispose) `cleanup: 29`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.133
  * `Betweenness (structural):` 8.1e-05 | `Closeness (structural):` 0.139012
  * `Imports (Out-Degree: 2):` .._code.source, .error, __future__, atexit, collections.abc, contextlib, fnmatch, grp...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pytest-9.0.2/src/_pytest/config/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.044)
- **Top Global Matches:** file_cluster_12: 7.044, file_cluster_5: 7.268, file_cluster_4: 10.11
- **Magnitude:** 1458.76 | **LOC:** 2198 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **68** in-repo importer(s); it depends on **45**; blast radius 23.59; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (47.3%)
- **Documentation Coverage:** 65.3179% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_getini_toml` **(Many-Argument Workhorses)** (Impact: 62.4)
  * `_getini_ini` **(Many-Argument Workhorses)** (Impact: 53.3)
  * `_decide_args` **(Many-Argument Workhorses)** (Impact: 36.1)
  * `parse` **(Stateful Encapsulated Methods)** (Impact: 31.4)
    * *Intent:* # Parse given cmdline arguments into this config object. assert self.args == [], ( "can only parse c...
  * `parse_warning_filter` **(Defensive Guards)** (Impact: 23.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 172 instances
* *State Mutation (weighted view):* 597
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 227`, Structural Keywords (return/def/void/export) `structural_boundaries: 434`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 95`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, State Mutation `state_mutation: 253`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 61`, Imports & Includes `import: 85`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 103`, Documentation Blocks `doc: 58`, Test Assertions `test: 7`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 23.59
  * `Betweenness (structural):` 0.018757 | `Closeness (structural):` 0.329505
  * `Imports (Out-Degree: 25):` .compat, .exceptions, .findpaths, __future__, _pytest, _pytest._code, _pytest._code.code, _pytest._io...
  * `Imported By (In-Degree: 68):` (Excluded from Brief to save tokens)

### `pytest-9.0.2/src/_pytest/fixtures.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.224)
- **Top Global Matches:** file_cluster_5: 6.224, file_cluster_12: 7.907, file_cluster_7: 10.048
- **Magnitude:** 1396.14 | **LOC:** 2048 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **36** in-repo importer(s); it depends on **30**; blast radius 19.868; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.9%), Connectivity (formerly Api Exposure) (62.1%)
- **Documentation Coverage:** 69.1099% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `reorder_items_atscope` **(Many-Argument Workhorses)** (Impact: 47.9)
  * `_showfixtures_main` **(Many-Argument Workhorses)** (Impact: 27.0)
  * `_get_active_fixturedef` **(Many-Argument Workhorses)** (Impact: 26.3)
  * `getfixtureclosure` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `parsefactories` **(Many-Argument Workhorses)** (Impact: 25.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 182 instances
* *State Mutation (weighted view):* 610
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 189`, Structural Keywords (return/def/void/export) `structural_boundaries: 381`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 105`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 58`, State Mutation `state_mutation: 246`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 78`, Imports & Includes `import: 78`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 48`, Test Assertions `test: 5`, Immutability (const/readonly/final) `immutability_locks: 21`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.868
  * `Betweenness (structural):` 0.006233 | `Closeness (structural):` 0.290356
  * `Imports (Out-Degree: 21):` __future__, _pytest, _pytest._code, _pytest._code.code, _pytest._io, _pytest.compat, _pytest.config, _pytest.config.argparsing...
  * `Imported By (In-Degree: 36):` (Excluded from Brief to save tokens)

### `pytest-9.0.2/src/_pytest/python.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.592)
- **Top Global Matches:** file_cluster_12: 7.592, file_cluster_5: 7.644, file_cluster_4: 9.777
- **Magnitude:** 1278.18 | **LOC:** 1773 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **66** in-repo importer(s); it depends on **35**; blast radius 18.828; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 70.303% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parametrize` **(Many-Argument Workhorses)** (Impact: 80.2)
  * `collect` **(Defensive Guards)** (Impact: 26.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 25.7)
  * `make_unique_parameterset_ids` **(Compute Cores)** (Impact: 24.5)
    * *Intent:* """Make a unique identifier for each ParameterSet, that may be used to identify the parametrization ...
  * `_genfunctions` **(Many-Argument Workhorses)** (Impact: 22.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 163 instances
* *State Mutation (weighted view):* 533
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 201`, Structural Keywords (return/def/void/export) `structural_boundaries: 377`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 207`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 62`, Imports & Includes `import: 74`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 43`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.828
  * `Betweenness (structural):` 0.008528 | `Closeness (structural):` 0.309781
  * `Imports (Out-Degree: 19):` __future__, _pytest, _pytest._code, _pytest._code.code, _pytest._io.saferepr, _pytest.compat, _pytest.config, _pytest.config.argparsing...
  * `Imported By (In-Degree: 66):` (Excluded from Brief to save tokens)

### `pytest-9.0.2/src/_pytest/_code/code.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.672)
- **Top Global Matches:** file_cluster_5: 6.672, file_cluster_12: 7.098, file_cluster_7: 9.96
- **Magnitude:** 1264.76 | **LOC:** 1566 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **35** in-repo importer(s); it depends on **22**; blast radius 18.752; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (80.7%), Guard Balance (formerly Safety Score) (72.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 66.4865% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_source` **(Many-Argument Workhorses)** (Impact: 38.6)
  * `cut` **(Many-Argument Workhorses)** (Impact: 36.0)
  * `repr_traceback_entry` **(Many-Argument Workhorses)** (Impact: 34.5)
  * `_group_contains` **(Stateful Encapsulated Methods)** (Impact: 30.6)
  * `repr_excinfo` **(Many-Argument Workhorses)** (Impact: 28.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 162 instances
* *State Mutation (weighted view):* 535
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 163`, Structural Keywords (return/def/void/export) `structural_boundaries: 364`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 211`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 94`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Documentation Blocks `doc: 50`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.752
  * `Betweenness (structural):` 0.001755 | `Closeness (structural):` 0.261912
  * `Imports (Out-Degree: 8):` __future__, _pytest, _pytest._code.source, _pytest._io, _pytest._io.saferepr, _pytest.compat, _pytest.deprecated, _pytest.pathlib...
  * `Imported By (In-Degree: 35):` (Excluded from Brief to save tokens)

### `pytest-9.0.2/src/_pytest/pytester.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.258)
- **Top Global Matches:** file_cluster_5: 6.258, file_cluster_12: 7.146, file_cluster_0: 10.021
- **Magnitude:** 1194.34 | **LOC:** 1792 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **61** in-repo importer(s); it depends on **38**; blast radius 18.789; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (84.4%), Guard Balance (formerly Safety Score) (71.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 60.3774% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_match_lines` **(Many-Argument Workhorses)** (Impact: 30.2)
  * `_makefile` **(Stateful Encapsulated Methods)** (Impact: 26.3)
  * `matchreport` **(Many-Argument Workhorses)** (Impact: 26.0)
  * `inline_run` **(Many-Argument Workhorses)** (Impact: 24.0)
  * `copy_example` **(Compute Cores)** (Impact: 23.0)
    * *Intent:* """Copy file from project's directory into the testdir. :param name: The name of the file to copy. :...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 128 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 487
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 137`, Structural Keywords (return/def/void/export) `structural_boundaries: 360`, Calls & Signatures With Arguments `args: 120`, Function Declarations `func_start: 117`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 231`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 106`, Imports & Includes `import: 65`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 70`, Test Assertions `test: 8`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.789
  * `Betweenness (structural):` 0.01198 | `Closeness (structural):` 0.303372
  * `Imports (Out-Degree: 20):` __future__, _pytest, _pytest._code, _pytest.capture, _pytest.compat, _pytest.config, _pytest.config.argparsing, _pytest.deprecated...
  * `Imported By (In-Degree: 61):` (Excluded from Brief to save tokens)

### `pytest-9.0.2/testing/_py/test_local.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.605)
- **Top Global Matches:** file_cluster_12: 7.605, file_cluster_15: 9.43, file_cluster_10: 10.116
- **Magnitude:** 1186.0 | **LOC:** 1580 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 1.292; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.9%), Guard Balance (formerly Safety Score) (34.0%), Concurrency Surface (formerly Concurrency) (17.3%)
- **Documentation Coverage:** 99.4764% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_visit_breadthfirst` **(Defensive Guards)** (Impact: 10.9)
  * `test_make_numbered_dir` **(Defensive Guards)** (Impact: 9.4)
  * `test_chmod_rec_int` **(Type Conversions)** (Impact: 7.7)
    * *Intent:* # XXX fragile test def recfilter(x): return x.check(dotfile=0, link=0) oldmodes = {} for x in path1....
  * `test_visit_sort` **(Defensive Guards)** (Impact: 7.4)
  * `test_move_file` **(Defensive Guards)** (Impact: 5.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 56 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 489
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 641`, Calls & Signatures With Arguments `args: 203`, Function Declarations `func_start: 191`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 377`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 173`
* *Architecture:* File & Network I/O `io: 51`, Public / Exported Surface `api: 200`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 376`, Documentation Blocks `doc: 1`, Test Assertions `test: 218`, Resource Cleanup (close/free/dispose) `cleanup: 66`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.292
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, contextlib, grp, hashlib, multiprocessing, os, pickle, posixpath...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest-9.0.2/testing/python/fixtures.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.211)
- **Top Global Matches:** file_cluster_15: 9.211, file_cluster_12: 10.068, file_cluster_13: 10.553
- **Magnitude:** 1169.22 | **LOC:** 5368 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 1.292; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (71.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.8%), Complexity Load (formerly Cognitive Load) (6.7%)
- **Documentation Coverage:** 79.3765% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_deterministic_fixture_collection` **(Many-Argument Workhorses)** (Impact: 12.2)
  * `test_request_garbage` **(Defensive Guards)** (Impact: 5.2)
  * `test_fixture_finalizer` **(Compute Cores)** (Impact: 5.2)
  * `test_show_fixtures_conftest` **(Many-Argument Workhorses)** (Impact: 5.2)
  * `test_parsefactories_relative_node_ids` **(Many-Argument Workhorses)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 301
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 391`, Calls & Signatures With Arguments `args: 228`, Function Declarations `func_start: 212`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 287`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* File & Network I/O `io: 50`, Public / Exported Surface `api: 218`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 133`, Documentation Blocks `doc: 287`, Test Assertions `test: 228`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.292
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` __future__, _pytest.compat, _pytest.config, _pytest.fixtures, _pytest.monkeypatch, _pytest.pytester, _pytest.python, functools...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest-9.0.2/testing/test_config.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.997)
- **Top Global Matches:** file_cluster_12: 7.997, file_cluster_15: 9.047, file_cluster_11: 9.953
- **Magnitude:** 1126.28 | **LOC:** 3053 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 1.292; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.9%), Connectivity (formerly Api Exposure) (13.2%), Complexity Load (formerly Cognitive Load) (9.2%)
- **Documentation Coverage:** 80.814% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_disable_plugin_autoload` **(Many-Argument Workhorses)** (Impact: 30.7)
  * `test_pytest_plugins_in_non_top_level_conftest_unsupported_pyargs` **(Defensive Guards)** (Impact: 11.2)
  * `test_missing_required_plugins` **(Many-Argument Workhorses)** (Impact: 10.6)
  * `test_config_blocked_default_plugins` **(Defensive Guards)** (Impact: 9.9)
  * `test_plugin_preparse_prevents_setuptools_loading` **(Defensive Guards)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 378
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 567`, Calls & Signatures With Arguments `args: 179`, Function Declarations `func_start: 167`, Class / Struct Declarations `class_start: 33`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 308`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 143`
* *Architecture:* File & Network I/O `io: 48`, Public / Exported Surface `api: 198`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 245`, Documentation Blocks `doc: 135`, Test Assertions `test: 259`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.292
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` __future__, _pytest._code, _pytest.config, _pytest.config.argparsing, _pytest.config.exceptions, _pytest.config.findpaths, _pytest.monkeypatch, _pytest.pathlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest-9.0.2/testing/test_terminal.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.686)
- **Top Global Matches:** file_cluster_12: 7.686, file_cluster_15: 8.026, file_cluster_13: 9.277
- **Magnitude:** 1114.8 | **LOC:** 3551 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 1.656; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.0%), Connectivity (formerly Api Exposure) (12.8%), Complexity Load (formerly Cognitive Load) (6.8%)
- **Documentation Coverage:** 92.7978% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_tb_option` **(Defensive Guards)** (Impact: 13.3)
  * `test_pass_skip_fail` **(Many-Argument Workhorses)** (Impact: 9.4)
  * `test_line_with_reprcrash` **(C Struct Operations)** (Impact: 8.2)
  * `test_fail_extra_reporting` **(Many-Argument Workhorses)** (Impact: 7.6)
  * `test_keyboard_interrupt` **(Many-Argument Workhorses)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 362
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 417`, Calls & Signatures With Arguments `args: 212`, Function Declarations `func_start: 177`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 340`, Unreferenced Definitions `unreferenced_by_name: 154`
* *Architecture:* File & Network I/O `io: 22`, Public / Exported Surface `api: 196`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 140`, Documentation Blocks `doc: 121`, Test Assertions `test: 214`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.656
  * `Betweenness (structural):` 9.2e-05 | `Closeness (structural):` 0.178817
  * `Imports (Out-Degree: 10):` __future__, _pytest._io.wcwidth, _pytest.config, _pytest.monkeypatch, _pytest.pytester, _pytest.reports, _pytest.terminal, io...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pytest-9.0.2/src/_pytest/assertion/rewrite.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.579)
- **Top Global Matches:** file_cluster_5: 8.579, file_cluster_12: 9.474, file_cluster_4: 9.781
- **Magnitude:** 1028.76 | **LOC:** 1203 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **33**; blast radius 3.683; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.1%), Complexity Load (formerly Cognitive Load) (62.4%)
- **Documentation Coverage:** 54.5455% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Defensive Guards)** (Impact: 47.2)
    * *Intent:* """Find all assert statements in *mod* and rewrite them."""
  * `visit_Assert` **(Many-Argument Workhorses)** (Impact: 35.4)
    * *Intent:* """Return the AST statements to replace the ast.Assert instance. This rewrites the test of an assert...
  * `find_spec` **(Many-Argument Workhorses)** (Impact: 31.5)
  * `_get_assertion_exprs` **(Stateful Encapsulated Methods)** (Impact: 30.9)
    * *Intent:* """Return a mapping from {lineno: "assertion test expression"}."""
  * `visit_Compare` **(Many-Argument Workhorses)** (Impact: 26.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 148 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 560
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 141`, Structural Keywords (return/def/void/export) `structural_boundaries: 233`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 264`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 35`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 26`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.683
  * `Betweenness (structural):` 0.00081 | `Closeness (structural):` 0.205077
  * `Imports (Out-Degree: 10):` __future__, _pytest._io.saferepr, _pytest._version, _pytest.assertion, _pytest.assertion.util, _pytest.config, _pytest.fixtures, _pytest.main...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pytest-9.0.2/testing/code/test_excinfo.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.939)
- **Top Global Matches:** file_cluster_12: 6.939, file_cluster_15: 8.096, file_cluster_11: 8.337
- **Magnitude:** 1001.72 | **LOC:** 2008 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 1.292; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (35.5%), Complexity Load (formerly Cognitive Load) (26.6%), Connectivity (formerly Api Exposure) (12.5%)
- **Documentation Coverage:** 90.625% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_exceptiongroup_common` **(Many-Argument Workhorses)** (Impact: 17.0)
  * `test_exc_chain_repr_cycle` **(Many-Argument Workhorses)** (Impact: 13.1)
  * `test_exc_chain_repr` **(Defensive Guards)** (Impact: 12.7)
  * `test_traceback_repr_style` **(Defensive Guards)** (Impact: 10.3)
  * `test_exc_repr_chain_suppression` **(Defensive Guards)** (Impact: 8.4)
    * *Intent:* """Check that exc repr does not show chained exceptions in Python 3. - When the exception is raised ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 71 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 471
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 593`, Calls & Signatures With Arguments `args: 159`, Function Declarations `func_start: 137`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 329`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 98`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 120`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 362`, Documentation Blocks `doc: 44`, Test Assertions `test: 190`, Resource Cleanup (close/free/dispose) `cleanup: 33`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.292
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` __future__, _pytest._code, _pytest._code.code, _pytest._io, _pytest.monkeypatch, _pytest.pathlib, _pytest.pytester, exceptiongroup...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest-9.0.2/testing/test_assertrewrite.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.999)
- **Top Global Matches:** file_cluster_12: 6.999, file_cluster_15: 8.541, file_cluster_11: 9.544
- **Magnitude:** 994.08 | **LOC:** 2407 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **29**; blast radius 1.292; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.6%), Connectivity (formerly Api Exposure) (13.4%), Complexity Load (formerly Cognitive Load) (11.7%)
- **Documentation Coverage:** 92.3684% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_positions_are_preserved` **(I/O & Config Routines)** (Impact: 23.6)
    * *Intent:* """Ensure AST positions are preserved during rewriting (#12818)."""
  * `test_boolop` **(Defensive Guards)** (Impact: 22.3)
  * `getmsg` **(Defensive Guards)** (Impact: 13.2)
  * `preserved` **(Defensive Guards)** (Impact: 10.6)
  * `test_place_initial_imports` **(Defensive Guards)** (Impact: 10.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 29 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 283
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 556`, Calls & Signatures With Arguments `args: 216`, Function Declarations `func_start: 187`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 225`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 113`
* *Architecture:* File & Network I/O `io: 32`, Public / Exported Surface `api: 187`, Imports & Includes `import: 49`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 261`, Documentation Blocks `doc: 81`, Test Assertions `test: 142`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.292
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` __future__, _pytest._code, _pytest._io.saferepr, _pytest.assertion, _pytest.assertion.rewrite, _pytest.config, _pytest.pathlib, _pytest.pytester...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest-9.0.2/testing/test_assertion.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.756)
- **Top Global Matches:** file_cluster_12: 7.756, file_cluster_15: 8.148, file_cluster_13: 9.358
- **Magnitude:** 955.44 | **LOC:** 2201 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 1.292; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.0%), Complexity Load (formerly Cognitive Load) (18.3%), Connectivity (formerly Api Exposure) (12.9%)
- **Documentation Coverage:** 91.4062% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_installed_plugin_rewrite` **(Many-Argument Workhorses)** (Impact: 39.6)
  * `test_truncation_with_ini` **(Many-Argument Workhorses)** (Impact: 15.5)
  * `test_conftest_assertion_rewrite` **(Many-Argument Workhorses)** (Impact: 12.7)
  * `test_pytest_plugins_rewrite` **(Many-Argument Workhorses)** (Impact: 9.3)
  * `test_comparisons_handle_colors` **(Many-Argument Workhorses)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 378
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 375`, Calls & Signatures With Arguments `args: 148`, Function Declarations `func_start: 133`, Class / Struct Declarations `class_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 268`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 122`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 149`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 166`, Documentation Blocks `doc: 39`, Test Assertions `test: 141`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.292
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` __future__, _pytest, _pytest.assertion, _pytest.config, _pytest.monkeypatch, _pytest.pytester, attr, collections.abc...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest-9.0.2/testing/test_junitxml.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.584)
- **Top Global Matches:** file_cluster_12: 6.584, file_cluster_15: 7.676, file_cluster_13: 8.407
- **Magnitude:** 935.66 | **LOC:** 1834 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 1.292; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (20.3%), Connectivity (formerly Api Exposure) (12.1%)
- **Documentation Coverage:** 93.7824% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_failure_function` **(Many-Argument Workhorses)** (Impact: 15.5)
  * `test_logging_passing_tests_disabled_logs_output_for_failing_test_issue5430` **(Defensive Guards)** (Impact: 10.9)
  * `test_junit_duration_report` **(Many-Argument Workhorses)** (Impact: 8.9)
  * `test_xfail_captures_output_once` **(Many-Argument Workhorses)** (Impact: 8.1)
  * `test_setup_error_captures_stdout` **(Many-Argument Workhorses)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 438
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 306`, Calls & Signatures With Arguments `args: 103`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 292`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 77`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 102`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 125`, Documentation Blocks `doc: 68`, Test Assertions `test: 102`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.292
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` __future__, _pytest, _pytest.config, _pytest.junitxml, _pytest.monkeypatch, _pytest.pytester, _pytest.reports, _pytest.stash...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest-9.0.2/src/_pytest/raises.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.524)
- **Top Global Matches:** file_cluster_5: 7.524, file_cluster_12: 8.782, file_cluster_4: 10.189
- **Magnitude:** 927.9 | **LOC:** 1518 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **16**; blast radius 4.676; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.8%), Guard Balance (formerly Safety Score) (67.0%)
- **Documentation Coverage:** 92.5926% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_check_exceptions` **(Stateful Encapsulated Methods)** (Impact: 83.1)
  * `matches` **(Stateful Encapsulated Methods)** (Impact: 58.1)
  * `_parse_exc` **(Defensive Guards)** (Impact: 29.8)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 28.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 28.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 116 instances
* *State Mutation (weighted view):* 366
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 148`, Structural Keywords (return/def/void/export) `structural_boundaries: 268`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 134`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 53`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.676
  * `Betweenness (structural):` 0.001323 | `Closeness (structural):` 0.241698
  * `Imports (Out-Degree: 5):` __future__, _pytest._code, _pytest._code.code, _pytest.assertion.util, _pytest.outcomes, _pytest.warning_types, abc, collections.abc...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `pytest-9.0.2/testing/test_collection.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.373)
- **Top Global Matches:** file_cluster_12: 7.373, file_cluster_15: 7.403, file_cluster_13: 8.617
- **Magnitude:** 833.16 | **LOC:** 2799 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 1.292; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.3%), Connectivity (formerly Api Exposure) (12.1%), Complexity Load (formerly Cognitive Load) (7.3%)
- **Documentation Coverage:** 52.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_testpaths_ini` **(Defensive Guards)** (Impact: 13.8)
  * `test_strict_parametrization_ids` **(Many-Argument Workhorses)** (Impact: 8.7)
  * `test_check_collect_hashes` **(Defensive Guards)** (Impact: 7.8)
  * `get_reported_items` **(Defensive Guards)** (Impact: 7.4)
    * *Intent:* """Return pytest.Item instances reported by the pytest_collectreport hook"""
  * `test_collect_short_file_windows` **(Annotated & Test Methods)** (Impact: 6.8)
    * *Intent:* """Reproducer for #11895: short paths not collected on Windows."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 319
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 332`, Calls & Signatures With Arguments `args: 153`, Function Declarations `func_start: 109`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 259`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 102`
* *Architecture:* File & Network I/O `io: 55`, Public / Exported Surface `api: 122`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 180`, Documentation Blocks `doc: 108`, Test Assertions `test: 151`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.292
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` __future__, _pytest.compat, _pytest.config, _pytest.fixtures, _pytest.main, _pytest.monkeypatch, _pytest.nodes, _pytest.pathlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest-9.0.2/src/_pytest/main.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.493)
- **Top Global Matches:** file_cluster_5: 8.493, file_cluster_12: 8.498, file_cluster_4: 8.696
- **Magnitude:** 802.84 | **LOC:** 1204 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **26**; blast radius 10.771; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.2%), Complexity Load (formerly Cognitive Load) (53.5%)
- **Documentation Coverage:** 92.4051% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `collect` **(Compute Cores)** (Impact: 51.4)
    * *Intent:* # This is a cache for the root directories of the initial paths. # We can't use collection_cache for...
  * `perform_collect` **(Stateful Encapsulated Methods)** (Impact: 34.8)
  * `resolve_collection_argument` **(Many-Argument Workhorses)** (Impact: 30.8)
  * `pytest_ignore_collect` **(Compute Cores)** (Impact: 29.5)
  * `wrap_session` **(Defensive Guards)** (Impact: 20.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 107 instances
* *State Mutation (weighted view):* 367
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 210`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 153`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 41`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 19`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.771
  * `Betweenness (structural):` 0.002987 | `Closeness (structural):` 0.27666
  * `Imports (Out-Degree: 16):` __future__, _pytest, _pytest._code, _pytest.config, _pytest.config.argparsing, _pytest.config.compat, _pytest.fixtures, _pytest.outcomes...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `pytest-9.0.2/testing/python/metafunc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.548)
- **Top Global Matches:** file_cluster_12: 6.548, file_cluster_15: 8.302, file_cluster_13: 9.217
- **Magnitude:** 782.36 | **LOC:** 2275 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 1.292; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.8%), Connectivity (formerly Api Exposure) (13.2%), Complexity Load (formerly Cognitive Load) (8.2%)
- **Documentation Coverage:** 81.8792% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_parametrize_ids_iterator_without_mark` **(Defensive Guards)** (Impact: 5.1)
  * `test_parametrize_marked_value` **(Many-Argument Workhorses)** (Impact: 5.0)
  * `test_xfail_passing_is_xpass` **(Many-Argument Workhorses)** (Impact: 4.9)
  * `test_idmaker_with_idfn_and_config` **(Annotated & Test Methods)** (Impact: 4.7)
    * *Intent:* """Unit test for expected behavior to create ids with idfn and disable_test_id_escaping_and_forfeit_...
  * `test_parametrize_ids` **(Defensive Guards)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 214
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 364`, Calls & Signatures With Arguments `args: 157`, Function Declarations `func_start: 151`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 160`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 29`, Unreferenced Definitions `unreferenced_by_name: 109`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 162`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 107`, Documentation Blocks `doc: 98`, Test Assertions `test: 180`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.292
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` __future__, _pytest, _pytest.compat, _pytest.outcomes, _pytest.pytester, _pytest.python, _pytest.scope, collections.abc...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest-9.0.2/src/_pytest/assertion/util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 13.095)
- **Top Global Matches:** file_cluster_6: 13.095, file_cluster_4: 14.32, file_cluster_5: 16.096
- **Magnitude:** 772.76 | **LOC:** 616 | **CtrlFlow:** 28.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **14**; blast radius 3.264; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.6%), Complexity Load (formerly Cognitive Load) (81.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 88.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assertrepr_compare` **(Many-Argument Workhorses)** (Impact: 67.1)
  * `_compare_eq_cls` **(Many-Argument Workhorses)** (Impact: 49.6)
  * `_compare_eq_any` **(Stateful Encapsulated Methods)** (Impact: 46.5)
  * `_compare_eq_dict` **(Many-Argument Workhorses)** (Impact: 38.0)
  * `_compare_eq_sequence` **(Many-Argument Workhorses)** (Impact: 29.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 125 instances
* *State Mutation (weighted view):* 392
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, State Mutation `state_mutation: 142`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.264
  * `Betweenness (structural):` 0.002234 | `Closeness (structural):` 0.179181
  * `Imports (Out-Degree: 8):` __future__, _pytest, _pytest._code, _pytest._io.pprint, _pytest._io.saferepr, _pytest.compat, _pytest.config, _pytest.python_api...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `pytest-9.0.2/src/_pytest/pathlib.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.909)
- **Top Global Matches:** file_cluster_12: 7.909, file_cluster_5: 8.66, file_cluster_4: 9.134
- **Magnitude:** 728.2 | **LOC:** 1064 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **26**; blast radius 11.818; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (85.5%), Guard Balance (formerly Safety Score) (70.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 42.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `import_path` **(Many-Argument Workhorses)** (Impact: 44.2)
  * `_import_module_using_spec` **(Many-Argument Workhorses)** (Impact: 44.1)
  * `on_rm_rf_error` **(Many-Argument Workhorses)** (Impact: 25.2)
  * `resolve_pkg_root_and_module_name` **(Compute Cores)** (Impact: 17.7)
  * `fnmatch_ex` **(Compute Cores)** (Impact: 15.6)
    * *Intent:* """A port of FNMatcher from py.path.common which works with PurePath() instances. The difference bet...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 99 instances
* *State Mutation (weighted view):* 320
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 211`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 122`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 43`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 39`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.818
  * `Betweenness (structural):` 0.000223 | `Closeness (structural):` 0.255521
  * `Imports (Out-Degree: 3):` __future__, _pytest.compat, _pytest.outcomes, _pytest.warning_types, atexit, collections.abc, contextlib, enum...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `pytest-9.0.2/src/_pytest/capture.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.163)
- **Top Global Matches:** file_cluster_12: 7.163, file_cluster_5: 7.369, file_cluster_0: 9.631
- **Magnitude:** 668.26 | **LOC:** 1145 | **CtrlFlow:** 11.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **20**; blast radius 7.642; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (67.2%), Guard Balance (formerly Safety Score) (61.0%), Debt Markers (formerly Tech Debt) (56.5%)
- **Documentation Coverage:** 86.0465% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_windowsconsoleio_workaround` **(Stateful Encapsulated Methods)** (Impact: 15.4)
    * *Intent:* """Workaround for Windows Unicode console handling. Python 3.6 implemented Unicode console handling ...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 12.4)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 11.8)
  * `global_and_fixture_disabled` **(Defensive Guards)** (Impact: 10.6)
    * *Intent:* # Helper context managers """Context manager to temporarily disable global and current fixture captu...
  * `pytest_make_collect_report` **(Defensive Guards)** (Impact: 9.5)
    * *Intent:* # Hooks
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 197
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 281`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 117`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 91`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 24`, Public / Exported Surface `api: 110`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 25`, Test Assertions `test: 6`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.642
  * `Betweenness (structural):` 0.000193 | `Closeness (structural):` 0.270701
  * `Imports (Out-Degree: 6):` __future__, _pytest.config, _pytest.config.argparsing, _pytest.deprecated, _pytest.fixtures, _pytest.nodes, _pytest.reports, abc...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `pytest-9.0.2/testing/test_capture.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.498)
- **Top Global Matches:** file_cluster_15: 7.498, file_cluster_12: 8.013, file_cluster_13: 8.623
- **Magnitude:** 617.82 | **LOC:** 1736 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 1.292; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.4%), Connectivity (formerly Api Exposure) (12.7%), Complexity Load (formerly Cognitive Load) (10.1%)
- **Documentation Coverage:** 90.1478% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_disabled_capture_fixture` **(Many-Argument Workhorses)** (Impact: 10.2)
  * `StdCaptureFD` **(Compute Cores)** (Impact: 8.4)
    * *Intent:* # note: py.io capture tests where copied from # pylib 1.4.20.dev2 (rev 13d9af95547e)
  * `StdCapture` **(Compute Cores)** (Impact: 8.4)
  * `TeeStdCapture` **(Compute Cores)** (Impact: 8.4)
  * `test_capturing_basic_api` **(Defensive Guards)** (Impact: 8.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 15 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 206
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 344`, Calls & Signatures With Arguments `args: 105`, Function Declarations `func_start: 101`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 176`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 85`
* *Architecture:* File & Network I/O `io: 105`, Public / Exported Surface `api: 113`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 145`, Documentation Blocks `doc: 56`, Test Assertions `test: 137`, Resource Cleanup (close/free/dispose) `cleanup: 46`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.292
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` __future__, _pytest, _pytest.capture, _pytest.config, _pytest.monkeypatch, _pytest.pytester, collections.abc, contextlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest-9.0.2/src/_pytest/junitxml.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.753)
- **Top Global Matches:** file_cluster_12: 6.753, file_cluster_5: 7.85, file_cluster_15: 9.675
- **Magnitude:** 616.9 | **LOC:** 696 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 1.512; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.1%), Complexity Load (formerly Cognitive Load) (72.8%)
- **Documentation Coverage:** 75.2475% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pytest_runtest_logreport` **(Many-Argument Workhorses)** (Impact: 38.8)
    * *Intent:* """Handle a setup/call/teardown report, generating the appropriate XML tags as necessary. Note: due ...
  * `write_captured_output` **(Compute Cores)** (Impact: 15.0)
  * `record_testreport` **(Many-Argument Workhorses)** (Impact: 13.6)
  * `append_skipped` **(Defensive Guards)** (Impact: 9.7)
  * `append_failure` **(Defensive Guards)** (Impact: 9.4)
    * *Intent:* # msg = str(report.longrepr.reprtraceback.extraline) if hasattr(report, "wasxfail"): self._add_simpl...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 92 instances
* *State Mutation (weighted view):* 330
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 146`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 39`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 11`, Test Assertions `test: 5`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.512
  * `Betweenness (structural):` 2.8e-05 | `Closeness (structural):` 0.003155
  * `Imports (Out-Degree: 12):` __future__, _pytest, _pytest._code.code, _pytest.config, _pytest.config.argparsing, _pytest.fixtures, _pytest.reports, _pytest.stash...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `pytest-9.0.2/testing/example_scripts/fixtures/fill_fixtures/test_extend_fixture_conftest_conftest/pkg/test_spam.py` (PYTHON) | Magnitude: 0.0 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Defensive Checks (assert/try/guards) (safety: 1)
- `pytest-9.0.2/testing/example_scripts/unittest/test_unittest_plain_async.py` (PYTHON) | Magnitude: 4.6 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Test Assertions (test: 3), Public / Exported Surface (api: 2), Imports & Includes (import: 2)
- `pytest-9.0.2/testing/code/test_code.py` (PYTHON) | Magnitude: 130.06 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 99), Defensive Checks (assert/try/guards) (safety: 42), Variable Declarations (core_var_decl: 38)
- `pytest-9.0.2/testing/freeze/tests/test_trivial.py` (PYTHON) | Magnitude: 4.3 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2), Defensive Checks (assert/try/guards) (safety: 2)
- `pytest-9.0.2/testing/example_scripts/doctest/main_py/__main__.py` (PYTHON) | Magnitude: 2.16 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Defensive Checks (assert/try/guards) (safety: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `pytest-9.0.2/testing/test_collection.py` (PYTHON) | Magnitude: 833.16 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1693), Structural Keywords (return/def/void/export) (structural_boundaries: 332), Variable Declarations (core_var_decl: 330), snake_case Names (design_snake_case: 329)
- `pytest-9.0.2/src/_pytest/unittest.py` (PYTHON) | Magnitude: 485.84 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 399), Structural Keywords (return/def/void/export) (structural_boundaries: 171), Variable Declarations (core_var_decl: 102), snake_case Names (design_snake_case: 89)
- `pytest-9.0.2/src/_pytest/python.py` (PYTHON) | Magnitude: 1278.18 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1070), Structural Keywords (return/def/void/export) (structural_boundaries: 377), Variable Declarations (core_var_decl: 294), snake_case Names (design_snake_case: 277)
- `pytest-9.0.2/testing/test_pathlib.py` (PYTHON) | Magnitude: 567.4 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1140), Structural Keywords (return/def/void/export) (structural_boundaries: 366), Variable Declarations (core_var_decl: 351), snake_case Names (design_snake_case: 345)
- `pytest-9.0.2/testing/python/approx.py` (PYTHON) | Magnitude: 448.98 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 861), Structural Keywords (return/def/void/export) (structural_boundaries: 354), Defensive Checks (assert/try/guards) (safety: 184), Variable Declarations (core_var_decl: 150)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `pytest-9.0.2/testing/test_setuponly.py` (PYTHON) | Magnitude: 74.02 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 121), Structural Keywords (return/def/void/export) (structural_boundaries: 33), State Mutation (state_mutation: 23), Variable Declarations (core_var_decl: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `pytest-9.0.2/testing/test_link_resolve.py` (PYTHON) | Magnitude: 56.64 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 19)
- `pytest-9.0.2/src/_pytest/terminalprogress.py` (PYTHON) | Magnitude: 10.38 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 6), Space Indentation (indent_spaces: 6), Variable Declarations (core_var_decl: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `pytest-9.0.2/src/pytest/__init__.py` (PYTHON) | Magnitude: 21.56 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 178), Imports & Includes (import: 88), Space Indentation (indent_spaces: 87), State Mutation (state_mutation: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `pytest-9.0.2/src/_pytest/main.py` (PYTHON) | Magnitude: 802.84 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 795), Variable Declarations (core_var_decl: 228), snake_case Names (design_snake_case: 220), Structural Keywords (return/def/void/export) (structural_boundaries: 210)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `pytest-9.0.2/testing/test_warning_types.py` (PYTHON) | Magnitude: 9.76 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Test Assertions (test: 9), Imports & Includes (import: 5)
- `pytest-9.0.2/doc/en/example/fixtures/test_fixtures_order_autouse_temp_effects.py` (PYTHON) | Magnitude: 0.03 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Space Indentation (indent_spaces: 14), Public / Exported Surface (api: 10), Test Assertions (test: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `pytest-9.0.2/src/_pytest/assertion/truncate.py` (PYTHON) | Magnitude: 131.08 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), State Mutation (state_mutation: 30), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 24)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pytest-9.0.2/src/_pytest/config/__init__.py` -> **Severity: 1.876** (Bridge: 0.0188 * Flux: 100.0%)
- `pytest-9.0.2/src/_pytest/pytester.py` -> **Severity: 1.198** (Bridge: 0.012 * Flux: 100.0%)
- `pytest-9.0.2/src/_pytest/python.py` -> **Severity: 0.853** (Bridge: 0.0085 * Flux: 100.0%)
- `pytest-9.0.2/src/_pytest/terminal.py` -> **Severity: 0.735** (Bridge: 0.0073 * Flux: 100.0%)
- `pytest-9.0.2/src/pytest/__init__.py` -> **Severity: 0.666** (Bridge: 0.0535 * Flux: 12.4492%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pytest-9.0.2/src/_pytest/config/argparsing.py` -> **Severity: 22.224** (Embedded: 0.2881 * Error Risk: 77.1293%)
- `pytest-9.0.2/src/_pytest/config/__init__.py` -> **Severity: 21.868** (Embedded: 0.3295 * Error Risk: 66.3673%)
- `pytest-9.0.2/src/_pytest/pytester.py` -> **Severity: 21.76** (Embedded: 0.3034 * Error Risk: 71.7272%)
- `pytest-9.0.2/src/_pytest/python.py` -> **Severity: 21.665** (Embedded: 0.3098 * Error Risk: 69.9377%)
- `pytest-9.0.2/src/_pytest/fixtures.py` -> **Severity: 21.17** (Embedded: 0.2904 * Error Risk: 72.9106%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pytest-9.0.2/src/_pytest/outcomes.py` -> **Severity: 3291.0** (Blast Radius: 32.91 * Doc Risk: 100.0%)
- `pytest-9.0.2/src/_pytest/deprecated.py` -> **Severity: 2043.9** (Blast Radius: 20.439 * Doc Risk: 100.0%)
- `pytest-9.0.2/src/_pytest/warning_types.py` -> **Severity: 1840.97** (Blast Radius: 64.434 * Doc Risk: 28.5714%)
- `pytest-9.0.2/src/_pytest/_io/terminalwriter.py` -> **Severity: 1790.345** (Blast Radius: 20.768 * Doc Risk: 86.2069%)
- `pytest-9.0.2/src/_pytest/config/__init__.py` -> **Severity: 1540.849** (Blast Radius: 23.59 * Doc Risk: 65.3179%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 111 literal sites + 6 sites through wrappers = 117
- **`panics_and_aborts`:** 575 literal sites + 64 sites through wrappers = 639

- `fail` (function, panics_and_aborts, primitive): 44 call sites in 14 files -- `pytest-9.0.2/testing/code/test_excinfo.py`
- `add_skip` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `pytest-9.0.2/src/_pytest/unittest.py`
- `log` (function, debug_prints, primitive): 3 call sites in 1 files -- `pytest-9.0.2/testing/code/test_excinfo.py`
- `_parse_expression` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `pytest-9.0.2/src/_pytest/mark/__init__.py`
- `annotated_getattr` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `pytest-9.0.2/src/_pytest/monkeypatch.py`
- `fix` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `pytest-9.0.2/testing/python/fixtures.py`
- `handle_timeout` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `pytest-9.0.2/src/_pytest/pytester.py`
- `xyz` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `pytest-9.0.2/testing/code/test_excinfo.py`
- `_try_repr_or_str` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `pytest-9.0.2/src/_pytest/_io/saferepr.py`
- `check_links` (function, debug_prints, primitive): 1 call sites in 1 files -- `pytest-9.0.2/scripts/release.py`
- `do_stuff` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `pytest-9.0.2/testing/code/test_excinfo.py`
- `fix_formatting` (function, debug_prints, primitive): 1 call sites in 1 files -- `pytest-9.0.2/scripts/release.py`
*(+4 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 18640 call pairs -- scoped 54.8%, unique 0.0%, ambiguous 13.1%, external 32.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 18640 | 54.8% | 0.0% | 13.1% | 32.1% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 242 source files by call graph, 0 headers by include count, 76 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pytest-9.0.2/src/_pytest/_py/path.py` | 100 | 621 | 854 |
| `pytest-9.0.2/src/_pytest/junitxml.py` | 74 | 241 | 673 |
| `pytest-9.0.2/src/_pytest/python.py` | 63 | 49 | 47 |
| `pytest-9.0.2/src/_pytest/pytester.py` | 55 (+5 possible) | 1072 | 999 |
| `pytest-9.0.2/src/_pytest/config/__init__.py` | 47 (+7 possible) | 170 | 197 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| typing_extensions | 13 | 13 | 0 |
| exceptiongroup | 12 | 12 | 0 |
| pluggy | 9 | 9 | 0 |
| packaging | 5 | 6 | 0 |
| colorama | 4 | 4 | 0 |
| iniconfig | 3 | 3 | 0 |
| attr | 2 | 2 | 0 |
| pexpect | 2 | 2 | 0 |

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
